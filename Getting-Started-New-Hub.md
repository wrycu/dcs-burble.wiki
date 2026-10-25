The hub is your community's website: the greenie board, trap cards, pilot pages, grading and Discord posts. Server agents and pilot hooks send their passes to it.

You need an always-on machine (it can be the DCS server itself) with Python 3.13+, [uv](https://docs.astral.sh/uv/), and a domain name with HTTPS **and** HTTP in front of it (e.g. [Caddy](https://caddyserver.com/)). The examples use Linux and systemd user services.

## 1. Install

```bash
git clone https://github.com/wrycu/dcs-burble ~/dcs-burble
cd ~/dcs-burble
uv sync
```

## 2. Create the hub and its first server agent

```bash
uv run burble hub --data-dir ~/burble-data/central --create add-agent server1
```

This creates the hub's database in `~/burble-data/central` and prints a **server agent token** for `server1`. Give it to that server's admin (see [Dedicated server](Getting-Started-Dedicated-Server)). Add one agent per DCS server.

## 3. Settings

In `~/.config/burble/hub.env` (all optional):

```
BURBLE_PUBLIC_URL=https://lso.example.com
BURBLE_DISCORD_BOARD_WEBHOOK=https://discord.com/api/webhooks/...
BURBLE_DISCORD_TRAPS_WEBHOOK=https://discord.com/api/webhooks/...
BURBLE_PILOT_HOOK_ACCEPT=ours
BURBLE_OTHER_SERVERS=shown
```

- **Discord:** the board webhook keeps one message with the greenie board up to date; the traps webhook posts each landing with its trap sheet. `BURBLE_PUBLIC_URL` makes the links in them work
- **`BURBLE_PILOT_HOOK_ACCEPT`:** `ours` (the default) takes pilot hook traps flown on your own servers only; `any` also takes traps flown by your community on other servers
- **`BURBLE_OTHER_SERVERS`:** `shown` (the default) puts those other-server landings on the board; `hidden` leaves them off unless a viewer picks "All servers"
- **`BURBLE_REQUIRE_UPLOAD_TOKEN=true`:** only accept Tacview uploads made with a token. By default anyone can upload a recording, and only their own passes are imported from it

## 4. Run it

Using systemd:

```bash
# as an account with sudo rights:
sudo loginctl enable-linger burble
mkdir -p ~/.config/systemd/user
cp ~/dcs-burble/deploy/systemd/burble-hub.service ~/.config/systemd/user/
# if needed, run this first: export XDG_RUNTIME_DIR=/run/user/$(id -u)
systemctl --user daemon-reload
systemctl --user enable --now burble-hub
systemctl --user start burble-agent
```

Without systemd:
```bash
uv run burble hub --data-dir ~/burble-data/central serve --host 127.0.0.1 --port 8000
```

## 5. HTTPS, and plain HTTP for pilot hooks

Put it behind HTTPS (sign-in cookies need it). Pilot hooks can't do HTTPS, so `/api/v1/pilot-hook/` must also answer over plain HTTP, with no redirect. With Caddy:

```
http://lso.example.com {
    handle /api/v1/pilot-hook/* {
        reverse_proxy 127.0.0.1:8000
    }
    handle {
        redir https://{host}{uri} 308
    }
}

lso.example.com {
    reverse_proxy 127.0.0.1:8000
}
```

## 6. The first admin

1. On the website, click **Join** and register your name with a password.
2. Make yourself admin:

   ```bash
   uv run burble hub --data-dir ~/burble-data/central set-admin <your name>
   ```

After that, admins manage the hub on the website at **/admin**: pilots (make admin, reset passwords, remove junk sign-ups, aliases, pilot tokens) and server agents (add one, edit its config).

## 7. Live calls for each server

Each server agent's config (SRS address, frequencies, voice, listening, Case I/III) lives on the hub. Set it on **/admin**, or:

```bash
uv run burble hub --data-dir ~/burble-data/central set-config server1 config.json
```

See [Dedicated server, step 7](Getting-Started-Dedicated-Server#7-live-calls) for what goes in it.

## Old recordings

Anyone can upload Tacview recordings on the **Upload** page.

## Upgrading

```bash
cd ~/dcs-burble && git pull && uv sync
systemctl --user restart burble-hub
uv run burble hub --data-dir ~/burble-data/central regrade    # when the grading version changed
```

Regrading updates every stored landing (and the Discord board) with the new rules.
