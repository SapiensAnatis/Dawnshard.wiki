Here is a quick guide for getting started with a self hosting setup. This guide focuses on Windows, but most of the steps should be generally applicable to other operating systems.

## Starting up the server.

1. Install dependencies. On Windows, [Docker Desktop](https://www.docker.com/products/docker-desktop/) is required to set up Docker and run Linux containers.
2. Create a folder for the server files.
3. Create a file called `docker-compose.yml`, with the following content:

```yaml
version: '3.4'

volumes:
  pgdata:

services:
  dragaliaapi:
    image: ghcr.io/sapiensanatis/dragalia-api:4.0.23
    environment:
      - ASPNETCORE_URLS=http://+:80
      - PostgresOptions__Username=$POSTGRES_USER
      - PostgresOptions__Password=$POSTGRES_PASSWORD
      - PostgresOptions__Database=$POSTGRES_DB
    ports:
      - "80:80"
    links:
      - postgres
    env_file:
      - .env

  postgres:
    hostname: postgres
    image: postgres:16
    env_file:
      - .env
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    hostname: redis
    image: redis:7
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
9. Check that the server is healthy by using a browser to navigate to `http://localhost/health`. It should return the text `Healthy`.


## Setting up a client

The docker-compose file will start the server on port 80, so you can use [Dragalipatch](https://github.com/LukeFZ/DragaliPatch/releases/latest) with your [PC's local IP address](https://support.microsoft.com/en-us/windows/find-your-ip-address-in-windows-f21a9bbc-c582-55cd-35e0-73431160a1b9) to play on your local server. You must input this as `http://192.168.xxx.xxx` because without a `http` prefix, Dragalipatch assumes HTTPS which is not enabled on the development setup.

## Updating the server

The above `docker-compose.yml` will pull the latest version of the server at the time. However, the server is always being updated. Each time there is an update to the main server component the `dragalia-api:4.0.23` version will be incremented. You can check the [package page](https://github.com/SapiensAnatis/Dawnshard/pkgs/container/dragalia-api) to see the latest versions. If you want to update your local server, change this tag in the file and run

```bash
docker-compose -f docker-compose.yml down
```

and then run the `docker-compose up` command above again.

## Co-op support

Co-op support can be enabled for a self-hosted instance by setting up an instance of Photon Server. A guide for that [can be found on this page](Setting-up-Photon-server). Unfortunately, this is unlikely to be feasible for most players as the licensing costs are incredibly expensive.
