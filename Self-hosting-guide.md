Here is a quick guide for getting started with a self hosting setup. This guide focuses on Windows, but most of the steps should be generally applicable to other operating systems.

## Starting up the server.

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
      - ASPNETCORE_URLS=http://+:80
      - ConnectionStrings__Postgres=Host=postgres;User ID=${POSTGRES_USER};Password=${POSTGRES_PASSWORD};Database=${POSTGRES_DB}
      - ConnectionStrings__Redis=redis
    ports:
      - "80:80"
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

At this time, the easiest way to run the website is behind a reverse proxy, so that it and the API can serve from
the same origin.

CORS support could be implemented via configuration, depending on if there is interest. Contact the maintainer if you
would like to include the website in your self-hosted deployment.

## Co-op support

Co-op support can be enabled for a self-hosted instance by setting up an instance of Photon Server. A guide for that [can be found on this page](Setting-up-Photon-server). Unfortunately, this is unlikely to be feasible for most players as the licensing costs are incredibly expensive.


## Rotating banners

Banners can be configured by customising the [bannerConfig.json](https://github.com/SapiensAnatis/Dawnshard/blob/main/DragaliaAPI/DragaliaAPI/Resources/bannerConfig.json) configuration file. Note that the banners are completely editable and the server only uses the `Id` field to send to the client so that the client knows what images to render; the rate up characters, start date, and end date are not inherited from the actual banner.

However, it can be beneficial for the client to be kept up to date on custom banner information, particularly changed start and end dates. To this end, the [Dragalia Mod Tools](https://github.com/SapiensAnatis/DragaliaModTools) provide a `banner` command to update the client master asset based on a given `bannerConfig.json` file. This new master asset must then be packaged into a manifest and served via a custom CDN to clients. This is too complex to explain in this documentation but you may wish to refer to [DawnshardMods](https://github.com/SapiensAnatis/DawnshardMods) which is the collection of scripts that the main server uses to make these changes.

If you are running the server on Docker, you will need to bind mount your custom version of `bannerConfig.json` into the running container into `/app/Resources`. Review the [Docker documentation](https://docs.docker.com/engine/storage/bind-mounts/) for more details on how to do this.

For more information about the available banner IDs to put in the ID field, see below for a handy reference. This was obtained by querying the master asset's SQLite database.

<details>

<summary>Table of banner IDs</summary>
<br />

| Id |  Title | Start date | End date |
| :--- | :--- | :--- | :--- |
| 1020001 | Summon Showcase | 2017/12/31 15:00:00 | 2018/10/04 05:59:59 |
| 1020002 | The Winter Flower and the Tidal Power | 2018/10/04 06:00:00 | 2018/10/17 05:59:59 |
| 1020003 | Halloween Fantasia | 2018/10/17 06:00:00 | 2018/10/31 05:59:59 |
| 1020004 | The Desert Jewel and the Abyssal Flame | 2018/10/31 06:00:00 | 2018/11/15 05:59:59 |
| 1020005 | Winds of Hope | 2018/11/15 06:00:00 | 2018/11/30 05:59:59 |
| 1020006 | Enchanting Ensemble | 2018/11/30 06:00:00 | 2018/12/12 05:59:59 |
| 1020007 | Dragon Special | 2018/12/12 06:00:00 | 2018/12/17 05:59:59 |
| 1020008 | Dragonyule Defenders | 2018/12/17 06:00:00 | 2018/12/31 05:59:59 |
| 1020009 | Eastern Emissaries | 2018/12/31 06:00:00 | 2019/01/10 05:59:59 |
| 1020010 | Gala Dragalia | 2019/01/10 06:00:00 | 2019/01/15 05:59:59 |
| 1020011 | Circus of Dreams | 2019/01/15 06:00:00 | 2019/01/31 05:59:59 |
| 1020012 | Springtime Spree | 2019/01/31 06:00:00 | 2019/02/14 05:59:59 |
| 1020013 | Ardent Admirers | 2019/02/14 06:00:00 | 2019/02/22 05:59:59 |
| 1020014 | Dragon Special | 2019/02/22 06:00:00 | 2019/02/28 05:59:59 |
| 1020015 | Thunder and Splendor | 2019/02/28 06:00:00 | 2019/03/12 05:59:59 |
| 1020016 | The Accursed Archives | 2019/03/12 06:00:00 | 2019/03/20 05:59:59 |
| 1020017 | Water's Blessing | 2019/03/20 06:00:00 | 2019/03/27 05:59:59 |
| 1020018 | Gala Dragalia | 2019/03/27 06:00:00 | 2019/03/31 05:59:59 |
| 1020019 | The Hunt for Harmony | 2019/03/31 06:00:00 | 2019/04/12 05:59:59 |
| 1020020 | Dragon Special | 2019/04/12 06:00:00 | 2019/04/18 05:59:59 |
| 1020021 | Visions of Amity | 2019/04/18 06:00:00 | 2019/04/26 05:59:59 |
| 1020022 | Fire Emblem: Lost Heroes | 2019/04/26 06:00:00 | 2019/05/14 05:59:59 |
| 1020023 | Beauty in Motion | 2019/05/14 06:00:00 | 2019/05/27 05:59:59 |
| 1020024 | Eastern Emissaries | 2019/05/20 06:00:00 | 2019/05/27 05:59:59 |
| 1020025 | Gala Dragalia | 2019/05/27 06:00:00 | 2019/05/31 05:59:59 |
| 1020026 | Ambitions in Bloom | 2019/05/31 06:00:00 | 2019/06/12 05:59:59 |
| 1020027 | Dragon Special | 2019/06/08 06:00:00 | 2019/06/20 05:59:59 |
| 1020028 | Wedding Belles | 2019/06/20 06:00:00 | 2019/06/30 05:59:59 |
| 1020029 | Festival Phenoms | 2019/06/30 06:00:00 | 2019/07/11 05:59:59 |
| 1020030 | Flames of Reflection | 2019/07/11 06:00:00 | 2019/07/23 05:59:59 |
| 1020031 | Dragon Special | 2019/07/20 06:00:00 | 2019/07/26 05:59:59 |
| 1020032 | Gala Dragalia | 2019/07/26 06:00:00 | 2019/07/31 05:59:59 |
| 1020033 | A Splash of Adventure | 2019/07/31 06:00:00 | 2019/08/14 05:59:59 |
| 1020034 | A Crescendo of Courage | 2019/08/13 06:00:00 | 2019/08/23 05:59:59 |
| 1020035 | Ardent Admirers | 2019/08/22 06:00:00 | 2019/08/31 05:59:59 |
| 1020036 | Dragon Special | 2019/08/27 06:00:00 | 2019/08/31 05:59:59 |
| 1020037 | Windswept Warriors | 2019/08/31 06:00:00 | 2019/09/12 05:59:59 |
| 1020038 | Knights of Glory | 2019/09/12 06:00:00 | 2019/09/19 05:59:59 |
| 1020039 | Dragon Special | 2019/09/19 06:00:00 | 2019/09/27 05:59:59 |
| 1020040 | Gala Dragalia | 2019/09/27 06:00:00 | 2019/10/02 05:59:59 |
| 1020041 | Fractured Futures | 2019/10/04 06:00:00 | 2019/10/18 05:59:59 |
| 1020042 | Gala Dragalia | 2019/10/02 06:00:00 | 2019/10/04 05:59:59 |
| 1020043 | Dragon Special | 2019/10/11 06:00:00 | 2019/10/18 05:59:59 |
| 1020044 | Halloween Fantasia 2 | 2019/10/18 06:00:00 | 2019/10/31 05:59:59 |
| 1020045 | Stirring Shadows \(Part One\) | 2019/10/31 06:00:00 | 2019/11/12 05:59:59 |
| 1020046 | Stirring Shadows \(Part Two\) | 2019/11/04 06:00:00 | 2019/11/16 05:59:59 |
| 1020047 | Madcap Misfits | 2019/11/13 06:00:00 | 2019/11/28 05:59:59 |
| 1020048 | Gala Dragalia | 2019/11/28 06:00:00 | 2019/12/02 05:59:59 |
| 1020049 | Winter Wardens | 2019/12/02 06:00:00 | 2019/12/16 05:59:59 |
| 1020050 | Dragonyule Defenders 2 | 2019/12/12 06:00:00 | 2019/12/26 05:59:59 |
| 1020051 | Prize Showcase | 2019/12/26 06:00:00 | 2019/12/31 05:59:59 |
| 1020052 | New Year's Tidings: A Clawful Caper | 2019/12/31 06:00:00 | 2020/01/14 05:59:59 |
| 1020053 | Windswept Harbingers | 2020/01/14 06:00:00 | 2020/01/23 05:59:59 |
| 1020054 | Gala Dragalia | 2020/01/23 06:00:00 | 2020/01/29 05:59:59 |
| 1020055 | Monster Hunter: Primal Crisis \(Part One\) | 2020/01/29 06:00:00 | 2020/02/17 05:59:59 |
| 1020056 | Monster Hunter: Primal Crisis \(Part Two\) | 2020/02/04 06:00:00 | 2020/02/17 05:59:59 |
| 1020057 | Dulcet Delights | 2020/02/14 06:00:00 | 2020/02/28 05:59:59 |
| 1020058 | Flames of Reflection | 2020/01/14 06:00:00 | 2020/01/23 05:59:59 |
| 1020059 | Dragon Special | 2020/02/20 06:00:00 | 2020/02/28 05:59:59 |
| 1020060 | A Dash of Disaster \(Part One\) | 2020/02/28 06:00:00 | 2020/03/12 05:59:59 |
| 1020061 | A Dash of Disaster \(Part Two\) | 2020/03/03 06:00:00 | 2020/03/12 05:59:59 |
| 1020062 | Paragons of Piety | 2020/03/12 06:00:00 | 2020/03/27 05:59:59 |
| 1020063 | Dragon Special | 2020/03/23 06:00:00 | 2020/03/27 05:59:59 |
| 1020064 | Gala Dragalia | 2020/03/27 06:00:00 | 2020/04/02 05:59:59 |
| 1020065 | Scars of the Syndicate \(Part One\) | 2020/04/02 06:00:00 | 2020/04/13 05:59:59 |
| 1020066 | Summon Showcase \(Lazry and Gauld\) | 2020/04/13 06:00:00 | 2020/04/20 05:59:59 |
| 1020067 | Fire Emblem: Lost Heroes | 2020/04/20 06:00:00 | 2020/05/12 05:59:59 |
| 1020068 | Gala Dragalia | 2020/04/24 06:00:00 | 2020/04/30 05:59:59 |
| 1020069 | Fire Emblem: Kindred Ties \(Part One\) | 2020/04/30 06:00:00 | 2020/05/12 05:59:59 |
| 1020070 | Shadow's Blessing | 2020/02/28 06:00:00 | 2020/03/12 05:59:59 |
| 1020071 | Springtime Spree | 2020/03/12 06:00:00 | 2020/03/23 05:59:59 |
| 1020072 | Scars of the Syndicate \(Part Two\) | 2020/04/06 06:00:00 | 2020/04/13 05:59:59 |
| 1020073 | The Hunt for Harmony | 2020/04/13 06:00:00 | 2020/04/20 05:59:59 |
| 1020074 | Fire Emblem: Kindred Ties \(Part Two\) | 2020/05/04 06:00:00 | 2020/05/12 05:59:59 |
| 1020075 | Summon Showcase \(Forte and Yurius\) | 2020/05/12 06:00:00 | 2020/05/29 05:59:59 |
| 1020077 | Gala Dragalia | 2020/05/29 06:00:00 | 2020/06/03 05:59:59 |
| 1020078 | Dragon Special | 2020/05/22 06:00:00 | 2020/05/29 05:59:59 |
| 1020079 | Light Focus | 2020/06/03 06:00:00 | 2020/06/12 05:59:59 |
| 1020080 | Nadine and Linnea's United Front | 2020/06/12 06:00:00 | 2020/06/22 05:59:59 |
| 1020081 | Halloween Fantasia 2 | 2020/06/19 06:00:00 | 2020/06/29 05:59:59 |
| 1020082 | Dragon Special | 2020/06/22 06:00:00 | 2020/06/29 05:59:59 |
| 1020083 | Gala Dragalia | 2020/06/29 06:00:00 | 2020/07/03 05:59:59 |
| 1020084 | Water Focus | 2020/07/03 06:00:00 | 2020/07/15 05:59:59 |
| 1020085 | Gala Dragalia Remix | 2020/07/15 06:00:00 | 2020/07/18 05:59:59 |
| 1020086 | A Splash of Adventure | 2020/07/20 06:00:00 | 2020/07/28 05:59:59 |
| 1020087 | Dragon Special | 2020/07/18 06:00:00 | 2020/07/30 05:59:59 |
| 1020088 | Gala Dragalia | 2020/07/30 06:00:00 | 2020/08/04 05:59:59 |
| 1020089 | Wind Focus | 2020/08/04 06:00:00 | 2020/08/14 05:59:59 |
| 1020090 | Gala Dragalia Remix | 2020/08/14 06:00:00 | 2020/08/17 05:59:59 |
| 1020091 | Dragon Special | 2020/08/17 06:00:00 | 2020/08/29 05:59:59 |
| 1020092 | A Crescendo of Courage | 2020/08/18 06:00:00 | 2020/08/28 05:59:59 |
| 1020093 | Gala Dragalia | 2020/08/29 06:00:00 | 2020/09/03 05:59:59 |
| 1020094 | Light Focus | 2020/09/03 06:00:00 | 2020/09/07 05:59:59 |
| 1020095 | Shadow Focus | 2020/09/07 06:00:00 | 2020/09/12 05:59:59 |
| 1020096 | Gala Dragalia Remix | 2020/09/12 06:00:00 | 2020/09/15 05:59:59 |
| 1020097 | Flame Focus | 2020/09/15 06:00:00 | 2020/09/21 05:59:59 |
| 1020098 | Dragon Special | 2020/09/21 06:00:00 | 2020/09/27 05:59:59 |
| 1020099 | Gala Dragalia | 2020/09/27 06:00:00 | 2020/09/30 05:59:59 |
| 1020100 | Gala Dragalia | 2020/09/30 06:00:00 | 2020/10/05 05:59:59 |
| 1020101 | Prize Showcase | 2020/10/05 06:00:00 | 2020/10/12 05:59:59 |
| 1020102 | Dragon Special | 2020/10/12 06:00:00 | 2020/10/16 05:59:59 |
| 1020103 | Gala Dragalia Remix | 2020/10/16 06:00:00 | 2020/10/19 05:59:59 |
| 1020104 | Dulcet Delights | 2020/10/23 06:00:00 | 2020/10/30 05:59:59 |
| 1020105 | Gala Dragalia | 2020/10/30 06:00:00 | 2020/11/04 05:59:59 |
| 1020106 | The Phantom's Ransom | 2020/11/04 06:00:00 | 2020/11/13 05:59:59 |
| 1020107 | Gala Dragalia Remix | 2020/11/13 06:00:00 | 2020/11/16 05:59:59 |
| 1020108 | New Year's Tidings: A Clawful Caper | 2020/11/16 06:00:00 | 2020/11/27 05:59:59 |
| 1020109 | Gala Dragalia | 2020/11/27 06:00:00 | 2020/11/30 05:59:59 |
| 1020110 | Princess Connect! Re: Dive\\nA Voracious Visitor | 2020/11/30 06:00:00 | 2020/12/07 05:59:59 |
| 1020111 | Stirring Shadows | 2020/10/19 06:00:00 | 2020/10/23 05:59:59 |
| 1020112 | Light Focus | 2020/12/07 06:00:00 | 2020/12/15 05:59:59 |
| 1020113 | Gala Dragalia Remix | 2020/12/15 06:00:00 | 2020/12/18 05:59:59 |
| 1020114 | Dragonyule Defenders 2 | 2020/12/18 06:00:00 | 2020/12/28 05:59:59 |
| 1020115 | Gala Dragalia | 2020/12/28 06:00:00 | 2020/12/31 05:59:59 |
| 1020116 | Cursed Connections \(Part One\) | 2020/12/31 06:00:00 | 2021/01/07 05:59:59 |
| 1020117 | Cursed Connections \(Part Two\) | 2021/01/07 06:00:00 | 2021/01/14 05:59:59 |
| 1020118 | Gala Dragalia Remix | 2021/01/14 06:00:00 | 2021/01/18 05:59:59 |
| 1020119 | Shadow Focus | 2021/01/18 06:00:00 | 2021/01/27 05:59:59 |
| 1020120 | Gala Dragalia | 2021/01/27 06:00:00 | 2021/01/31 05:59:59 |
| 1020121 | Caged Desire \(Part One\) | 2021/01/31 06:00:00 | 2021/02/06 05:59:59 |
| 1020122 | Caged Desire \(Part Two\) | 2021/02/06 06:00:00 | 2021/02/12 05:59:59 |
| 1020123 | Gala Dragalia Remix | 2021/02/12 06:00:00 | 2021/02/16 05:59:59 |
| 1020124 | Prize Showcase | 2021/02/16 06:00:00 | 2021/02/22 05:59:59 |
| 1020125 | Dragon Special | 2021/02/22 06:00:00 | 2021/02/26 05:59:59 |
| 1020126 | Gala Dragalia | 2021/02/26 06:00:00 | 2021/03/03 05:59:59 |
| 1020127 | Divine Deception | 2021/03/03 06:00:00 | 2021/03/12 05:59:59 |
| 1020128 | Gala Dragalia Remix | 2021/03/12 06:00:00 | 2021/03/15 05:59:59 |
| 1020129 | Dragon Special | 2021/03/15 06:00:00 | 2021/03/22 05:59:59 |
| 1020130 | Light Focus | 2021/03/22 06:00:00 | 2021/03/27 05:59:59 |
| 1020131 | Gala Dragalia | 2021/03/27 06:00:00 | 2021/04/02 05:59:59 |
| 1020132 | Prize Showcase | 2021/04/02 06:00:00 | 2021/04/09 05:59:59 |
| 1020133 | Dragon Special | 2021/04/09 06:00:00 | 2021/04/15 05:59:59 |
| 1020134 | Gala Dragalia Remix | 2021/04/15 06:00:00 | 2021/04/19 05:59:59 |
| 1020135 | Halloween Fantasia | 2021/04/19 06:00:00 | 2021/04/28 05:59:59 |
| 1020136 | Gala Dragalia | 2021/04/28 06:00:00 | 2021/05/03 05:59:59 |
| 1020137 | Prize Showcase | 2021/05/03 06:00:00 | 2021/05/13 05:59:59 |
| 1020138 | Gala Dragalia Remix | 2021/05/13 06:00:00 | 2021/05/17 05:59:59 |
| 1020139 | Heroes of Fire Emblem | 2021/05/17 06:00:00 | 2021/05/28 05:59:59 |
| 1020140 | Gala Dragalia | 2021/05/28 06:00:00 | 2021/06/03 05:59:59 |
| 1020141 | Prize Showcase | 2021/06/03 06:00:00 | 2021/06/15 05:59:59 |
| 1020143 | Gala Dragalia Remix | 2021/06/15 06:00:00 | 2021/06/20 05:59:59 |
| 1020144 | Water Focus | 2021/06/20 06:00:00 | 2021/06/30 05:59:59 |
| 1020145 | Gala Dragalia | 2021/06/30 06:00:00 | 2021/07/05 05:59:59 |
| 1020146 | Toll of the Deep | 2021/07/05 06:00:00 | 2021/07/15 05:59:59 |
| 1020147 | Gala Dragalia Remix | 2021/07/15 06:00:00 | 2021/07/19 05:59:59 |
| 1020148 | Thousand-Day Celebration Showcase | 2021/07/19 06:00:00 | 2021/07/30 05:59:59 |
| 1020149 | Gala Dragalia | 2021/07/30 06:00:00 | 2021/08/04 05:59:59 |
| 1020150 | Prize Showcase | 2021/08/04 06:00:00 | 2021/08/13 05:59:59 |
| 1020151 | Gala Dragalia Remix | 2021/08/13 06:00:00 | 2021/08/17 05:59:59 |
| 1020152 | Flame Focus | 2021/08/17 06:00:00 | 2021/08/30 05:59:59 |
| 1020153 | Gala Dragalia | 2021/08/30 06:00:00 | 2021/09/03 05:59:59 |
| 1020154 | Prize Showcase | 2021/09/03 06:00:00 | 2021/09/13 05:59:59 |
| 1020155 | Gala Dragalia Remix | 2021/09/13 06:00:00 | 2021/09/17 05:59:59 |
| 1020156 | Shadow Focus | 2021/09/17 06:00:00 | 2021/09/27 05:59:59 |
| 1020157 | Gala Dragalia | 2021/09/27 06:00:00 | 2021/09/30 05:59:59 |
| 1020158 | Gala Dragalia | 2021/09/30 06:00:00 | 2021/10/05 05:59:59 |
| 1020159 | Prize Showcase | 2021/10/05 06:00:00 | 2021/10/15 05:59:59 |
| 1020160 | Gala Dragalia Remix | 2021/10/15 06:00:00 | 2021/10/18 05:59:59 |
| 1020161 | Wind Focus | 2021/10/18 06:00:00 | 2021/10/29 05:59:59 |
| 1020162 | Gala Dragalia | 2021/10/29 06:00:00 | 2021/11/04 05:59:59 |
| 1020163 | Halloween Fantasia | 2021/11/04 06:00:00 | 2021/11/12 05:59:59 |
| 1020164 | Gala Dragalia Remix | 2021/11/12 06:00:00 | 2021/11/16 05:59:59 |
| 1020165 | Water Focus | 2021/11/16 06:00:00 | 2021/11/29 05:59:59 |
| 1020166 | Gala Dragalia | 2021/11/29 06:00:00 | 2021/12/03 05:59:59 |
| 1020167 | Prize Showcase | 2021/12/03 06:00:00 | 2021/12/15 05:59:59 |
| 1020168 | Gala Dragalia Remix | 2021/12/15 06:00:00 | 2021/12/20 05:59:59 |
| 1020169 | Dragon Special | 2021/12/20 06:00:00 | 2021/12/31 05:59:59 |
| 1020170 | Gala Dragalia | 2021/12/31 06:00:00 | 2022/01/05 05:59:59 |
| 1020171 | Prize Showcase | 2022/01/05 06:00:00 | 2022/01/13 05:59:59 |
| 1020172 | Gala Dragalia Remix | 2022/01/13 06:00:00 | 2022/01/18 05:59:59 |
| 1020173 | Light Focus | 2022/01/18 06:00:00 | 2022/01/31 05:59:59 |
| 1020174 | Gala Dragalia | 2022/01/31 06:00:00 | 2022/02/04 05:59:59 |
| 1020175 | Prize Showcase | 2022/02/04 06:00:00 | 2022/02/14 05:59:59 |
| 1020176 | Gala Dragalia Remix | 2022/02/14 06:00:00 | 2022/02/17 05:59:59 |
| 1020177 | Wind Focus | 2022/02/17 06:00:00 | 2022/02/28 05:59:59 |
| 1020178 | Gala Dragalia | 2022/02/28 06:00:00 | 2022/03/04 05:59:59 |
| 1020179 | Prize Showcase | 2022/03/04 06:00:00 | 2022/03/14 05:59:59 |
| 1020180 | Gala Dragalia Remix | 2022/03/14 06:00:00 | 2022/03/17 05:59:59 |
| 1020181 | Flame Focus | 2022/03/17 06:00:00 | 2022/03/27 05:59:59 |
| 1020182 | Gala Dragalia | 2022/03/27 06:00:00 | 2022/03/31 05:59:59 |
| 1020183 | Gala Dragalia | 2022/03/31 06:00:00 | 2022/04/06 05:59:59 |
| 1020184 | Sigil Spotlight | 2022/04/06 06:00:00 | 2022/04/15 05:59:59 |
| 1020185 | Gala Dragalia Remix | 2022/04/15 06:00:00 | 2022/04/18 05:59:59 |
| 1020186 | Sigil Spotlight | 2022/04/18 06:00:00 | 2022/04/27 05:59:59 |
| 1020187 | Gala Dragalia | 2022/04/27 06:00:00 | 2022/05/02 05:59:59 |
| 1020188 | Sigil Spotlight | 2022/05/02 06:00:00 | 2022/05/13 05:59:59 |
| 1020189 | Gala Dragalia Remix | 2022/05/13 06:00:00 | 2022/05/16 05:59:59 |
| 1020190 | Sigil Spotlight | 2022/05/16 06:00:00 | 2022/05/30 05:59:59 |
| 1020191 | Gala Dragalia | 2022/05/30 06:00:00 | 2022/06/03 05:59:59 |
| 1020192 | Sigil Spotlight | 2022/06/03 06:00:00 | 2022/06/14 05:59:59 |
| 1020193 | Gala Dragalia Remix | 2022/06/14 06:00:00 | 2022/06/17 05:59:59 |
| 1020194 | Sigil Spotlight | 2022/06/17 06:00:00 | 2022/06/29 05:59:59 |
| 1020195 | Gala Dragalia | 2022/06/29 06:00:00 | 2022/07/04 05:59:59 |
| 1020196 | Sigil Spotlight | 2022/07/04 06:00:00 | 2022/07/15 05:59:59 |
| 1020197 | Gala Dragalia Remix | 2022/07/15 06:00:00 | 2022/07/19 05:59:59 |
| 1020198 | Sigil Spotlight | 2022/07/19 06:00:00 | 2022/07/29 05:59:59 |
| 1020199 | Gala Dragalia | 2022/07/29 06:00:00 | 2022/08/03 05:59:59 |
| 1020200 | Sigil Spotlight | 2022/08/03 06:00:00 | 2022/08/15 05:59:59 |
| 1020201 | Gala Dragalia Remix | 2022/08/15 06:00:00 | 2022/08/18 05:59:59 |
| 1020202 | Sigil Spotlight | 2022/08/18 06:00:00 | 2022/08/29 05:59:59 |
| 1020203 | Gala Dragalia | 2022/08/29 06:00:00 | 2022/09/02 05:59:59 |
| 1020204 | Sigil Spotlight | 2022/09/02 06:00:00 | 2022/09/16 05:59:59 |
| 1020205 | Gala Dragalia Remix | 2022/09/16 06:00:00 | 2022/09/20 05:59:59 |
| 1020206 | Sigil Spotlight | 2022/09/20 06:00:00 | 2022/09/29 05:59:59 |
| 1020207 | Gala Dragalia | 2022/09/29 06:00:00 | 2022/10/04 05:59:59 |
| 1020208 | Sigil Spotlight | 2022/10/04 06:00:00 | 2022/10/14 05:59:59 |
| 1020209 | Gala Dragalia Remix | 2022/10/14 06:00:00 | 2022/10/17 05:59:59 |
| 1020210 | Sigil Spotlight | 2022/10/17 06:00:00 | 2022/10/28 05:59:59 |
| 1020211 | Gala Dragalia | 2022/10/28 06:00:00 | 2022/11/02 05:59:59 |
| 1020212 | Sigil Spotlight | 2022/11/02 06:00:00 | 2022/11/15 05:59:59 |
| 1020213 | Gala Dragalia Remix | 2022/11/15 06:00:00 | 2022/11/18 05:59:59 |
| 1020214 | Sigil Spotlight | 2022/11/18 06:00:00 | 2022/11/30 05:59:59 |
| 1040001 | 5★ Adventurer Summon | 2017/12/31 15:00:00 | 2030/12/31 05:59:59 |
| 1050001 | Platinum Showcase | 2018/11/22 06:00:00 | 2018/11/25 05:59:59 |
| 1050002 | Platinum Showcase | 2018/11/25 06:00:00 | 2018/11/28 05:59:59 |
| 1050003 | Platinum Showcase | 2018/11/28 06:00:00 | 2018/12/01 05:59:59 |
| 1050004 | Platinum Showcase | 2019/04/26 06:00:00 | 2019/05/14 05:59:59 |
| 1050005 | Platinum Showcase | 2019/04/30 06:00:00 | 2019/05/14 05:59:59 |
| 1050006 | Platinum Showcase | 2019/09/27 06:00:00 | 2019/10/11 05:59:59 |
| 1050007 | Platinum Showcase | 2019/12/31 06:00:00 | 2020/01/14 05:59:59 |
| 1050008 | Platinum Showcase | 2019/12/31 06:00:00 | 2020/01/14 05:59:59 |
| 1050009 | Platinum Showcase | 2020/03/27 06:00:00 | 2020/04/13 05:59:59 |
| 1050010 | Platinum Showcase | 2020/03/27 06:00:00 | 2020/04/13 05:59:59 |
| 1050011 | Platinum Showcase | 2020/05/22 06:00:00 | 2020/05/29 05:59:59 |
| 1050012 | Platinum Showcase | 2020/06/03 06:00:00 | 2020/06/12 05:59:59 |
| 1050013 | Platinum Showcase | 2020/06/22 06:00:00 | 2020/06/29 05:59:59 |
| 1050014 | Platinum Showcase | 2020/07/03 06:00:00 | 2020/07/15 05:59:59 |
| 1050015 | Platinum Showcase | 2020/07/18 06:00:00 | 2020/07/30 05:59:59 |
| 1050016 | Platinum Showcase | 2020/08/04 06:00:00 | 2020/08/14 05:59:59 |
| 1050017 | Platinum Showcase | 2020/08/17 06:00:00 | 2020/08/29 05:59:59 |
| 1050018 | Platinum Showcase | 2020/09/03 06:00:00 | 2020/09/07 05:59:59 |
| 1050019 | Platinum Showcase | 2020/09/07 06:00:00 | 2020/09/12 05:59:59 |
| 1050020 | Platinum Showcase | 2020/09/15 06:00:00 | 2020/09/21 05:59:59 |
| 1050021 | Platinum Showcase | 2020/09/21 06:00:00 | 2020/09/27 05:59:59 |
| 1050022 | Platinum Showcase | 2020/09/27 06:00:00 | 2020/10/05 05:59:59 |
| 1050023 | Platinum Showcase | 2020/10/09 06:00:00 | 2020/10/12 05:59:59 |
| 1050024 | Platinum Showcase | 2020/10/12 06:00:00 | 2020/10/16 05:59:59 |
| 1050025 | Platinum Showcase | 2020/10/22 06:00:00 | 2020/10/30 05:59:59 |
| 1050026 | Platinum Showcase | 2020/10/30 06:00:00 | 2020/11/04 05:59:59 |
| 1050027 | Platinum Showcase | 2020/11/06 06:00:00 | 2020/11/13 05:59:59 |
| 1050028 | Platinum Showcase | 2020/11/23 06:00:00 | 2020/11/27 05:59:59 |
| 1050030 | Platinum Showcase | 2020/12/21 06:00:00 | 2020/12/28 05:59:59 |
| 1050031 | Platinum Showcase | 2021/01/18 06:00:00 | 2021/01/27 05:59:59 |
| 1050032 | Platinum Showcase | 2021/02/16 06:00:00 | 2021/02/26 05:59:59 |
| 1050033 | Platinum Showcase | 2021/03/19 06:00:00 | 2021/03/27 05:59:59 |
| 1050034 | Platinum Showcase | 2021/03/27 06:00:00 | 2021/04/12 05:59:59 |
| 1050035 | Platinum Showcase | 2021/04/19 06:00:00 | 2021/04/28 05:59:59 |
| 1050036 | Platinum Showcase | 2021/05/17 06:00:00 | 2021/05/28 05:59:59 |
| 1050037 | Platinum Showcase | 2021/04/30 06:00:00 | 2021/05/13 05:59:59 |
| 1050038 | Platinum Showcase | 2021/06/20 06:00:00 | 2021/06/30 05:59:59 |
| 1050039 | Platinum Showcase | 2021/07/05 06:00:00 | 2021/07/15 05:59:59 |
| 1050040 | Platinum Showcase | 2021/07/19 06:00:00 | 2021/07/30 05:59:59 |
| 1050041 | Platinum Showcase | 2021/08/17 06:00:00 | 2021/08/30 05:59:59 |
| 1050042 | Platinum Showcase | 2021/09/17 06:00:00 | 2021/09/27 05:59:59 |
| 1050043 | Platinum Showcase | 2021/09/27 06:00:00 | 2021/10/18 05:59:59 |
| 1050044 | Platinum Showcase | 2021/10/29 06:00:00 | 2021/11/16 05:59:59 |
| 1050045 | Platinum Showcase | 2021/11/16 06:00:00 | 2021/11/29 05:59:59 |
| 1050046 | Platinum Showcase | 2022/01/18 06:00:00 | 2022/01/31 05:59:59 |
| 1050047 | Platinum Showcase | 2022/02/17 06:00:00 | 2022/02/28 05:59:59 |
| 1050048 | Platinum Showcase | 2022/03/17 06:00:00 | 2022/03/27 05:59:59 |
| 1050049 | Platinum Showcase | 2022/04/06 06:00:00 | 2022/04/15 05:59:59 |
| 1050050 | Platinum Showcase | 2022/04/06 06:00:00 | 2022/04/15 05:59:59 |
| 1050051 | Platinum Showcase | 2022/04/06 06:00:00 | 2022/04/15 05:59:59 |
| 1050052 | Platinum Showcase | 2022/04/06 06:00:00 | 2022/04/15 05:59:59 |
| 1050053 | Platinum Showcase | 2022/04/06 06:00:00 | 2022/04/15 05:59:59 |
| 1050054 | Platinum Showcase | 2022/04/18 06:00:00 | 2022/04/27 05:59:59 |
| 1050055 | Platinum Showcase | 2022/04/18 06:00:00 | 2022/04/27 05:59:59 |
| 1050056 | Platinum Showcase | 2022/04/18 06:00:00 | 2022/04/27 05:59:59 |
| 1050057 | Platinum Showcase | 2022/04/18 06:00:00 | 2022/04/27 05:59:59 |
| 1050058 | Platinum Showcase | 2022/04/18 06:00:00 | 2022/04/27 05:59:59 |
| 1050059 | Platinum Showcase | 2022/04/27 06:00:00 | 2022/05/02 05:59:59 |
| 1050060 | Platinum Showcase | 2022/05/02 06:00:00 | 2022/05/13 05:59:59 |
| 1050061 | Platinum Showcase | 2022/05/02 06:00:00 | 2022/05/13 05:59:59 |
| 1050062 | Platinum Showcase | 2022/05/02 06:00:00 | 2022/05/13 05:59:59 |
| 1050063 | Platinum Showcase | 2022/05/02 06:00:00 | 2022/05/13 05:59:59 |
| 1050064 | Platinum Showcase | 2022/05/02 06:00:00 | 2022/05/13 05:59:59 |
| 1050065 | Platinum Showcase | 2022/05/16 06:00:00 | 2022/05/30 05:59:59 |
| 1050066 | Platinum Showcase | 2022/05/16 06:00:00 | 2022/05/30 05:59:59 |
| 1050067 | Platinum Showcase | 2022/05/16 06:00:00 | 2022/05/30 05:59:59 |
| 1050068 | Platinum Showcase | 2022/05/16 06:00:00 | 2022/05/30 05:59:59 |
| 1050069 | Platinum Showcase | 2022/05/16 06:00:00 | 2022/05/30 05:59:59 |
| 1050071 | Platinum Showcase | 2022/06/03 06:00:00 | 2022/06/14 05:59:59 |
| 1050072 | Platinum Showcase | 2022/06/03 06:00:00 | 2022/06/14 05:59:59 |
| 1050073 | Platinum Showcase | 2022/06/03 06:00:00 | 2022/06/14 05:59:59 |
| 1050074 | Platinum Showcase | 2022/06/03 06:00:00 | 2022/06/14 05:59:59 |
| 1050075 | Platinum Showcase | 2022/06/03 06:00:00 | 2022/06/14 05:59:59 |
| 1050076 | Platinum Showcase | 2022/06/17 06:00:00 | 2022/06/29 05:59:59 |
| 1050077 | Platinum Showcase | 2022/06/17 06:00:00 | 2022/06/29 05:59:59 |
| 1050078 | Platinum Showcase | 2022/06/17 06:00:00 | 2022/06/29 05:59:59 |
| 1050079 | Platinum Showcase | 2022/06/17 06:00:00 | 2022/06/29 05:59:59 |
| 1050080 | Platinum Showcase | 2022/06/17 06:00:00 | 2022/06/29 05:59:59 |
| 1050081 | Platinum Showcase | 2022/07/04 06:00:00 | 2022/07/15 05:59:59 |
| 1050082 | Platinum Showcase | 2022/07/04 06:00:00 | 2022/07/15 05:59:59 |
| 1050083 | Platinum Showcase | 2022/07/04 06:00:00 | 2022/07/15 05:59:59 |
| 1050084 | Platinum Showcase | 2022/07/04 06:00:00 | 2022/07/15 05:59:59 |
| 1050085 | Platinum Showcase | 2022/07/04 06:00:00 | 2022/07/15 05:59:59 |
| 1050086 | Platinum Showcase | 2022/07/19 06:00:00 | 2022/07/29 05:59:59 |
| 1050087 | Platinum Showcase | 2022/07/19 06:00:00 | 2022/07/29 05:59:59 |
| 1050088 | Platinum Showcase | 2022/07/19 06:00:00 | 2022/07/29 05:59:59 |
| 1050089 | Platinum Showcase | 2022/07/19 06:00:00 | 2022/07/29 05:59:59 |
| 1050090 | Platinum Showcase | 2022/07/19 06:00:00 | 2022/07/29 05:59:59 |
| 1050091 | Platinum Showcase | 2022/07/29 06:00:00 | 2022/08/03 05:59:59 |
| 1050092 | Platinum Showcase | 2022/08/03 06:00:00 | 2022/08/15 05:59:59 |
| 1050093 | Platinum Showcase | 2022/08/03 06:00:00 | 2022/08/15 05:59:59 |
| 1050094 | Platinum Showcase | 2022/08/03 06:00:00 | 2022/08/15 05:59:59 |
| 1050095 | Platinum Showcase | 2022/08/03 06:00:00 | 2022/08/15 05:59:59 |
| 1050096 | Platinum Showcase | 2022/08/03 06:00:00 | 2022/08/15 05:59:59 |
| 1050097 | Platinum Showcase | 2022/08/18 06:00:00 | 2022/08/29 05:59:59 |
| 1050098 | Platinum Showcase | 2022/08/18 06:00:00 | 2022/08/29 05:59:59 |
| 1050099 | Platinum Showcase | 2022/08/18 06:00:00 | 2022/08/29 05:59:59 |
| 1050100 | Platinum Showcase | 2022/08/18 06:00:00 | 2022/08/29 05:59:59 |
| 1050101 | Platinum Showcase | 2022/08/18 06:00:00 | 2022/08/29 05:59:59 |
| 1050103 | Platinum Showcase | 2022/09/02 06:00:00 | 2022/09/16 05:59:59 |
| 1050104 | Platinum Showcase | 2022/09/02 06:00:00 | 2022/09/16 05:59:59 |
| 1050105 | Platinum Showcase | 2022/09/02 06:00:00 | 2022/09/16 05:59:59 |
| 1050106 | Platinum Showcase | 2022/09/02 06:00:00 | 2022/09/16 05:59:59 |
| 1050107 | Platinum Showcase | 2022/09/02 06:00:00 | 2022/09/16 05:59:59 |
| 1050108 | Platinum Showcase | 2022/09/20 06:00:00 | 2022/09/29 05:59:59 |
| 1050109 | Platinum Showcase | 2022/09/20 06:00:00 | 2022/09/29 05:59:59 |
| 1050110 | Platinum Showcase | 2022/09/20 06:00:00 | 2022/09/29 05:59:59 |
| 1050111 | Platinum Showcase | 2022/09/20 06:00:00 | 2022/09/29 05:59:59 |
| 1050112 | Platinum Showcase | 2022/09/20 06:00:00 | 2022/09/29 05:59:59 |
| 1050113 | Platinum Showcase | 2022/10/04 06:00:00 | 2022/10/14 05:59:59 |
| 1050114 | Platinum Showcase | 2022/10/04 06:00:00 | 2022/10/14 05:59:59 |
| 1050115 | Platinum Showcase | 2022/10/04 06:00:00 | 2022/10/14 05:59:59 |
| 1050116 | Platinum Showcase | 2022/10/04 06:00:00 | 2022/10/14 05:59:59 |
| 1050117 | Platinum Showcase | 2022/10/04 06:00:00 | 2022/10/14 05:59:59 |
| 1050118 | Platinum Showcase | 2022/10/17 06:00:00 | 2022/10/28 05:59:59 |
| 1050119 | Platinum Showcase | 2022/10/17 06:00:00 | 2022/10/28 05:59:59 |
| 1050120 | Platinum Showcase | 2022/10/17 06:00:00 | 2022/10/28 05:59:59 |
| 1050121 | Platinum Showcase | 2022/10/17 06:00:00 | 2022/10/28 05:59:59 |
| 1050122 | Platinum Showcase | 2022/10/17 06:00:00 | 2022/10/28 05:59:59 |
| 1050123 | Platinum Showcase | 2022/10/28 06:00:00 | 2022/11/02 05:59:59 |
| 1050124 | Platinum Showcase | 2022/11/02 06:00:00 | 2022/11/15 05:59:59 |
| 1050125 | Platinum Showcase | 2022/11/02 06:00:00 | 2022/11/15 05:59:59 |
| 1050126 | Platinum Showcase | 2022/11/02 06:00:00 | 2022/11/15 05:59:59 |
| 1050127 | Platinum Showcase | 2022/11/02 06:00:00 | 2022/11/15 05:59:59 |
| 1050128 | Platinum Showcase | 2022/11/02 06:00:00 | 2022/11/15 05:59:59 |
| 1050129 | Platinum Showcase | 2022/11/18 06:00:00 | 2022/11/30 05:59:59 |
| 1050130 | Platinum Showcase | 2022/11/18 06:00:00 | 2022/11/30 05:59:59 |
| 1050131 | Platinum Showcase | 2022/11/18 06:00:00 | 2022/11/30 05:59:59 |
| 1050132 | Platinum Showcase | 2022/11/18 06:00:00 | 2022/11/30 05:59:59 |
| 1050133 | Platinum Showcase | 2022/11/18 06:00:00 | 2022/11/30 05:59:59 |
| 1060001 | 5★ Dragon Summon | 2017/12/31 15:00:00 | 2030/12/31 05:59:59 |
| 1080001 | Dragalia Scratch-A-Thon | 2021/07/05 06:00:00 | 2021/07/30 05:59:59 |
| 1080002 | Dragalia Scratch-A-Thon | 2021/09/27 06:00:00 | 2021/11/15 05:59:59 |
| 1080003 | Dragalia Scratch-A-Thon | 2022/03/27 06:00:00 | 2022/04/16 05:59:59 |
| 1090001 | 5★ Adventurer Summon+ | 2021/07/27 06:00:00 | 2021/08/27 05:59:59 |
| 1090002 | 5★ Adventurer Summon+ | 2021/08/27 06:00:00 | 2021/09/27 05:59:59 |
| 1090003 | 5★ Adventurer Summon+ | 2021/09/27 06:00:00 | 2021/10/28 05:59:59 |
| 1090004 | 5★ Adventurer Summon+ | 2021/10/28 06:00:00 | 2021/11/26 05:59:59 |
| 1090005 | 5★ Adventurer Summon+ | 2021/11/26 06:00:00 | 2021/12/24 05:59:59 |
| 1090006 | 5★ Adventurer Summon+ | 2021/12/24 06:00:00 | 2022/01/25 05:59:59 |
| 1090007 | 5★ Adventurer Summon+ | 2022/01/25 06:00:00 | 2022/02/25 05:59:59 |
| 1090008 | 5★ Adventurer Summon+ | 2022/02/25 06:00:00 | 2022/03/25 05:59:59 |
| 1090009 | 5★ Adventurer Summon+ | 2022/03/25 06:00:00 | 2022/04/25 05:59:59 |
| 1090010 | 5★ Adventurer Summon+ | 2022/04/25 06:00:00 | 2030/12/31 05:59:59 |
| 1100001 | 5★ Dragon Summon+ | 2021/09/27 06:00:00 | 2021/10/28 05:59:59 |
| 1100002 | 5★ Dragon Summon+ | 2021/10/28 06:00:00 | 2021/11/26 05:59:59 |
| 1100003 | 5★ Dragon Summon+ | 2021/11/26 06:00:00 | 2021/12/24 05:59:59 |
| 1100004 | 5★ Dragon Summon+ | 2021/12/24 06:00:00 | 2022/01/25 05:59:59 |
| 1100005 | 5★ Dragon Summon+ | 2022/01/25 06:00:00 | 2022/02/25 05:59:59 |
| 1100006 | 5★ Dragon Summon+ | 2022/02/25 06:00:00 | 2022/03/25 05:59:59 |
| 1100007 | 5★ Dragon Summon+ | 2022/03/25 06:00:00 | 2022/04/25 05:59:59 |
| 1100008 | 5★ Dragon Summon+ | 2022/04/25 06:00:00 | 2030/12/31 05:59:59 |
| 1110001 | Platinum Showcase Deluxe | 2021/10/18 06:00:00 | 2021/10/29 05:59:59 |
| 1110002 | Platinum Showcase Deluxe | 2022/05/30 06:00:00 | 2022/06/03 05:59:59 |
| 1110003 | Platinum Showcase Deluxe | 2022/08/29 06:00:00 | 2022/09/02 05:59:59 |



</details>
