# AnotherScape Beta

[AnotherScape 1.0.103](https://github.com/Sandy64209/anotherscape-beta/releases/tag/beta) runs on Minecraft Java 1.21.1 with NeoForge 21.1.250 and 64-bit Java 21. Use matching client and server versions.

[Download the client](https://github.com/Sandy64209/anotherscape-beta/releases/download/beta/AnotherScape-Beta.zip) · [Download the dedicated server](https://github.com/Sandy64209/anotherscape-beta/releases/download/beta/AnotherScape-Modpack-1.0.103-Server.zip)

## Before upgrading

Back up the entire world while Minecraft is closed. Crownward replaces the old
Spawn Hub. Move custom builds and storage before updating, especially within
X and Z −82 through 82 and Y 60 through 136 in the Spawn Hub dimension.
Stay in the hub while construction finishes. Leave and re-enter if construction
has paused because the hub was empty.

Open `/ge` and choose **Collect all** to collect items returned from older
Grand Exchange listings. For a rollback, restore the matching world backup,
client and server together.

## Install the client

1. Install Minecraft 1.21.1 and NeoForge 21.1.250.
2. Open the downloaded `AnotherScape-Beta.zip`.
3. If upgrading, close Minecraft and remove the older `anotherscape-*.jar`,
   `anotherscape-models-*.jar`, and `anotherscape-audio-*.jar` files from your
   `mods` folder. Copy the ZIP's `config`, `mods`, and `resourcepacks` folders
   into your Minecraft game folder.
4. In Minecraft Launcher, open **Installations -> your NeoForge profile ->
   Edit -> More Options** and set the memory argument to `-Xmx8G` (8 GB).
   Replace the existing `-Xmx` argument, then start the NeoForge 1.21.1 profile.
5. In **Options -> Resource Packs**, enable `Faithful 32x - 1.21.1`.
6. Enable `AnotherScape HD Water` and place it above Faithful 32x. It replaces
   only the still/flowing water animation and does not require shaders.

## Start a local server

1. Extract `AnotherScape-Modpack-1.0.103-Server.zip` into an empty folder.
2. Leave the five client-only mods in `client-mods/`. The 21 active server mods are in `mods/`.
3. Follow the included `README.txt`. Start `SERVER START.bat` on Windows or run `chmod +x start-server.sh` followed by `./start-server.sh` on Linux.

The first launch downloads and installs NeoForge. The server pack excludes worlds, player records and private server settings.

## Community

Join the AnotherScape Discord: https://sandy64209.github.io/anotherscape-beta/discord/

To change the Discord invite later, update site/discord/invite.json and commit the change. GitHub Pages automatically redeploys the redirect; the mod and pack links stay the same.
