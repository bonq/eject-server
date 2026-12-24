# Eject server on TrueNAS

You need TrueNAS 24.10 or later with a pool chosen for Apps. The names below are from TrueNAS 25.10.

1. In **Datasets**, select the dataset where you keep app data and click **Add
   Dataset**. Name it `eject-server`, choose the **Apps** preset, and save.
2. In **Apps**, click **Discover Apps**, open the ⋮ menu next to **Custom
   App**, and choose **Install via YAML**.
3. Name it `eject-server` and paste this. Change `/mnt/tank/apps/eject-server`
   to the dataset from step 1, and `/mnt/tank/media` to the folder that holds
   your movies and TV shows:

   ```yaml
   services:
     eject:
       image: ghcr.io/bonq/eject-server:latest
       restart: unless-stopped
       network_mode: host
       user: "568:568"
       volumes:
         - /mnt/tank/apps/eject-server:/data
         - /mnt/tank/media:/media:ro
   ```

   If they are in two datasets, or your movies and TV shows are datasets inside
   the media one, give each a line of its own, with `/movies` and `/tv`:

   ```yaml
         - /mnt/tank/movies:/movies:ro
         - /mnt/tank/tv:/tv:ro
   ```

4. Click **Save** and wait until the app is running.
5. Open `http://<your NAS>:8484` in a browser at home, using the NAS's IP
   address. Add your movie and TV folders there
   ([how to name the files](../README.md#folders)), or enter the addresses and
   API keys of Radarr and Sonarr. The keys are in each app under Settings, General. If you installed them from the TrueNAS
   catalog and kept its ports, the addresses are `http://localhost:30025` for
   Radarr and `http://localhost:30113` for Sonarr.
6. Open Eject on an iPhone, iPad or Apple TV on the same network. It finds the
   server by itself.

## If something doesn't work

- **The log says the data folder must be writable, or some files aren't
  found.** The server runs as TrueNAS's user for apps, `apps` (568). In
  **Datasets**, select the dataset, edit its permissions, and give the group
  `apps` Modify on the app data and Read on the media.
- **Radarr or Sonarr doesn't answer.** Check the port in the app's **Web UI**
  link on the Apps page, and use it with `http://localhost:`.

Keep `/data` on a dataset, as above. TrueNAS deletes an app's own volumes when
you delete the app, and your watch history would go with them.

## Updating

When a new version is out, TrueNAS shows an update for the app. On the **Apps**
page, select it and click **Update**. Settings and watch history stay in the
dataset.
