# Eject server on Synology

You need DSM 7.2 or later, and **Container Manager** from Package Center. Models that can't install Container Manager can't run the server.

1. Find your user's number. In **Control Panel**, **Task Scheduler**, create a
   **Scheduled Task**, **User-defined script**, that runs as your own user, with
   the script `id`. Untick **Enabled** so that it never runs by itself. Select
   it, click **Run**, then look under **Action**, **View Result**. If you
   use SSH, `id` there gives the same answer. You need the numbers after `uid=`
   and `gid=`, often `1026` and `100`.
2. In **File Station**, make a folder `eject-server` in the shared folder
   `docker`.
3. In **Container Manager**, open **Project** and click **Create**. Name it
   `eject-server`, choose the folder from step 2 as the path, and choose
   **Create docker-compose.yml** as the source.
4. Paste this. Change `1026:100` to your numbers, and `/volume1/media` to the
   folder that holds your movies and TV shows:

   ```yaml
   services:
     eject:
       image: ghcr.io/bonq/eject-server:latest
       container_name: eject-server
       restart: unless-stopped
       network_mode: host
       user: "1026:100"
       volumes:
         - eject-data:/data
         - /volume1/media:/media:ro

   volumes:
     eject-data:
   ```

   If they are in two shared folders, use two lines instead of the last one
   under the first `volumes`:

   ```yaml
         - /volume1/movies:/movies:ro
         - /volume1/tv:/tv:ro
   ```

5. Click **Next**. Leave the web portal off, click **Next**, then **Done**.
6. Open `http://<your NAS>:8484` in a browser at home, using the NAS's IP
   address. Add your movie and TV folders there
   ([how to name the files](../README.md#folders)), or paste the API keys of
   Radarr and Sonarr, which are in each app under Settings, General.
7. Open Eject on an iPhone, iPad or Apple TV on the same network. It finds the
   server by itself.

## If something doesn't work

- **The page doesn't open, or Eject doesn't find the server.** If the firewall
  is on in Control Panel, Security, allow TCP port 8484 and UDP port 5353 from
  your home network.
- **Radarr or Sonarr doesn't answer.** Change the address on the setup page if
  you gave them other ports than 7878 and 8989.
- **"Bind mount failed".** A folder in the file doesn't exist. Find the exact
  path in File Station: right-click the folder, **Properties**, **Location**.
- **Some files aren't found.** The user from step 1 must be able to read them,
  and they must be inside the folders you gave. The setup page shows an example.

## Updating

In **Container Manager**, open **Image** and click **Update available** next to
the Eject image, then **Update**. Settings and watch history are kept.
