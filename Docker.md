# Docker

The brain on an always-on Linux box or home server: the page in one container, the scheduled jobs in another. Experimental — the desktop launchers in [Installing](Installing) remain the recommended way to run a brain.

The image holds only the environment (Python, Node, Claude Code, git). Your brain — code and your data, one folder as always — is bind-mounted into the container, so an update is a `git pull` on the host and a restart. The image only rebuilds when the Dockerfile itself changes.

## Setup

Clone the repo (or unzip the package you were sent) into a permanent folder on the server, then from inside it:

```
BRAIN_ALLOWED_HOSTS=localhost,127.0.0.1,192.168.1.50 docker compose up -d --build
```

Put every name you will reach the page by — LAN IP, hostname, tailnet name — in `BRAIN_ALLOWED_HOSTS`. The server refuses requests under any other name. That refusal is the same guard that protects a desktop brain from malicious web pages, kept on even though a container has to bind to all interfaces.

Sign Claude Code in once; it persists in a volume across restarts:

```
docker exec -it life-brain claude
```

Then open `http://<your-server>:7718` and run `/onboard` for the first fill.

## The cron container

`life-brain-cron` runs the same two scheduled jobs a Mac runs with launchd: the 07:00 morning plan and the 01:00 night shift, in the container's `TZ`. Logs land in `brain/.morning.log` and `brain/.night.log` in your folder. If you change the hours in `docker/crontab`, keep night at least five hours before morning — the reason is explained at the top of `night.sh`.

## Updating

```
git pull
docker compose restart
```

## What does not work in a container

Integrations that read secrets from a desktop keychain — Beeper, the Telegram bot, bank feeds, email — quietly skip; the page and the scheduled jobs run without them. For phone access, run Tailscale on the host (or as its own container) and front port 7718 with `tailscale serve` — see [Connections](Connections).

---

[Home](Home) · [Installing](Installing) · [The page](The-page) · [Talking to it](Talking-to-it) · [Commands](Commands) · [How it works](How-it-works) · [The seven looks](The-seven-looks) · [Connections](Connections) · [Privacy and boundaries](Privacy-and-boundaries) · [Troubleshooting](Troubleshooting)
