# Getting started

Burble is a **complete** LSO for DCS carrier ops. It watches every pass, talks pilots down over SRS, grades each landing, and keeps a greenie board with a trap sheet for every pass.

## Pieces

| Piece | What it does | Where it runs |
|---|---|---|
| **Hub** | The website: greenie board, trap sheets, pilot pages, grading, Discord integration. Communities typically run only one | Any always-on machine with Python |
| **Server agent** | Reads Tacview's live stream, finds passes, makes the live LSO calls over SRS, and sends passes to the hub | One per DCS server, on the same machine |
| **Server hook** | A Lua script that enriches approach data: DCS's grade and wire (when applicable), wind and weather, side numbers, liveries and carrier frequencies | In the DCS server's `Scripts/Hooks` |
| **Pilot hook** | Optional, for pilots. Sends your own jet's track to your configured hubs for sharper grades, a wire estimate, and grades on servers that don't run Burble | In your own DCS |

## Which guide?

- **[I'm a pilot](Getting-Started-Pilot)**: join a hub, and optionally install the pilot hook
- **[I run a dedicated server](Getting-Started-Dedicated-Server)**: live calls and grading on a DCS dedicated server
- **[I host from my own DCS](Getting-Started-Listen-Server)**: the same thing on a listen server
- **[I'm starting a hub for my community](Getting-Started-New-Hub)**: run the website the servers and pilots report to

A community usually needs one hub plus one server agent per DCS server. Pilots don't need to install anything; the pilot hook is a bonus.

Stuck? See [Troubleshooting](Troubleshooting).

## Supported

- **Aircraft:** F/A-18C, F-14 family
- **Carriers:** the Nimitz class
