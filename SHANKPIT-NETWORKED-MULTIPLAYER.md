Acceptance Criteria — Phase 0 (Foundational Multiplayer)

Audience:
Product / Business / Engineering
Goal:
Establish a stable, observable, minimal multiplayer experience suitable for early external users.

1. DEFINITIONS (Business Language)

Server: The authoritative process accepting connections and broadcasting game state.

Client: A player-controlled instance connecting to the server.

Session: A continuous period during which a client is connected.

Active Player: A client that the server currently considers connected and alive.

Snapshot: A server broadcast describing the current state of players.

Disconnect: A client that has left intentionally or stopped communicating.

2. WHAT ALREADY WORKS (LOCK THIS IN)

These behaviors are accepted as working and must continue to work after changes.

2.1 Connectivity

A server can be started from the command line.

Multiple clients can connect to the same server.

Clients receive snapshots from the server.

Clients can observe at least one other player in the world.

2.2 Real-Time Input

Mouse look (yaw/pitch) is transmitted and reflected on other clients.

Movement input is transmitted in real time.

Actions (shooting, jumping) are transmitted.

2.3 Persistence

Server runs continuously without crashing.

Server can run unattended (e.g., inside tmux).

Clients can connect at arbitrary times after server start.

Acceptance:
No changes may regress any of the above behaviors.

3. CORE BUSINESS REQUIREMENTS (MUST-HAVES)

These define whether “multiplayer exists” in a meaningful way.

3.1 Client Identity & Ownership

Requirement

Each connected client is assigned a unique, stable client ID.

That ID must:

remain constant for the session

never be reused while the client is active

be used consistently across all server logic

Acceptance Criteria

When two clients connect:

each client receives a different client ID

each client controls only their own player

A client can never:

damage itself unintentionally

respawn another player by killing someone

control another player’s movement

3.2 Visibility Consistency

Requirement

All active clients must have a consistent view of active players.

Acceptance Criteria

If Client A and Client B are connected:

Client A sees Client B

Client B sees Client A

Player models appear:

in approximately the same world location on all clients

with consistent orientation (yaw/pitch)

No “ghost players” appear after disconnects.

3.3 Server Authority (Minimal)

Requirement

The server is the source of truth for:

player existence

player health

respawn events

Acceptance Criteria

A player death:

is decided by the server

results in exactly one respawn

never affects the wrong player

Clients do not independently decide deaths or respawns.

Note: Full reconciliation and lag compensation are explicitly out of scope for this phase.

3.4 Disconnect Handling (Critical)

Requirement

The server must correctly handle client disconnects.

Acceptance Criteria

If a client stops sending packets for N seconds (configurable):

the server marks that client inactive

the player is removed from snapshots

the client slot becomes available again

The server logs:

when a client connects

when a client disconnects

the reason (timeout or explicit)

Non-Acceptable

“Clients: 1” when no clients are actually connected

Players remaining visible after disconnect

Slots never freeing

3.5 Server Observability

Requirement

The server must expose its state via logs.

Acceptance Criteria
Server output must include:

startup confirmation

connection events

disconnect events

periodic status summary

Example (not format-locked):

[SERVER] Listening on port 6969
[CONNECT] client=2 ip=203.x.x.x
[DISCONNECT] client=2 reason=timeout
[STATUS] tick=300 clients=1


This must be readable via:

terminal

tmux

redirected logs

4. NON-GOALS (Explicitly Out of Scope)

To prevent scope creep, the following are not required for acceptance:

Lag compensation

Client-side prediction

Interpolation / smoothing

Cheat prevention

Matchmaking

Bots (beyond current local use)

Team logic (TDM/CTF scoring)

UI polish

Server admin tools beyond logs

If any of these appear broken, that does not block acceptance.

5. FAILURE CONDITIONS (AUTOMATIC REJECTION)

The build does not pass acceptance if any of the following occur:

Killing another player causes the local player to respawn

Players damage themselves unintentionally

One client can see another, but not vice versa

Player count grows indefinitely after reconnects

Server cannot run unattended for 10+ minutes

Logs do not reflect actual connected clients

6. SUCCESS DEFINITION (BUSINESS POV)

The feature is considered successful when:

“Two people can connect to the same server, see each other, interact, disconnect, and reconnect — without the system lying to us.”

At that point:

multiplayer exists

iteration becomes safe

UX, smoothing, and fun can begin

7. NEXT ACCEPTANCE PHASE (NOT NOW)

Once this passes, the next phase would introduce:

server-authoritative movement

rewind / lag compensation

session lifecycle (lobby → match → end)

But this document ends here.