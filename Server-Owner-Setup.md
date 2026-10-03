# What is it?
TODO

# Usage

# Components
The full setup is made of three main components:
1. A server-side collector, which receives events from Tacview on the DCS server and provides landing guidance over SRS
2. A client-side hook which enriches data coming from #1 and ensures all traps get logged, regardless of server support
3. A central server hosting a greenie board + trap cards, receiving events from the collector + client side hook, and performing grading

The `server-side collector` must run on the same machine as the DCS server.

The `central server` may be run anywhere, but must be reachable by pilots and the server-side collector.

# Architecture
<img width="802" height="672" alt="dcs-lso drawio (1)" src="https://github.com/user-attachments/assets/eebc9727-9ed0-44cd-8b27-131de2fbe553" />

* `collector` here refers to component #1
* `optional client hook` refers to component #2
* `central` refers to component #3

**A** + **G**: `Collector 1` receives Tacview information from DCS and reads DCS logs to receive approach and landing information

**B** + **H**: `Collector 1` builds a package of a single, trimmed approach + trap attempt, combines it with the SRS callouts made, and submits it to `Central A`

**C**: `Collector 1` provides real-time LSO callouts to landing pilots

**D**: Users can submit Tacviews of previous landings to the `Central Server` and have them graded (useful for backfilling landings)

**E** + **F**: When using the `client-side hook` (which is optional), tracks can be sent to `Central A` even when not on Community A's server (this is configurable by the community)

# Requirements
You must have Tacview installed on the server, and real-time export must be enabled.
Python 3 is also required.

# Setup
TODO