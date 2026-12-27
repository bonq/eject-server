# Eject server

Eject plays video from the Files app, network shares, DLNA servers and links
without any server. Run the Eject server too to see your movies and TV shows as
a library with artwork, Up Next, and your place in every episode, on every
device. It reads plain folders, Radarr and Sonarr, or both.

The server never transcodes. It hands the original files to the app.

## Install

On a NAS, follow its own guide: [Unraid](nas/unraid.md),
[Synology](nas/synology.md) or [TrueNAS](nas/truenas.md).

On a PC or a Mac there are apps [for Windows](#install-on-windows) and
[for Mac](#install-on-a-mac).

On Raspberry Pi OS, Debian or Ubuntu, you can also
[install it without Docker](#install-without-docker).

Anywhere else you need Docker on a machine that can read your media.

1. Save this as `compose.yml`, and change `/path/to/media` to the folder that
   holds your movies and TV shows:

   ```yaml
   services:
     eject:
       image: ghcr.io/bonq/eject-server:latest
       container_name: eject-server
       restart: unless-stopped
       network_mode: host
       user: "1000:1000"   # a user that may read your media; find yours with `id`
       volumes:
         - eject-data:/data
         - /path/to/media:/media:ro

   volumes:
     eject-data:
   ```

2. Start it: `docker compose up -d`
3. Open `http://<that machine>:8484` in a browser at home. Add your movie and
   TV folders there, or paste the API keys of Radarr and Sonarr, which are in
   each app under Settings, General.
4. Open Eject on an iPhone, iPad or Apple TV on the same network. It finds the
   server by itself, with no account and no code.

It doesn't matter that Radarr and Sonarr see your files under other paths:
the server finds each file in `/media` by its folder and name. If some aren't
found, the setup page says which.

## Install without Docker

On Raspberry Pi OS, Debian or Ubuntu, run:

```sh
curl -fsSL https://github.com/bonq/eject-server/releases/latest/download/install.sh | sudo sh
```

It installs a package that starts with the machine, and prints the address of
the setup page. If you'd rather install the package yourself, get the `.deb`
from [the latest release](https://github.com/bonq/eject-server/releases/latest):
`arm64` for a Pi with a 64-bit system, `armhf` for one with a 32-bit system,
and `amd64` for a PC.

On the setup page you can pick folders in `/media`, `/mnt` and `/srv` from any
device at home. If your media is somewhere else, set `MEDIA_ROOTS` in
`/etc/default/eject-server`, such as `MEDIA_ROOTS=/media:/mnt:/srv:/data`, and
run `sudo systemctl restart eject-server`.

It runs as its own user, `eject-server`, which must be able to read your media.
If it can't, run it as a user who can, such as yourself:

```sh
curl -fsSL https://github.com/bonq/eject-server/releases/latest/download/install.sh | sudo sh -s -- --user "$USER"
```

`sudo apt remove eject-server` removes the server and keeps your watch history.
`sudo apt purge eject-server` deletes that too.

## Install on Windows

You need Windows 10 or 11 on a PC that can read your media.

1. Download [EjectServerSetup.exe](https://github.com/bonq/eject-server/releases/latest/download/EjectServerSetup.exe)
   and run it. The installer isn't signed yet, so Windows may say that it
   protected your PC. Choose **More info**, then **Run anyway**.
2. If the installer asks whether you're on your home network, choose **Yes**.
   Otherwise Windows keeps your devices from reaching the server.
3. The setup page opens. If Radarr and Sonarr run on the same PC, their API keys
   are found by themselves. Otherwise paste them there, or choose the folders
   that hold your movies and TV shows.

Eject Server then sits by the clock, perhaps behind the **^** arrow, and starts
when you sign in. Its menu opens the setup page, shows the log and quits the
server.

The server only runs while you're signed in. It keeps the PC awake while someone
is watching, but it can't wake a sleeping PC, so set sleep to **Never** if you
want it always on.

If your devices can't find the server, look in the menu for a line about a
public network, and set the network to **Private** in Windows.

To update, run the new installer. Uninstalling keeps your watch history, in
`%LOCALAPPDATA%\Eject Server`; delete that folder to remove it too.

## Install on a Mac

You need macOS 13 or later on a Mac that can read your media.

1. Download [Eject-Server-Mac.dmg](https://github.com/bonq/eject-server/releases/latest/download/Eject-Server-Mac.dmg),
   open it, and drag Eject Server to Applications. Then open it from there.
2. Allow it to find devices on your local network when macOS asks. Otherwise your
   devices can't find the server.
3. The setup page opens. If Radarr and Sonarr run on the same Mac, their API keys
   are found by themselves. Otherwise paste them there, or choose the folders
   that hold your movies and TV shows. macOS asks before the server may read
   some places, such as Downloads or an external drive.

Eject Server then sits in the menu bar. Its menu opens the setup page, shows the
log and quits the server. Choose **Open at Login** there to have it start by
itself.

The server only runs while you're logged in. It keeps the Mac awake while
someone is watching, but it can't wake a sleeping Mac.

If you said no when macOS asked, change it in System Settings under Privacy &
Security: Local Network, or Files & Folders.

To update, quit Eject Server and replace the app with the new one. Your watch
history stays, in `~/Library/Application Support/Eject Server`.

## Folders

Without Radarr and Sonarr, the server recognizes files by their names:

```
Movies/Heat (1995)/Heat (1995).mkv
Movies/The.Matrix.1999.1080p.BluRay.mkv
TV/Severance/Season 1/Severance - S01E02.mkv
```

- If a title gets the wrong match or none, add its TMDB number to the folder's
  name: `Heat (1995) {tmdb-949}`. The setup page lists what wasn't matched.
- Your own `poster.jpg`, `fanart.jpg` or `clearlogo.png` next to a movie or in a
  show's folder is used instead of a downloaded one.
- New files show up within 15 minutes, or at once with Scan Now.
- With Radarr or Sonarr connected too, folders only add what those don't manage.
- Folders outside `MEDIA_ROOTS` can only be added in a browser on the server
  itself, at `http://localhost:8484`.

Posters and descriptions come by themselves. No account or key is needed. To
find them, the server sends the titles from your file names:

- Movies: to `eject.video`, which asks [TheTVDB](https://thetvdb.com) and
  remembers the answer. It doesn't log what is looked up, and TheTVDB doesn't
  see your address then. The pictures come straight from TheTVDB.
- TV shows: to [TVmaze](https://www.tvmaze.com).
- With a [TMDB](https://www.themoviedb.org) key of your own on the setup page,
  TMDB is asked first for both.

Metadata provided by [TheTVDB](https://thetvdb.com). Please consider adding
missing information or subscribing. TV data also comes from TVmaze, under
[CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/). This product uses
the TMDB API but is not endorsed or certified by TMDB.

## Away from home

Devices on your home network connect by themselves. Anywhere else, enter the
code from the setup page in Eject. Each code works once. To reach the server
from outside, use a VPN such as Tailscale; don't open port 8484 to the internet.

## Settings

Everything is set on the setup page. These variables are for people who
prefer to keep it in the compose file, or in `/etc/default/eject-server` without
Docker:

| Variable | Default | |
| --- | --- | --- |
| `RADARR_URL`, `SONARR_URL` | `http://localhost:7878`, `http://localhost:8989` | Where Radarr and Sonarr are |
| `RADARR_API_KEY`, `SONARR_API_KEY` | | Their API keys |
| `TMDB_KEY` | | Your own TMDB key, instead of one on the setup page |
| `MEDIA_ROOTS` | `/media:/movies:/tv` | Folders the server may stream from, separated by `:`, or by `;` on Windows |
| `HOME_NETWORK` | the network the server is on | Devices here connect without a code, such as `192.168.1.0/24`; `off` asks every device for a code |
| `ADVERTISE` | on with the host's network | `off` stops Bonjour, which lets the apps find the server |
| `SERVER_NAME` | `Eject Server on` and the machine's name | The name the apps find the server by. Set it if two machines in one home have the same name |
| `LISTEN` | `:8484` | Address and port |

### Without the host's network

`network_mode: host` is what lets devices find the server and connect without a
code. On Docker's own network instead, publish port 8484, set `HOME_NETWORK`,
and add a second container on the host's network that only announces the
server:

```yaml
  eject-advertise:
    image: ghcr.io/bonq/eject-server:latest
    command: advertise
    network_mode: host
    restart: unless-stopped
```

## Updating

`docker compose pull && docker compose up -d`. Watch history and devices are
kept in the `eject-data` volume.

Without Docker, run the install line again. Everything is kept.

## License

The guides, template and icon in this repository are under the
[MIT license](LICENSE). The server image and the Eject app are not part of it.
