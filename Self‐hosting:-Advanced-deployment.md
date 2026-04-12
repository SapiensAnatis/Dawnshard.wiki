Once you have a basic server running, you may wish to expand this by adding the website and deploying onto a public domain.

Because the API does not support CORS, and because you want to serve the API and website from the same port anyway, the best way to do this is to put a reverse proxy in front of those two containers.

## New Compose file

You will need to update the Docker Compose file to add the website and Caddy:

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
-      - "80:8080" # listen on port 80; public HTTP port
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