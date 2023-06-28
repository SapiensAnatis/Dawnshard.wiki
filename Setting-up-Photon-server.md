Photon is the technology used to provide co-op functionality for the game. It is a peer-to-peer system with the server acting as one peer. Dragalia makes use of a custom plugin attached to the Photon Server product to manage game state; client expect to receive particular properties and events from the server. The code for the plugin is in the monorepo in DragaliaAPI.Photon.Plugin.

The steps below detail how to set up a Photon server to work with the project, either for local development or production. Note that if you want to run the Photon server for local development, the solution is configured to expect the server SDK placed in the root of the repository (it is git ignored for licensing reasons).

## How to set up a Photon server

### Part 1: Configuring Photon Server

1. Follow the [instructions from the Photon documentation](https://doc.photonengine.com/server/current/getting-started/photon-server-in-5min#ip_address_config) to setting up the server. Pay particular attention to step 7 if you intend to expose the server on a public or local IP address.
2. Install the plugin, by editing `LoadBalancing/GameServer/bin/plugin.config`. Below is a sample configuration:
  
