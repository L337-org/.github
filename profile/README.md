<img src="https://avatars.githubusercontent.com/u/295170607?s=96" align="left" width="72" height="72" alt="L337.org crest">

# L337.org

**Smart open-source tools built in the UK.**

<br clear="left">

## Projects

| Project | What it is | Status |
|---|---|---|
| [docker-mcp](https://github.com/L337-org/docker-mcp) | Docker-MCP-Server - An MCP server covering the full management surface of Docker. Manage, maintain and audit multiple docker environments with ease. With unique features such as per-docker-instance permission control and credential redaction.  Available from [PyPI](https://pypi.org/project/docker-mcp-server/), [GHCR](https://github.com/L337-org/docker-mcp/pkgs/container/docker-mcp-server), [Docker Hub](https://hub.docker.com/r/gavinlucas/docker-mcp-server), the [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.L337-org%2Fdocker-mcp-server/versions), and others.| [![CI](https://github.com/L337-org/docker-mcp/actions/workflows/premerge.yaml/badge.svg)](https://github.com/L337-org/docker-mcp/actions/workflows/premerge.yaml) [![PyPI](https://img.shields.io/pypi/v/docker-mcp-server)](https://pypi.org/project/docker-mcp-server/) [![docker-mcp MCP server](https://glama.ai/mcp/servers/L337-org/docker-mcp/badges/score.svg)](https://glama.ai/mcp/servers/L337-org/docker-mcp)|
| [johomu](https://github.com/L337-org/johomu) | Jōhōmu - A data driven smart-home server to help visualise data in Grafana, control your devices using PID and MPC, and perform deep analysis and management via the built-in MCP server. | [![CI](https://github.com/L337-org/johomu/actions/workflows/premerge.yaml/badge.svg)](https://github.com/L337-org/johomu/actions/workflows/premerge.yaml) |
| [quaffed](https://github.com/L337-org/quaffed) | Quaffed - QUAntiFied File EDitor - An editing language to make editing code quick, accurate and reliable.  N.B. This is in active early development and pre-alpha so please don't try using it yet.| [![CI](https://github.com/L337-org/quaffed/actions/workflows/premerge.yaml/badge.svg)](https://github.com/L337-org/quaffed/actions/workflows/premerge.yaml) |

## Distribution Channels

| Channel| What it is | Status |
|---|---|---|
| [apt](https://github.com/L337-org/apt) | APT repository for publishing `.deb` packages from org repos, served at [apt.l337.org](https://apt.l337.org). | [![Channel install check](https://github.com/L337-org/apt/actions/workflows/channel-install.yaml/badge.svg)](https://github.com/L337-org/apt/actions/workflows/channel-install.yaml) |
| [dnf](https://github.com/L337-org/dnf) | DNF repository for publishing `.rpm` packages from org repos, served at [dnf.l337.org](https://dnf.l337.org). | [![Channel install check](https://github.com/L337-org/dnf/actions/workflows/channel-install.yaml/badge.svg)](https://github.com/L337-org/dnf/actions/workflows/channel-install.yaml) |
| [homebrew](https://github.com/L337-org/homebrew-tap) | Homebrew tap for publishing Mac packages.| [![Channel install check](https://github.com/L337-org/homebrew-tap/actions/workflows/channel-install.yaml/badge.svg)](https://github.com/L337-org/homebrew-tap/actions/workflows/channel-install.yaml) |

## Installing from the APT repo

One sources entry covers every L337-org package:

    curl -fsSL https://apt.l337.org/l337-apt.gpg | sudo tee /usr/share/keyrings/l337-apt.gpg >/dev/null
    echo "deb [signed-by=/usr/share/keyrings/l337-apt.gpg] https://apt.l337.org/ ./" | sudo tee /etc/apt/sources.list.d/l337-apt.list
    sudo apt update

## Trusting our RPM packages

One key signs every L337-org RPM package:

    sudo rpm --import https://dnf.l337.org/l337-rpm.asc

Its fingerprint is `EF5168F5D9AB5735E38F9B6F4CE42875C620DEEF`.  How to check it, and what to do if
it is ever replaced, is in the [dnf repository](https://github.com/L337-org/dnf#readme).

## Adding the Homebrew tap

One tap covers every L337-org package:

    brew tap L337-org/homebrew-tap

---

Maintained by [@GavinLucas](https://github.com/GavinLucas) · [L337.org](https://L337.org)
