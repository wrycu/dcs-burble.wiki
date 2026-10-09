This sets up Burble next to a DCS dedicated server: it enables live LSO calls over SRS, and every pass gets sent to your community's hub. The examples are for Linux with dcs-server-wine (systemd user services, one DCS instance called `server1`); Windows works the same way with Windows paths.

You need:

- a hub to report to, and a **server agent token** from its admin (see [New hub](Getting-Started-New-Hub));
- [Tacview](https://www.tacview.net/) installed for the DCS server (the free edition is enough);
- an SRS server, for the live calls;
- Python 3.13+ and [uv](https://docs.astral.sh/uv/) on the server machine.

## 1. Tacview's live stream

1. In DCS, go to Options -> Special -> Tacview
2. Under `Real-Time Telemtry`, tick `enabled`

The server agent connects to port 42674 on the same machine, so it doesn't need opening in the firewall.

## 2. The server hook

1. Copy `hooks/burble-server-hook.lua` from the repository into the server's `Saved Games/<DCS folder>/Scripts/Hooks/`
2. **Restart DCS** to load it. Hooks only load when DCS starts; restarting the mission isn't enough

## 3. Install Burble

```bash
git clone https://github.com/wrycu/dcs-burble ~/dcs-burble
cd ~/dcs-burble
uv sync --extra listen
```

(`--extra listen` is for answering pilots' calls; leave it off if you won't use that)

## 4. The voice

The LSO speaks with a [Piper](https://github.com/rhasspy/piper) voice, rendered once into clips:

```bash
mkdir -p ~/burble-data/voice
cd ~/burble-data/voice
uv run --project ~/dcs-burble python -m piper.download_voices en_US-ryan-high
uv run --project ~/dcs-burble burble voice build en_US-ryan-high.onnx -o ~/burble-data/voice/clips-ryan
```

## 5. Listening (optional)

To answer ball calls, Clara and radio checks, download the [Vosk small English model](https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip) (68 MB) and unzip it into `~/burble-data/vosk-model-small-en-us-0.15`. It runs locally.

## 6. The server agent

Set settings in `~/.config/burble/server1.env`:

```
BURBLE_URL=https://lso.example.com
BURBLE_TOKEN=<server agent token>
```

Install the service from the repository:

```bash
cp ~/dcs-burble/deploy/systemd/burble-agent@.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now burble-agent@server1
```

Or, run the same command by hand:

```bash
uv run --extra listen burble agent --work-dir ~/burble-data/server1/collector \
    --dcs-log "<Saved Games>/<DCS folder>/Logs/dcs.log" --tacview-password <password> \
    --voice-dir ~/burble-data/voice/clips-ryan --listen-model ~/burble-data/vosk-model-small-en-us-0.15
```

## 7. Live calls

The live calls are set on the hub, per server agent. Ask the hub admin to run `burble hub set-config server1 config.json` with something like:

```json
{
  "callouts": {
    "enabled": true,
    "srs": {"host": "127.0.0.1", "port": 5002, "coalition": 2, "name": "LSO"},
    "frequency_mhz": 127.5,
    "modulation": "AM",
    "listen": true,
    "case": "auto"
  }
}
```

## 8. Get your pilots on the pilot hook

Your server can grade every pass on its own, but it only sees its copy of each pilot's jet. That's good enough for the approach, but not for the wire: unless the pilot uses carrier comms, their pass won't have one.

The [pilot hook](Getting-Started-Pilot#install-the-pilot-hook-optional) fixes that. It records the pilot's own jet in their DCS and sends it to the hub, which grades it against your server's carrier. Pilots who install it get:

- **the wire on their traps,** with or without carrier comms (unless the stop was too close between two wires to call);
- **the best grading:** their real AOA, about 50 times a second;
- **their passes on other servers** too, including servers that don't run Burble.

## Updating Burble

```bash
cd ~/dcs-burble && git pull && uv sync --extra listen
cp hooks/burble-server-hook.lua "<Saved Games>/<DCS folder>/Scripts/Hooks/"   # if the hook changed (then restart DCS)
systemctl --user restart burble-agent@server1
```
