Here is a quick guide for getting started with a self hosting setup. This guide focuses on Windows, but most of the steps should be generally applicable to other operating systems.

## Starting up the server

1. Install dependencies. On Windows, [Docker Desktop](https://www.docker.com/products/docker-desktop/) is required to set up Docker and run Linux containers.
2. Create a folder for the server files.
3. Create a file called `docker-compose.yml`, with the following content:

```yaml
volumes:
  pgdata:

services:
  dragaliaapi:
    image: ghcr.io/sapiensanatis/dragalia-api:4.0.59
    environment:
      - ConnectionStrings__Postgres=Host=postgres;User ID=${POSTGRES_USER};Password=${POSTGRES_PASSWORD};Database=${POSTGRES_DB}
      - ConnectionStrings__Redis=redis
    ports:
      - "80:8080" # listen on port 80; public HTTP port
    env_file:
      - .env

  postgres:
    hostname: postgres
    image: postgres:17
    env_file:
      - .env
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    hostname: redis
    image: redis:8
```

4. Make a file next to the `docker-compose.yaml` called `.env`. Populate it with credentials from the server, like in the below example, but choose your own values. Do **not** copy and paste these ones, especially if your instance will be accessible via the Internet.

```env
# Password for PostgreSQL connection (required)
POSTGRES_PASSWORD=midgardsormr
# Username for PostgreSQL connection
POSTGRES_USER=alberius
# Database for PostgreSQL connection
POSTGRES_DB=DragaliaAPI

# Bearer token for admin endpoints e.g. manual save import
DEVELOPER_TOKEN=token
# Hostname to add to logging context
HOSTNAME=
```

6. Open a command-line inside the folder.
7. Run the command `docker compose -f docker-compose.yml up -d`.
8. Using Docker Desktop, check all containers have started correctly, and that there are no errors in the logs.
9. Check that the server is healthy by using a browser to navigate to `http://localhost/health`. You should see all of the health checks passing:

```json
{
  "status": "Healthy",
  "results": {
    "self": {
      "status": "Healthy",
      "description": null,
      "data": {}
    },
    "ApiContext": {
      "status": "Healthy",
      "description": null,
      "data": {}
    },
    "Redis": {
      "status": "Healthy",
      "description": null,
      "data": {}
    }
  }
}
```

## Setting up a client

The docker-compose file will start the server on port 80, so you can use [Dragalipatch](https://github.com/LukeFZ/DragaliPatch/releases/latest) with your [PC's local IP address](https://support.microsoft.com/en-us/windows/find-your-ip-address-in-windows-f21a9bbc-c582-55cd-35e0-73431160a1b9) to play on your local server. You must input this as `http://192.168.xxx.xxx` because without a `http` prefix, Dragalipatch assumes HTTPS which is not enabled on the development setup.

## Updating the server

The above `docker-compose.yml` represents a version of the server that was available at the time of writing. However, the server is always being updated. Each time there is an update to the main server component the `dragalia-api:4.0.42` version will be incremented. You can check the [package page](https://github.com/SapiensAnatis/Dawnshard/pkgs/container/dragalia-api) to see the latest versions. If you want to update your local server, change this tag in the file and run

```bash
docker-compose -f docker-compose.yml down
```

and then run the `docker-compose up` command above again.

## Running the website frontend

Running the website locally is more of an advanced topic which is out of the scope of this guide. This is because the 
Docker Compose setup can only run one service on the default HTTP port of 80. You can run the website on a different
port, using the image [dawnshard-website](https://github.com/SapiensAnatis/Dawnshard/pkgs/container/dawnshard-website)
image, but the website loads data from DragaliaAPI and browsers will refuse to make requests to it because it does not
support CORS.

See [[the advanced self-hosting guide|Self-hosting:-Advanced-deployment]] for more information on how to achieve this.

## Co-op support

Co-op support can be enabled for a self-hosted instance by setting up an instance of Photon Server. A guide for that [[can be found on this page|Self-hosting:-Photon-server]]. Unfortunately, this is unlikely to be feasible for most players as the licensing costs are incredibly expensive.

## Troubleshooting

### Failed to bind to port 80

If you are on Linux and you get an error like this:

```
Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint test dragaliaapi-1 (a1d851d369cb64e41f81f260f5471237a5ea029e3b0074daeca70a0d591f0f17): 
error while calling RootlessKit PortManager.AddPort(): cannot expose privileged port 80, you can add 'net.ipv4.ip_unprivileged_port_start=80' to /etc/sysctl.conf (currently 1024), or set CAP_NET_BIND_SERVICE on rootlesskit binary, or choose a larger port number (>= 1024): 
listen tcp4 0.0.0.0:80: bind: permission denied
```

This is because you are running Docker in non-root mode and binding to ports below 1024 is forbidden unless you are root. To change this setting, you can edit `/etc/sysctl.conf` as it says, or you can create a file at `/etc/sysctl.d/40-ports.conf` (the exact number doesnot matter)

```
net.ipv4.ip_unprivileged_port_start=80
```

Then run `sudo sysctl --system` to reload the config files.

Make sure you are aware of the security implications of this before you do it.
