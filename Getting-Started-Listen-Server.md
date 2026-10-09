Hosting from your own DCS (Windows) works like a [dedicated server](Getting-Started-Dedicated-Server), with every piece on one PC. Your own passes are graded from your own jet, so as the host you don't need the pilot hook.

> Burble has mostly been run on Linux so far. The server agent on Windows should work the same way, but hasn't been tried much yet: please report what you find.

You need:

- a hub to report to, and a **server agent token** from its admin (see [New hub](Getting-Started-New-Hub))
- Tacview, and the SRS server running on your PC while you host
- [uv](https://docs.astral.sh/uv/getting-started/installation/) (it installs Python for you) and [Git](https://git-scm.com/download/win)

## 1. Tacview's live stream

In DCS, **Options > Special > Tacview**:

1. Tick **Tacview Module Enabled**
2. Under **Real-Time Telemetry**
   - tick **Enabled**
3. Click **OK**

## 2. The server hook

Copy `hooks\burble-server-hook.lua` from the repository into `Saved Games\DCS\Scripts\Hooks\`, then restart DCS.

## 3. Install Burble

In PowerShell or Bash:

```powershell
git clone https://github.com/wrycu/dcs-burble $HOME\dcs-burble
cd $HOME\dcs-burble
uv sync --extra listen
```

## 4. The voice and listening

```powershell
mkdir $HOME\burble-data\voice; cd $HOME\burble-data\voice
uv run --project $HOME\dcs-burble python -m piper.download_voices en_US-ryan-high
uv run --project $HOME\dcs-burble burble voice build en_US-ryan-high.onnx -o $HOME\burble-data\voice\clips-ryan
```

For answering pilots' calls, unzip the [Vosk small English model](https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip) into `$HOME\burble-data\vosk-model-small-en-us-0.15`.

## 5. Run the server agent

Start it before (or while) you host:

```powershell
cd $HOME\dcs-burble
$env:BURBLE_URL = "https://lso.example.com"
$env:BURBLE_TOKEN = "<server agent token>"
uv run --extra listen burble agent --work-dir $HOME\burble-data\host\collector `
    --dcs-log "$HOME\Saved Games\DCS\Logs\dcs.log" `
    --voice-dir $HOME\burble-data\voice\clips-ryan --listen-model $HOME\burble-data\vosk-model-small-en-us-0.15
```
