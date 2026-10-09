# Getting started: pilots

If your community's server runs Burble, you're already being graded: every pass shows up on its hub's greenie board under your DCS name.

## Join the hub

1. Open your community's hub (e.g., `https://lso.example.com`) and click **Join**.
2. Use the name you fly under in DCS, and pick a password.
3. If you want more precise passes or want landings captured from any server, set a pilot token:

    a. Navigate to your **Settings** page

    b. Create a new pilot token and set it in DCS (see below)

## Talk to the LSO

On a server with listening turned on, the LSO answers on the carrier's LSO frequency in SRS:
- When within 1.25nm, call the ball using the following format: `<side number>, <aircraft type> ball, <fuel state>`
    - For example, "305, Hornet ball, 5.2" would mean you are side number 305, a Hornet, and you have about 5,200 pounds of fuel remaining
- For additional talk-on, feel free to call "Clara"


## Install the pilot hook (optional)

The pilot hook records your jet and sends it to your hubs. The hub then grades you from your real data instead of the server's copy, and can estimate your wire without DCS carrier comms. On servers that don't run Burble, it still gets you graded: the hub rebuilds the carrier from your jet's track.

### Install Pilot Hook

Download the `pilot-hook` folder from the repository and copy its contents into your DCS Saved Games folder (`Saved Games\DCS`, or `DCS.openbeta`):

```
Mods\Services\Burble\                 # the settings page
Scripts\Hooks\burble-pilot-hook.lua   # the uploader
Scripts\burble-pilot-recorder.lua     # the recorder
```

### Set up

In DCS: **Options > Special > Burble**.

- **Hub address:** your community's hub, e.g. `lso.example.com`. Supports up to three hubs
- **Pilot token:** lets that hub take your traps flown on any server. Create one on your Settings page on that hub. You don't need one for the hub of the server you're flying on; it recognises you
- **Send my traps to all hubs:** on by default. Each trap goes to the current server's hub and to every other hub that has a token set

