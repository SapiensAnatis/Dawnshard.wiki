**Note**: this guide assumes you have completed the steps found in [[the basic self-hosting guide|Self-hosting:-Getting-started]] first.

Once you have a basic server running, you may wish to expand this by adding the website and deploying onto a public domain.

Because the API does not support CORS, and because you want to serve the API and website from the same port anyway, the best way to do this is to put a reverse proxy in front of those two containers.

For this guide, we will use Caddy, as it is by far the simplest reverse proxy to configure. But if you know what you are doing, you can also use nginx or traefik or any other reverse proxy, as long as it is configured correctly.

## New Compose file

You will need to update the Docker Compose file to add the website and Caddy, and remove the existing published port from the API server. Instead, Caddy will listen on HTTP port 80 and distribute requests between the API and website.

```diff
volumes:
   pgdata:
+  caddydata:
 
 services:
+  caddy:
+    image: docker.io/caddy:2
+    ports:
+      - 80:80
+    volumes:
+      - ./config:/etc/caddy # Caddyfile
+      - caddydata:/data     # persistent storage for certificates, secrets, etc.
 
   dragaliaapi:
     image: ghcr.io/sapiensanatis/dragalia-api:4.0.59
     environment:
       - ConnectionStrings__Postgres=Host=postgres;User ID=${POSTGRES_USER};Password=${POSTGRES_PASSWORD};Database=${POSTGRES_DB}
       - ConnectionStrings__Redis=redis
-    ports:
-      - "80:8080"
     env_file:
       - .env

+  website:
+    image: ghcr.io/sapiensanatis/dawnshard-website:1.0.138
+    environment:
+      - DAWNSHARD_API_URL_SSR=http://dragaliaapi:8080
 
   postgres:
     image: postgres:17
     env_file:
       - .env
     volumes:
       - pgdata:/var/lib/postgresql/data
 
   redis:
     image: redis:8
```

Again, `dawnshard-website:1.0.138` will increment each time there is a new version of the website, so check the [package page](https://github.com/SapiensAnatis/Dawnshard/pkgs/container/dawnshard-website) for the latest version whenever you want to update. 

> [!NOTE]  
> No guarantees are made about compatibility between API and website versions. The API does not follow semantic versioning and any new version may break previous versions of the website. As long as the images were published at the same or a similar time they are probably compatible. The easiest way to ensure compatibility is to periodically update each one to the latest version available.

## Caddy

Next, in the same folder as the compose file, create a new Caddyfile which will be mounted into the container:

```bash
$ mkdir -p ./config && touch ./config/Caddyfile
```

Set the contents of the Caddyfile to be as follows:

```Caddyfile
:80 {
	# Block external access to healthchecks
	respond /health 404
	respond /ping 404
	respond /metrics 404

	reverse_proxy /api/*                   dragaliaapi:8080 # Website API
	reverse_proxy /2.19.0_20220714193707/* dragaliaapi:8080 # Android
	reverse_proxy /2.19.0_20220719103923/* dragaliaapi:8080 # iOS
	reverse_proxy /dragalipatch/config     dragaliaapi:8080 # Dragalipatch

	reverse_proxy website:3000 # Any other traffic not matching the above goes to the website
}
```

## Running

As before, start Docker compose:

```
$ docker compose up
```

Hopefully the containers should come up, and then if you go to `http://localhost` in a browser the website will be accessible. This should also be the URL you input into DragaliPatch.

Check that the API is reachable as well by going to the News page: no entries will show (as there are no entries in the `NewsItems` table) but if the page renders properly and the logs show successful API calls like `[22:18:54 INF Serilog.AspNetCore.RequestLoggingMiddleware] HTTP GET /api/news responded 200 in 179.2666 ms`, then the website can talk to the API which can talk to the database, so everything has probably worked.

## HTTPS

This guide has set up a Caddy proxy serving the website and backend over HTTP, but you may wish to allow public access, in which case it is important to ensure connections to the server and website are encrypted with HTTPS.

Fortunately, HTTPS is really simple to achieve with Caddy, particularly if you are able to use Let's Encrypt or other free CAs to get certificates. The simplest version of this will look like:

1. Change the `:80` directive above to a domain that you own like `mydragalia.com`
2. Update the Compose file to bind Caddy's HTTPS port as well by adding `- 443:443`
3. Add a DNS record to your registrar so that `mydragalia.com` resolves to the IP of the machine running Caddy
4. Start the Docker Compose stack, and wait for Caddy to complete the ACME challenge and acquire a certificate
5. You should now be able to access the server at `https://mydragalia.com`

However, the setup will look different if you need to use self-signed certificates, or if you have purchased a certificate and need to provide the file to Caddy, or if you use Cloudflare proxying, or any number of other reasons. Because of these variances, the process to deploy to a domain cannot be documented in great detail here. Instead, Caddy itself has great documentation which is worth reading: https://caddyserver.com/docs

## Assets

You may also wish to host your own asset server instead of using `cdn.minty.sbs`. 

This is quite difficult to do as you need a local copy of the ~10 GB of assets the game needs to function. The total for all locales including historic assets (for event re-runs) is over 50 GB. And the copyright situation around distributing these files is dubious at best. There is also additional complexity caused by the fact that both Dawnshard and Orchis have modified these files and have custom ones pushed to the public CDN. That said, Dawnshard can run with the vanilla manifest, but you will have to disable some feature flags.

If you can get past that, though, the important information to know is that the game will request asset bundles using this form of URL:

```
https://dragalialost.akamaized.net/dl/assetbundles/Android//ZL/ZLDGSOMZUS5EGWNIW3EMPCDOFMDRTRZVXCYMDSQ2RTAEWRFH24JQ
https://dragalialost.akamaized.net/dl/assetbundles/iOS//2D/2D2SW3EBCBMBJI3BOZTFZXNTK2RLU4GIZJBFNSJXTGU5FFOWTF3Q
```

Where:

- `dragalialost.akamaized.net` is replaced with the CDN URL chosen in Dragalipatch (or a static value of `minty.sbs` using the patched iOS IPA)
- the double slash is **not** a typo

It will also request manifests (file lists) using these URLs - these must serve the original encrypted manifest blob, i.e. from https://github.com/CerisWhite/DLABM.

```
https://dragalialost.akamaized.net/dl/manifests/Android/dsv2android/assetbundle.manifest
https://dragalialost.akamaized.net/dl/manifests/iOS/dsv2android/assetbundle.en_eu.manifest
```

You will need to set up a file server like Caddy or an S3 bucket to serve these files. You can also use https://github.com/DragaliaLostRevival/dragalia-cdn to handle the routing logic, but it does expect files to be laid out with a certain directory structure.


