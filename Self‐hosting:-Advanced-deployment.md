Once you have a basic server running, you may wish to expand this by adding the website and deploying onto a public domain.

Because the API does not support CORS, and because you want to serve the API and website from the same port anyway, the best way to do this is to put a reverse proxy in front of those two containers.

For this guide, we will use Caddy, as it is by far the simplest reverse proxy to configure. But if you know what you are doing, you can also use nginx or traefik or any other reverse proxy, as long as it is configured correctly.

## New Compose file

You will need to update the Docker Compose file to add the website and Caddy, and remove the existing published port from the API server.

```diff
volumes:
   pgdata:
+  caddydata:
 
 services:
+  caddy:
+    image: docker.io/caddy:2
+    ports:
+      - 80:80
+      - 443:443
+    volumes:
+      - ./config:/etc/caddy
+      - caddydata:/data
 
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
+      - DAWNSHARD_API_URL_SSR=http://dragaliaapi:80
 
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






