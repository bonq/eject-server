# Eject server

Eject plays video from the Files app, network shares, DLNA servers and links
without any server. Run the Eject server too if you use Radarr or Sonarr: Eject
then shows your library with artwork, Up Next, and your place in every episode,
on every device.

The server never transcodes. It hands the original files to the app.

## Install

On a NAS, follow its own guide: [Unraid](nas/unraid.md),
[Synology](nas/synology.md) or [TrueNAS](nas/truenas.md).

Anywhere else you need Docker on a machine that can read your media, such as a
Raspberry Pi or any Linux computer.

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
3. Open `http://<that machine>:8484` in a browser at home, and paste the API
   keys of Radarr and Sonarr. They're in each app under Settings, General.
4. Open Eject on an iPhone, iPad or Apple TV on the same network. It finds the
   server by itself, with no account and no code.

It doesn't matter that Radarr and Sonarr see your files under other paths:
the server finds each file in `/media` by its folder and name. If some aren't
found, the setup page says which.

## Away from home

Devices on your home network connect by themselves. Anywhere else, enter the
code from the setup page in Eject. Each code works once. To reach the server
from outside, use a VPN such as Tailscale; don't open port 8484 to the internet.

## Settings

Everything is set on the setup page. These variables are for people who
prefer to keep it in the compose file:

| Variable | Default | |
| --- | --- | --- |
| `RADARR_URL`, `SONARR_URL` | `http://localhost:7878`, `http://localhost:8989` | Where Radarr and Sonarr are |
| `RADARR_API_KEY`, `SONARR_API_KEY` | | Their API keys |
| `MEDIA_ROOTS` | `/media:/movies:/tv` | Folders the server may stream from, separated by `:` |
| `HOME_NETWORK` | the network the server is on | Devices here connect without a code, such as `192.168.1.0/24`; `off` asks every device for a code |
| `ADVERTISE` | on with the host's network | `off` stops Bonjour, which lets the apps find the server |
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

## License

The guides, template and icon in this repository are under the
[MIT license](LICENSE). The server image and the Eject app are not part of it.
