Here is a quick guide for getting started with a self hosting setup. This guide focuses on Windows, but most of the steps should be generally applicable to other operating systems.

## Cloning and running the repository

1. Install dependencies. On Windows, [Docker Desktop](https://www.docker.com/products/docker-desktop/) is required to set up Docker and run Linux containers.
2. Get a copy of the code. If you are looking to contribute to the server code, use `git clone`, otherwise you can download the ZIP file using the button on GitHub and extract it. 
3. Navigate to the folder in which you have extracted / cloned the code in a file explorer.
4. Make a copy of the `.env.default` file and name it `.env`.
5. In the `.env` file, configure the variables. For a simple setup, only `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `DEVELOPER_TOKEN` are required. An example file might look like this:

```env
POSTGRES_USER=alberius
POSTGRES_PASSWORD=midgardsormr
DEVELOPER_TOKEN=token
```

6. Open a command-line inside the folder.
7. Run the command `docker compose -f docker-compose.yml -f docker-compose.override.yml up -d`.
   - For developers, it is much easier to open the solution and use the container tools in an IDE like Visual Studio or JetBrains Rider to deploy and test your changes.
8. Check all four containers have started correctly, and that there are no errors in the logs.
9. Check that the server is healthy by using a browser to navigate to `http://localhost/health`. It should return the text `Healthy`.


## Setting up a client

The docker-compose file will start the server on port 80, so you can use [Dragalipatch](https://github.com/LukeFZ/DragaliPatch/releases/latest) (see with your [PC's local IP address](https://support.microsoft.com/en-us/windows/find-your-ip-address-in-windows-f21a9bbc-c582-55cd-35e0-73431160a1b9) to play on your local server. You must input this as `http://192.168.xxx.xxx` because without a `http` prefix, Dragalipatch assumes HTTPS which is not enabled on the development setup.

