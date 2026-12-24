# Eject server on Unraid

You need Unraid's Docker service turned on.

1. Open the terminal in Unraid's web page and paste this, which adds the Eject
   template:

   ```sh
   wget -O /boot/config/plugins/dockerMan/templates-user/my-eject-server.xml \
     https://raw.githubusercontent.com/bonq/eject-server/main/nas/eject-server.xml
   ```

2. Go to **Docker**, click **Add Container**, and choose **eject-server** under
   **Template**.
3. Set **Media** to the folder that holds both your movies and TV shows, such as
   `/mnt/user/data/media`. If they are in separate shares, choose the movies
   here, then use **Add another Path, Port, Variable, Label or Device** to add a
   path with the container path `/tv` and access mode Read Only.
4. Click **Apply**.
5. Click the Eject icon on the Docker page, choose **WebUI**, and add your
   movie and TV folders ([how to name the files](../README.md#folders)). Or paste
   the API keys of Radarr and Sonarr, which are in each app under Settings,
   General.
6. Open Eject on an iPhone, iPad or Apple TV on the same network. It finds the
   server by itself.

## If something doesn't work

- **Radarr or Sonarr doesn't answer.** The setup page first tries
  `http://localhost:7878` and `http://localhost:8989`. Change the address if you
  gave them other ports. If they have an IP address of their own (network
  `br0`), enter that address, and turn on **Host access to custom networks**
  under Settings, Docker.
- **The log says the data folder must be writable.** The server runs as
  Unraid's usual user, `nobody` (99:100). Fix the folder with
  `chown -R 99:100 /mnt/user/appdata/eject-server`.
- **Some files aren't found.** The user `nobody` must be able to read them, and
  they must be inside the Media folder. The setup page shows an example.

## Updating

On the Docker page, click **Check for Updates**, then **apply update**. Settings
and watch history stay in `/mnt/user/appdata/eject-server`.
