# Software registry by purpose

Browse all 112 records by what the software does. The [master registry](master-registry.md) remains unchanged; IDs and row data below are copied from it.

## AI agents, models & MCP (14)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| R007 | Claude Code | upstream | GitHub | https://github.com/anthropics/claude-code | verified-github-api | no | not reported by API |  |
| R001 | Hermes Agent | upstream | GitHub | https://github.com/NousResearch/hermes-agent | verified-github-api | no | MIT |  |
| R008 | Hermes Paperclip adapter | upstream | GitHub | https://github.com/NousResearch/hermes-paperclip-adapter | verified-github-api | no | MIT | Last push 2026-04-04 |
| A001 | Honcho | upstream | GitHub | https://github.com/plastic-labs/honcho | verified-github-api | no | AGPL-3.0 | Addition: discussed in earlier conversation; usage not established |
| R011 | LiteLLM | upstream | GitHub | https://github.com/BerriAI/litellm | verified-github-api | no | NOASSERTION |  |
| A010 | llama.cpp | upstream | GitHub | https://github.com/ggml-org/llama.cpp | verified-github-api | no | not checked | Addition: local LLM inference; usage not established |
| A007 | MCP Python SDK | upstream | GitHub | https://github.com/modelcontextprotocol/python-sdk | verified-github-api | no | not checked | Addition: official SDK; related to MCP servers entry R009 |
| R009 | MCP reference servers | upstream | GitHub | https://github.com/modelcontextprotocol/servers | verified-github-api | no | NOASSERTION | Collection of servers; each may have its own package/licence |
| A008 | MCP TypeScript SDK | upstream | GitHub | https://github.com/modelcontextprotocol/typescript-sdk | verified-github-api | no | not checked | Addition: official SDK; related to MCP servers entry R009 |
| R005 | n8n nod | upstream | GitHub | https://github.com/n8n-io/nod | verified-github-api | no | Apache-2.0 | Created 2026-09-25; usage not established |
| A009 | Ollama | upstream | GitHub | https://github.com/ollama/ollama | verified-github-api | no | not checked | Addition: local model inference; usage not established |
| R006 | OpenAI Codex CLI | upstream | GitHub | https://github.com/openai/codex | verified-github-api | no | Apache-2.0 |  |
| R002 | OpenClaw | upstream | GitHub | https://github.com/openclaw/openclaw | verified-github-api | no | MIT | Very large repository (see preservation plan) |
| R003 | Paperclip AI | upstream | GitHub | https://github.com/paperclipai/paperclip | verified-github-api | no | MIT |  |

## Automation & workflows (3)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| R004 | n8n | upstream | GitHub | https://github.com/n8n-io/n8n | verified-github-api | no | NOASSERTION | Repo description calls it fair-code; verify license terms before redistribution |
| A005 | n8n documentation | documentation-repo | GitHub | https://github.com/n8n-io/n8n-docs | verified-github-api | no | not checked | Addition (documentation repo). Discussed project: n8n |
| A006 | n8n self-hosted AI starter kit | upstream | GitHub | https://github.com/n8n-io/self-hosted-ai-starter-kit | verified-github-api | no | not checked | Addition: template repo curated by n8n; usage not established |

## Databases & data apps (7)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| R066 | MySQL Server | upstream | GitHub | https://github.com/mysql/mysql-server | verified-github-api | no | NOASSERTION |  |
| R064 | pgAdmin 4 | upstream | GitHub | https://github.com/pgadmin-org/pgadmin4 | verified-github-api | no | NOASSERTION |  |
| R063 | pgvector | upstream | GitHub | https://github.com/pgvector/pgvector | verified-github-api | no | NOASSERTION |  |
| A011 | Postgres Docker image | upstream | GitHub | https://github.com/docker-library/postgres | verified-github-api | no | not checked | Addition: Docker Official Image packaging for Postgres; whether it is used is unknown |
| R010 | Postgres MCP Pro | upstream | GitHub | https://github.com/crystaldba/postgres-mcp | verified-github-api | no | MIT | Secondary category: AI Agents & Skills. Last push 2026-08-17 |
| R062 | PostgreSQL | official-mirror | GitHub (mirror) | https://git.postgresql.org/git/postgresql.git | verified-github-api | no | NOASSERTION | GitHub repo is labelled a mirror of the official PostgreSQL git repository; canonical git.postgresql.org URL is from my own knowledge, not verified this session. Starring left to your decision. |
| R065 | Redis | upstream | GitHub | https://github.com/redis/redis | verified-github-api | no | NOASSERTION | Licence terms changed over time; verify the current licence in the repo before relying on it |

## Containers, cloud & backups (10)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| R046 | containerd | upstream | GitHub | https://github.com/containerd/containerd | verified-github-api | no | Apache-2.0 |  |
| R043 | Docker CLI | upstream | GitHub | https://github.com/docker/cli | verified-github-api | no | Apache-2.0 | Component of Docker Engine, separate repository |
| R045 | Docker Compose | upstream | GitHub | https://github.com/docker/compose | verified-github-api | no | Apache-2.0 |  |
| R058 | gVisor | upstream | GitHub | https://github.com/google/gvisor | verified-github-api | no | Apache-2.0 |  |
| R044 | Moby | upstream | GitHub | https://github.com/moby/moby | verified-github-api | no | Apache-2.0 |  |
| R059 | Podman | moved | GitHub | https://github.com/podman-container-tools/podman | verified-github-api | no | Apache-2.0 | Previously containers/podman (alias). Current repo confirmed; this session did not independently observe the redirect. |
| R052 | Portainer | upstream | GitHub | https://github.com/portainer/portainer | verified-github-api | no | Zlib | Default branch is a release branch |
| R060 | restic | upstream | GitHub | https://github.com/restic/restic | verified-github-api | no | BSD-2-Clause | Backup tool; secondary: Cloud & Infrastructure |
| R047 | runc | upstream | GitHub | https://github.com/opencontainers/runc | verified-github-api | no | Apache-2.0 |  |
| R057 | Terraform | upstream | GitHub | https://github.com/hashicorp/terraform | verified-github-api | no | NOASSERTION | Repo description calls it source-available; not necessarily OSI open source |

## Monitoring & observability (5)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| R053 | cAdvisor | upstream | GitHub | https://github.com/google/cadvisor | verified-github-api | no | NOASSERTION | Last push 2026-10-12 |
| R054 | Grafana | upstream | GitHub | https://github.com/grafana/grafana | verified-github-api | no | AGPL-3.0 |  |
| R061 | Healthchecks | upstream | GitHub | https://github.com/healthchecks/healthchecks | verified-github-api | no | BSD-3-Clause |  |
| R055 | Prometheus | upstream | GitHub | https://github.com/prometheus/prometheus | verified-github-api | no | Apache-2.0 |  |
| R056 | Prometheus Node Exporter | upstream | GitHub | https://github.com/prometheus/node_exporter | verified-github-api | no | Apache-2.0 |  |

## Networking, privacy & security (11)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| R089 | Bitwarden clients | upstream | GitHub | https://github.com/bitwarden/clients | verified-github-api | no | NOASSERTION | Secondary: Networking & Security |
| A004 | Brave Browser | upstream | GitHub | https://github.com/brave/brave-browser | verified-github-api | no | MPL-2.0 | Addition: discussed in earlier conversation; usage not established |
| R048 | Caddy | upstream | GitHub | https://github.com/caddyserver/caddy | verified-github-api | no | Apache-2.0 | Secondary: Cloud & Infrastructure |
| R051 | Headscale | upstream | GitHub | https://github.com/juanfont/headscale | verified-github-api | no | BSD-3-Clause | Community self-hosted control server for Tailscale clients (not made by Tailscale) |
| R087 | iptables | upstream | netfilter.org git | https://git.netfilter.org/iptables/ | corrected-via-web | unknown | unknown | Original lead iptables/iptables returns 404 (verified via GitHub API). netfilter.org project page lists git.netfilter.org/iptables as the development tree. |
| R094 | KeePassXC | upstream | GitHub | https://github.com/keepassxreboot/keepassxc | verified-github-api | no | NOASSERTION |  |
| R078 | NetworkManager | official-mirror | GitHub (mirror) | https://gitlab.freedesktop.org/NetworkManager/NetworkManager | verified-github-api | no | GPL-2.0 | GitHub repo is a read-only mirror of freedesktop.org GitLab. Secondary: Linux & Operating Systems. Starring left to your decision. |
| R086 | OpenSSH Portable | official-mirror | GitHub | https://github.com/openssh/openssh-portable | verified-github-api | no | NOASSERTION | Relationship to primary OpenSSH hosting not verified this session; treat as likely official GitHub presence |
| R084 | rtl8812au (aircrack-ng) | community-fork | GitHub | https://github.com/aircrack-ng/rtl8812au | verified-github-api | no | not reported by API | GitHub fork (fork flag true; parent not checked). Many competing forks of this Realtek driver exist, so no single authoritative upstream. Hidden from default GitHub repo search because it is a fork. Starring left to your decision. |
| R049 | Tailscale | upstream | GitHub | https://github.com/tailscale/tailscale | verified-github-api | no | BSD-3-Clause |  |
| R050 | WireGuard tools | official-mirror | GitHub (mirror) | https://git.zx2c4.com/wireguard-tools | verified-github-api | no | GPL-2.0 | GitHub repo describes itself as 'Mirror only'; official repo at git.zx2c4.com. Starring left to your decision. |

## Linux, desktop & devices (40)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| R016 | APT | upstream | Debian Salsa (GitLab) | https://salsa.debian.org/apt-team/apt | corrected-via-web | unknown | unknown | Original lead apt/apt returns 404 (verified via GitHub API). Upstream per APT README: salsa.debian.org/apt-team/apt. A GitHub mirror (Debian/apt) is reported archived and is NOT used. |
| R037 | awesome WM | upstream | GitHub | https://github.com/awesomeWM/awesome | verified-github-api | no | GPL-2.0 |  |
| A012 | Blur my Shell | upstream | GitHub | https://github.com/aunetx/blur-my-shell | verified-github-api | no | not checked | Addition: GNOME Shell extension; discussed in earlier conversation; installation not verified |
| R038 | bspwm | upstream | GitHub | https://github.com/baskerville/bspwm | verified-github-api | no | BSD-2-Clause | Last push 2026-06-19 |
| R012 | Debian Salsa | platform | Debian Salsa (GitLab) | https://salsa.debian.org | not-applicable | unknown | n/a | Hosting platform, not a repository. Counted as a source platform only. |
| R017 | dpkg | lead | unknown (git.dpkg.org lead) | https://git.dpkg.org | unverified | unknown | unknown | Not checked this session. Needs verification of the canonical repository location. |
| R018 | Flatpak | upstream | GitHub | https://github.com/flatpak/flatpak | verified-github-api | no | LGPL-2.1 |  |
| R022 | GDM | upstream | GNOME GitLab | https://gitlab.gnome.org/GNOME/gdm | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; GitLab not checkable with tools available this session. |
| R024 | GNOME Control Center | upstream | GNOME GitLab | https://gitlab.gnome.org/GNOME/gnome-control-center | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; GitLab not checkable with tools available this session. |
| R027 | GNOME Keyring | upstream | GNOME GitLab | https://gitlab.gnome.org/GNOME/gnome-keyring | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; GitLab not checkable with tools available this session. |
| R023 | GNOME Session | upstream | GNOME GitLab | https://gitlab.gnome.org/GNOME/gnome-session | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; GitLab not checkable with tools available this session. |
| R020 | GNOME Shell | upstream | GNOME GitLab | https://gitlab.gnome.org/GNOME/gnome-shell | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; GitLab not checkable with tools available this session. |
| R026 | GNOME Software | upstream | GNOME GitLab | https://gitlab.gnome.org/GNOME/gnome-software | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; GitLab not checkable with tools available this session. |
| R028 | GNOME Themes Extra | upstream | GNOME GitLab | https://gitlab.gnome.org/GNOME/gnome-themes-extra | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; GitLab not checkable with tools available this session. |
| R042 | j4-dmenu-desktop | upstream | GitHub | https://github.com/enkore/j4-dmenu-desktop | verified-github-api | no | GPL-3.0 |  |
| R085 | Linux ath wireless drivers | component | GitHub (inside torvalds/linux) | https://github.com/torvalds/linux/tree/master/drivers/net/wireless/ath | not-applicable | unknown | n/a | Component of the Linux kernel (R013), not a repository. Alias only. |
| R013 | Linux kernel | official-mirror | GitHub | https://github.com/torvalds/linux | verified-github-api | no | NOASSERTION | Maintainer's own tree on GitHub. Primary hosting is believed to be git.kernel.org (not verified this session). Included in decision list. |
| R035 | LXAppearance | upstream | GitHub | https://github.com/lxde/lxappearance | verified-github-api | no | GPL-2.0 |  |
| R040 | LXQt (meta repository) | meta-repo | GitHub | https://github.com/lxqt/lxqt | verified-github-api | no | not reported by API | Umbrella repo (submodule checkout + discussions); individual components live in other repos |
| R082 | Mesa | upstream | freedesktop.org GitLab | https://gitlab.freedesktop.org/mesa/mesa | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; not checkable this session. |
| R021 | Mutter | upstream | GNOME GitLab | https://gitlab.gnome.org/GNOME/mutter | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; GitLab not checkable with tools available this session. |
| R025 | Nautilus | upstream | GNOME GitLab | https://gitlab.gnome.org/GNOME/nautilus | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; GitLab not checkable with tools available this session. |
| R036 | picom | upstream | GitHub | https://github.com/yshui/picom | verified-github-api | no | NOASSERTION |  |
| R080 | PipeWire | upstream | freedesktop.org GitLab | https://gitlab.freedesktop.org/pipewire/pipewire | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; not checkable this session. |
| R041 | Rofi | upstream | GitHub | https://github.com/davatorium/rofi | verified-github-api | no | NOASSERTION |  |
| R096 | scrcpy | upstream | GitHub | https://github.com/Genymobile/scrcpy | verified-github-api | no | Apache-2.0 |  |
| R019 | snapd | moved | GitHub | https://github.com/canonical/snapd | verified-github-api | no | not checked | Previously snapcore/snapd (alias). canonical/snapd confirmed to exist and not be a fork. |
| R079 | Sound Open Firmware | upstream | GitHub | https://github.com/thesofproject/sof | verified-github-api | no | NOASSERTION | Firmware/audio DSP project |
| R039 | Sway | upstream | GitHub | https://github.com/swaywm/sway | verified-github-api | no | MIT |  |
| R014 | systemd | upstream | GitHub | https://github.com/systemd/systemd | verified-github-api | no | GPL-2.0 |  |
| R015 | Ubuntu Desktop Installer | upstream | GitHub | https://github.com/canonical/ubuntu-desktop-installer | verified-github-api | yes | GPL-3.0 | ARCHIVED (last push 2024-03-06). Old URL used capital C 'Canonical'; canonical/ is current. Deprecated. |
| R097 | Ventoy | upstream | GitHub | https://github.com/ventoy/Ventoy | verified-github-api | no | GPL-3.0 |  |
| R081 | WirePlumber | upstream | freedesktop.org GitLab | https://gitlab.freedesktop.org/pipewire/wireplumber | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; not checkable this session. |
| R083 | X.Org X server | upstream | freedesktop.org GitLab | https://gitlab.freedesktop.org/xorg/xserver | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; not checkable this session. |
| R031 | XFCE Panel | upstream | XFCE GitLab | https://gitlab.xfce.org/xfce/xfce4-panel | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; not checkable this session. |
| R033 | XFCE Power Manager | upstream | XFCE GitLab | https://gitlab.xfce.org/xfce/xfce4-power-manager | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; not checkable this session. |
| R029 | XFCE Session | upstream | XFCE GitLab | https://gitlab.xfce.org/xfce/xfce4-session | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; not checkable this session. |
| R032 | XFCE Settings | upstream | XFCE GitLab | https://gitlab.xfce.org/xfce/xfce4-settings | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; not checkable this session. |
| R034 | XFCE Terminal | upstream | XFCE GitLab | https://gitlab.xfce.org/apps/xfce4-terminal | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; not checkable this session. |
| R030 | Xfwm4 | upstream | XFCE GitLab | https://gitlab.xfce.org/xfce/xfwm4 | unverified | unknown | unknown | GitLab URL supplied in earlier conversation; not checkable this session. |

## Developer tools & runtimes (9)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| R075 | Cargo | upstream | GitHub | https://github.com/rust-lang/cargo | verified-github-api | no | Apache-2.0 |  |
| R072 | CPython | upstream | GitHub | https://github.com/python/cpython | verified-github-api | no | NOASSERTION |  |
| R069 | Git | official-mirror | GitHub (mirror) | https://git.kernel.org/pub/scm/git/git.git | verified-github-api | no | NOASSERTION | GitHub repo describes itself as a publish-only mirror. kernel.org URL is from my own knowledge, not verified this session. Starring left to your decision. |
| R076 | GitHub CLI | upstream | GitHub | https://github.com/cli/cli | verified-github-api | no | MIT |  |
| R070 | Node.js | upstream | GitHub | https://github.com/nodejs/node | verified-github-api | no | NOASSERTION |  |
| R071 | npm CLI | upstream | GitHub | https://github.com/npm/cli | verified-github-api | no | NOASSERTION |  |
| R073 | pip | upstream | GitHub | https://github.com/pypa/pip | verified-github-api | no | MIT |  |
| R077 | The Silver Searcher | upstream | GitHub | https://github.com/ggreer/the_silver_searcher | verified-github-api | no | Apache-2.0 | Not archived but last push 2024-06-16: possibly unmaintained |
| R074 | uv | upstream | GitHub | https://github.com/astral-sh/uv | verified-github-api | no | Apache-2.0 |  |

## Knowledge & notes (3)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| A013 | Obsidian API types | upstream | GitHub | https://github.com/obsidianmd/obsidian-api | verified-github-api | no | not checked | Addition: type definitions for Obsidian plugin development |
| A014 | Obsidian help docs | documentation-repo | GitHub | https://github.com/obsidianmd/obsidian-help | verified-github-api | no | not checked | Addition (documentation repo) |
| R088 | Obsidian releases | releases-repo | GitHub | https://github.com/obsidianmd/obsidian-releases | verified-github-api | no | not reported by API | Community plugin/theme list and release metadata. NOT the source code of the Obsidian application. |

## Personal finance (4)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| A003 | Firefly III | upstream | GitHub | https://github.com/firefly-iii/firefly-iii | verified-github-api | no | AGPL-3.0 | Addition: discussed/considered in earlier conversation; usage not established |
| A002 | Ghostfolio | upstream | GitHub | https://github.com/ghostfolio/ghostfolio | verified-github-api | no | AGPL-3.0 | Addition: discussed/considered in earlier conversation; usage not established |
| R067 | Maybe | upstream | GitHub | https://github.com/maybe-finance/maybe | verified-github-api | yes | AGPL-3.0 | ARCHIVED (last push 2025-07-24). Deprecated. |
| R068 | Sure | upstream | GitHub | https://github.com/we-promise/sure | verified-github-api | no | AGPL-3.0 | Appears to continue Maybe; relationship not verified |

## Media, downloads & games (5)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| R092 | Deluge | official-mirror | GitHub (mirror) | unknown | verified-github-api | no | NOASSERTION | GitHub repo is labelled 'Git mirror, PRs only'. Primary upstream location not verified this session. Starring left to your decision. |
| R093 | Fragments | upstream | GNOME GitLab (World) | https://gitlab.gnome.org/World/Fragments | corrected-via-web | unknown | GPL-3.0-or-later (per distro packaging metadata) | Original lead FragmentsApp/Fragments returns 404 (verified via GitHub API). Upstream confirmed via project README and distro packaging. |
| R095 | OBS Studio | upstream | GitHub | https://github.com/obsproject/obs-studio | verified-github-api | no | GPL-2.0 |  |
| R090 | qBittorrent | upstream | GitHub | https://github.com/qbittorrent/qBittorrent | verified-github-api | no | NOASSERTION |  |
| R091 | Transmission | upstream | GitHub | https://github.com/transmission/transmission | verified-github-api | no | NOASSERTION |  |

## Research & experiments (1)

| ID | Project | Kind | Platform | Upstream | Verification | Archived | License (GitHub API) | Notes |
|---|---|---|---|---|---|---|---|---|
| A015 | libxenon | community-fork | GitHub | https://github.com/Free60Project/libxenon | verified-github-api | no | not checked | Addition: Xbox 360 homebrew library. GitHub fork flag is true; parent not checked. Starring left to your decision. |
