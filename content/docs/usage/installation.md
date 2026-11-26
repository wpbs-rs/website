+++
title = "Installation"
description = "Install wpbs with its install script or run it with Docker."
weight = 2
+++

wpbs has two parts: `wpbsd`, the daemon that runs your projects, and `wpbs`, the
CLI that manages them.

{% <collapsible title="Install Script"> %}
The install script installs the latest release, sets up the daemon as a system
service under its own `wpbs` user, starts it, and adds your account to the
`wpbs` group:

{% <tabs> %}
{% <tab title="Linux/FreeBSD/macOS"> %}
```sh
curl -fsSL https://raw.githubusercontent.com/wpbs-rs/wpbs/main/install.sh | sh
```
{% </tab> %}
{% <tab title="Windows"> %}
```powershell
irm 'https://raw.githubusercontent.com/wpbs-rs/wpbs/main/install.ps1' | iex
```
{% </tab> %}
{% </tabs> %}

Log out and in again for the group to apply; its members have full control over
the daemon. Then check that the CLI reaches it:

```sh
wpbs version
```

The [releases page](https://github.com/wpbs-rs/wpbs/releases) also has archives
for installing by hand.
{% </collapsible> %}

{% <collapsible title="Docker"> %}
The `wpbsd` image runs the daemon in a container. Add a `compose.yaml`, and
start it with `docker compose up -d`:

```yaml,name=compose.yaml
services:
  wpbsd:
    image: ghcr.io/wpbs-rs/wpbsd:0.1.0
    volumes:
      - ./config:/etc/wpbs
      - ./data:/var/lib/wpbs
      - ./run:/run/wpbs
    restart: unless-stopped
```

Install the CLI from a release archive, and point it at the socket in `run`:

```sh
export WPBS_HOST=$PWD/run/wpbs.sock
wpbs version
```

The socket belongs to the image's `wpbs` group, which has a fixed id; a group on
the host with the same id can use it. The container's time zone is UTC unless
`TZ` is set under `environment`.
{% </collapsible> %}

