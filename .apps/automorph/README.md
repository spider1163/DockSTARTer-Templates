# AutoMorph

[![Compose Templates](https://img.shields.io/static/v1?style=flat-square&color=607D8B&label=compose&message=templates)](https://github.com/GhostWriters/DockSTARTer-Templates/tree/main/.apps/automorph)

| **official** | [![GitHub Container Registry](https://img.shields.io/badge/ghcr.io-holjab%2Fautomorph-607D8B?style=flat-square&logo=github)](https://github.com/holjab/AutoMorph/pkgs/container/automorph) [![GitHub Stars](https://img.shields.io/github/stars/holjab/AutoMorph?style=flat-square&color=607D8B&label=github%20stars&logo=github)](https://github.com/holjab/AutoMorph) |
| ---: | --- |

## Description

[AutoMorph](https://github.com/holjab/AutoMorph) downloads Android apps, patches
them with Morphe Desktop and offers the results in a web portal. It builds them
again when the patches or the apps are updated, and can share them with
Obtainium and F-Droid clients.

## Install/Setup

Open `http://<host-ip>:8080`, with the port that you set in
`AUTOMORPH__PORT_8080`, and add your first app with **Add Package**. The
[user guide](https://github.com/holjab/AutoMorph/blob/main/docs/user-guide.md)
describes the rest.

AutoMorph has no login: anyone who can open the portal can change its settings
and start builds. Keep it on a trusted network, or put a login in front of it.

Set your timezone in AutoMorph's settings. Its own setting starts as `Etc/UTC`
and replaces the one from DockSTARTer, so the daily build runs at 03:00 UTC until
you change it.

### Folders

These are in `~/.config/appdata/automorph`:

| Folder | Contents |
| --- | --- |
| `apps` | The original and patched apps, which can take a lot of space |
| `automorph-data` | Settings, patch options, logs and reports |
| `morphe-data` | Downloaded patches and the signing key |
| `tmp` | Temporary files of a build |

Back up `morphe-data/morphe.keystore`. Android only updates a patched app if the
new one is signed with the same key. To use the key of your Morphe app instead,
export it there and save it under this name before your first build.

### Access from outside your network

The tunnels in AutoMorph's own compose file aren't part of this template. For a
Cloudflare Tunnel, enable [Cloudflared](../cloudflared/README.md), let it forward
to `http://automorph:8080` and set `CLOUDFLARE_TUNNEL_URL` in
`.env.app.automorph`. For Pangolin or Tailscale Funnel, set up the tunnel
yourself and set `PANGOLIN_URL` or `TAILSCALE_FUNNEL_URL`. Without a tunnel, set
`BASE_URL` to the address that your devices use, such as
`http://192.168.1.100:8080`.

Protect the portal with the tunnel's login. Obtainium and F-Droid clients can't
log in, so leave out only `/repo/*`.

### Updating Morphe Desktop

The container runs as your own user, so it can't replace the Morphe Desktop that
is part of the image, and the update button in the portal doesn't work. Update
the image instead.
