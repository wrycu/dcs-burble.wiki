# What is it?
TODO

# Usage

# Components
The full setup is made of three main components:
1. A server-side collector ("server hook"), which receives events from Tacview on the DCS server and provides landing guidance over SRS
2. A client-side hook ("pilot hook") which enriches data coming from #1 and ensures all traps get logged, regardless of server support
3. A central server ("hub") hosting a greenie board + trap cards, receiving events from the collector + client side hook, and performing grading

The `server hook` must run on the same machine as the DCS server.

The `hub` may be run anywhere, but must be reachable by pilots and the server hook.

# Architecture
<img width="802" height="672" alt="dcs-lso drawio (3)" src="https://github.com/user-attachments/assets/69934ae0-6d7a-491f-b82a-0a57b347a6a1" />

* `Server Hook` here refers to component #1
* `Pilot Hook` refers to component #2 and is optional
* `Hub` refers to component #3

**A** + **B**: `Server Hook 1` receives Tacview information from DCS and reads DCS logs to receive approach and landing information

**C** + **D**: `Server Hook 1` builds a package of a single, trimmed approach + trap attempt, combines it with the SRS callouts made, and submits it to `Hub A`

**E**: `Server Hook 1` provides real-time LSO callouts to landing pilots

**F**: Users can submit Tacviews of previous landings to the `Hub` and have them graded (useful for backfilling landings)

**G** + **H**: When using the `Pilot Hook` (which is optional), tracks can be sent to `Hub A` even when not on Community A's server (this is configurable by the community)

# Requirements
You must have Tacview installed on the server, and real-time export must be enabled.
Python 3 is also required.

# Setup
TODO