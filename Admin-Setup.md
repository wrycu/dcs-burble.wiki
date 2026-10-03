# Server setup

This page sets up dcs-lso on a DCS dedicated server: the **central** service (the website and the
greenie board) and a **collector** for each DCS server instance. The two can run on the same machine
or on different ones.

The examples are for a Linux host running DCS under Wine with
[dcs-server-wine](https://github.com/ActiumDev/dcs-server-wine), using systemd *user* services. On
Windows the commands are the same; only the service wrapper and paths differ.

## Requirements

- Python 3.13+ and [uv](https://docs.astral.sh/uv/).
- A DCS dedicated server.
- An [SRS](https://github.com/ciribob/DCS-SimpleRadioStandalone) server, if you want live LSO calls.
  The collector speaks SRS protocol 2.3.8.2.
- A reverse proxy with HTTPS (e.g. Caddy) to publish central.

```bash
git clone https://github.com/wrycu/dcs-lso.git ~/dcs-lso
cd ~/dcs-lso && uv sync
```

## 1. Central

Central stores passes, grades them and serves the website. It uses SQLite in its data directory.

```bash
uv run dcs-lso central --data-dir ~/dcs-lso-data/central serve --host 127.0.0.1 --port 8000
```

As a service, use the example unit:

```bash
mkdir -p ~/.config/systemd/user
cp deploy/systemd/dcs-lso-central.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now dcs-lso-central
loginctl enable-linger "$USER"   # keep user services running without a login session
```

It listens on `127.0.0.1:8000` only. Publish it through your reverse proxy, for example with Caddy:

```
lso.example.com {
    reverse_proxy 127.0.0.1:8000
}
```

**Central options** (flags go before the subcommand: `dcs-lso central --data-dir ... serve`):

| Flag | Environment variable | Default | Meaning |
|---|---|---|---|
| `--data-dir` | `DCS_LSO_DATA_DIR` | `data` | Slices, uploads and the SQLite database. |
| `--database-url` | `DCS_LSO_DATABASE_URL` | SQLite in the data dir | Any SQLAlchemy URL. |
| `--require-upload-token` | `DCS_LSO_REQUIRE_UPLOAD_TOKEN` | off | Only accept recording uploads made with a source's token. |

The data directory holds:
- `lso.db`: the database;
- `slices/`: one small Tacview file per pass, kept forever;
- `uploads/`: recordings being processed (cleaned up automatically).

Back up the whole directory.

## 2. A source for each server

Each collector uploads under a **source**, with its own token:

```bash
uv run dcs-lso central --data-dir ~/dcs-lso-data/central add-source server1
```

The token is printed once. Keep it secret: anyone holding it can upload passes as that server.

Use `--kind pilot` for a source meant for a pilot's own collector (see [Pilot collector](#pilot-collector)).

## 3. DCS: Tacview real-time telemetry

Tacview is built into DCS. In the dedicated server's `Saved Games/<DCS folder>/Config/options.lua`, in
the `["Tacview"]` section:

```lua
["tacviewRealTimeTelemetryEnabled"] = true,
["tacviewRealTimeTelemetryPassword"] = "choose-a-password",
["tacviewRealTimeTelemetryPort"] = "42674",
```

- **Delay:** turning on real-time telemetry also lifts `tacviewPlaybackDelay` for the collector.
- **Capture mode:** `tacviewDataCaptureMode` doesn't change how often other aircraft are sampled
  (about 5 Hz), so leave it as it is.
- **Firewall:** the collector connects from the same machine, so don't open port 42674 to the
  internet.
- **Tacview app:** don't connect the Tacview app in real-time mode to the server, or it takes the
  connection.

## 4. DCS: the hook

The hook is optional but recommended. Without it you get no DCS grade or wire, no wind correction, no
side numbers or liveries and no frequency detection.

```bash
cp hooks/dcs-lso-hook.lua "<Saved Games>/<DCS folder>/Scripts/Hooks/"
```

Restart the DCS server. The hook writes lines starting with `DCSLSO` to `dcs.log`, and the collector
reads that file. To check it's working:

```bash
uv run dcs-lso hook-listen --log "<Saved Games>/<DCS folder>/Logs/dcs.log" --from-start
```

You should see `handler injection` when a mission loads, plus wind, slot and carrier lines.

Two things to know:
- **DCS's grade and wire** only reach the server when the pilot uses carrier comms. A ball call isn't
  needed.
- **On a dedicated server the wire animation is always 0** (a DCS bug). The wire comes from DCS's LSO
  grade, or from dcs-lso's own estimate.

## 5. Voice clips

The live calls are pre-rendered with a [Piper](https://github.com/OHF-Voice/piper1-gpl) voice. Do this
once, and again after updates that add phrases:

```bash
mkdir -p ~/dcs-lso-data/voice && cd ~/dcs-lso-data/voice
uv run --project ~/dcs-lso python -m piper.download_voices en_US-ryan-high
uv run --project ~/dcs-lso dcs-lso voice build en_US-ryan-high.onnx -o clips-ryan
```

The build prints each phrase and its length. The output folder is the collector's `--voice-dir`.

## 6. The collector

You need one collector per DCS server instance. It:
- reads the Tacview stream, detects passes and makes the live calls;
- archives each session;
- uploads each pass to central.

```bash
uv run dcs-lso collect \
    --url https://lso.example.com --token <token> \
    --tacview-password <password> \
    --dcs-log "<Saved Games>/<DCS folder>/Logs/dcs.log" \
    --voice-dir ~/dcs-lso-data/voice/clips-ryan \
    --work-dir ~/dcs-lso-data/server1/collector
```

### As a service

The example unit is a template, named after the dcs-server-wine instance:

```bash
cp deploy/systemd/dcs-lso-collector@.service ~/.config/systemd/user/
mkdir -p ~/.config/dcs-lso
cat > ~/.config/dcs-lso/server1.env <<'EOF'
DCS_LSO_URL=http://127.0.0.1:8000
DCS_LSO_TOKEN=<token from add-source>
TACVIEW_PASSWORD=<tacviewRealTimeTelemetryPassword>
EOF
chmod 600 ~/.config/dcs-lso/server1.env
systemctl --user daemon-reload
systemctl --user enable --now dcs-lso-collector@server1
```

Check the `--dcs-log` and `--voice-dir` paths in the unit match your install.

### Collector options

| Flag | Environment variable | Default | Meaning |
|---|---|---|---|
| `--url` | `DCS_LSO_URL` | none | Central's URL. Without it, passes stay queued locally. |
| `--token` | `DCS_LSO_TOKEN` | none | The source's upload token. |
| `--tacview-host`, `--tacview-port` | | `127.0.0.1`, `42674` | The Tacview real-time stream. |
| `--tacview-password` | | none | `tacviewRealTimeTelemetryPassword`. |
| `--dcs-log` | | none | `dcs.log`, for the hook's events. |
| `--debrief` | | `debrief.log` next to `--dcs-log` | DCS's debrief log (grades at mission end). |
| `--voice-dir` | | none | Voice clips. Live calls need this. |
| `--mode` | | `server` | `pilot`: record and upload only, never transmit. |
| `--work-dir` | | `collector` | Session archive, upload queue, cached config. |
| `--keep-archives-days` | `DCS_LSO_KEEP_ARCHIVES_DAYS` | 90 | See [Retention](#retention). |
| `--keep-sent-days` | `DCS_LSO_KEEP_SENT_DAYS` | 14 | |
| `--keep-rejected-days` | `DCS_LSO_KEEP_REJECTED_DAYS` | 30 | |
| `-v` | | | Debug logging. |

The work directory holds:
- `archive/`: each session's full recording (zipped when it ends), for re-slicing;
- `outbox/pending/`: passes waiting to upload. This queue survives restarts and central outages;
- `outbox/sent/`: local copies of uploaded passes;
- `outbox/rejected/`: passes central refused, kept for inspection;
- `config.json`: the last configuration fetched from central.

## 7. Turning on live calls

Live calls are **off** until you enable them in the source's configuration on central. The collector
fetches its configuration every minute and applies changes **from the next mission**.

Write a JSON file and set it:

```json
{
  "callouts": {
    "enabled": true,
    "srs": {"host": "127.0.0.1", "port": 5002, "coalition": 2, "name": "LSO"},
    "frequency_mhz": 127.5,
    "modulation": "AM"
  }
}
```

```bash
uv run dcs-lso central --data-dir ~/dcs-lso-data/central set-config server1 server1.json
```

The collector log then says `live callouts ON` at the next mission start. If it says `OFF`, the reason
follows (not enabled, no `--voice-dir`, or pilot mode).

### Configuration reference

**`callouts`:**

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `false` | Make live calls. |
| `srs.host`, `srs.port` | `127.0.0.1`, `5002` | The SRS server. |
| `srs.coalition` | `2` | 0 spectator, 1 red, 2 blue. |
| `srs.name` | `LSO` | The name shown in SRS. |
| `frequency_mhz`, `modulation` | `127.5`, `AM` | The default LSO frequency. |
| `carriers` | `{}` | A frequency per carrier, keyed by the carrier's unit name in the mission: `{"CVN-75 Harry S. Truman": {"frequency_mhz": 127.6, "modulation": "AM"}}`. |
| `calls` | all | A list of the calls to make, by their text (e.g. `["wave off", "power", "you're low"]`); calls not listed are never made. |
| `thresholds` | built-in | Fine-tuning the call rules (advanced; the names are in `src/dcs_lso/callouts/rules.py`, `Thresholds`). |

**Which frequency a carrier's calls use:**
1. its entry in `carriers`;
2. otherwise, the frequency set for it in the mission editor (detected by the hook);
3. otherwise, the default `frequency_mhz`.

Several carriers in one mission each get their own frequency.

**`retention`:** see below.

## Retention

The collector removes old files at start-up and every 6 hours:

| Files | Default | Setting |
|---|---|---|
| Session archives | 90 days | `archives_days` |
| Local copies of uploaded passes | 14 days | `sent_days` |
| Rejected passes | 30 days | `rejected_days` |

`0` means keep forever. Passes still waiting to upload, and the session in progress, are never
removed.

Set retention on central for each source, e.g. `{"retention": {"archives_days": 180}}` in the same
JSON as `callouts`. You can also set it locally with the `--keep-*-days` flags or environment variables,
which win over central.

Central keeps its pass slices forever.

## Uploads from the website

Anyone can upload a Tacview recording at `/upload`.
- **Without a token:** only the recording's **own pilot** is imported, meaning whoever flew on the PC
  that recorded it. If there's more than one, the uploader picks.
- **With a source's token:** every pass in the recording is imported.
- **Pilot passwords:** a pilot can set a password on their settings page (`/pilots/<name>/settings`).
  Their passes then can't be uploaded without it. The first person to set a password for a name claims
  it.
- **Forgotten password:** an admin clears it with:
  ```bash
  uv run dcs-lso central --data-dir ~/dcs-lso-data/central reset-password "<pilot name>"
  ```
- **Default name:** passes flown under DCS's default name, "New callsign", are never recorded.

To accept only token uploads, start central with `--require-upload-token`.

## Pilot collector

A pilot can run a collector on their own PC. It uploads their own track, which has their real AOA and
twice the sample rate. Central merges it with the server's report of the same landing, and that
landing is graded from the better track.

1. On central, create a pilot source:
   ```bash
   uv run dcs-lso central --data-dir ~/dcs-lso-data/central add-source <pilot>-pc --kind pilot
   ```
2. On the pilot's PC, enable Tacview real-time telemetry in their own DCS (as in step 3).
3. Run the collector while flying:
   ```bash
   uv run dcs-lso collect --mode pilot --url https://lso.example.com --token <token> ^
       --debrief "%USERPROFILE%\Saved Games\DCS\Logs\debrief.log"
   ```
   With `--debrief`, the pilot's own DCS grades and wires are added at mission end.

Pilot mode never transmits on SRS.

## Updating

```bash
cd ~/dcs-lso && git pull
cp hooks/dcs-lso-hook.lua "<Saved Games>/<DCS folder>/Scripts/Hooks/"   # if the hook changed
systemctl --user restart dcs-lso-central dcs-lso-collector@server1
```

- **Dependencies:** the units run `uv run --frozen`, which installs them as needed.
- **Hook:** a changed hook needs a DCS server restart.
- **New phrases:** rebuild the voice clips when an update adds them.
- **Grading changes:** when an update changes grading (the grading version), regrade the stored passes:
  ```bash
  uv run dcs-lso central --data-dir ~/dcs-lso-data/central regrade
  ```
- **DCS itself, with dcs-server-wine:** run `systemctl --user start dcs-updater`, then start
  `dcs-server@server1` again.

## Troubleshooting

| Symptom | Check |
|---|---|
| Nothing reaches the board | Collector logs: `journalctl --user -u dcs-lso-collector@server1 -f`. Look in `outbox/pending/` (central unreachable?) and `outbox/rejected/` (central refused; the reason is in the log). |
| Collector can't connect to Tacview | `uv run dcs-lso probe --password <password> --duration 30` on the server. Is real-time telemetry enabled, and is a mission running? |
| No DCS grade or wire, no side numbers | Is the hook installed? Run `hook-listen` (step 4). Did the pilot use carrier comms? |
| No live calls | Collector log at mission start: `live callouts OFF (...)` gives the reason. Test SRS with `uv run dcs-lso srs-say --host <srs> --freq 127.5 --tone 2` and listen in a cockpit. |
| Calls on the wrong frequency | Set the carrier explicitly under `callouts.carriers` (by its unit name). |
| A stuck pass after everyone left | DCS pauses an empty server. The collector slices after 10 s without new frames. |
