Below is a Codex execution spec to (A) add the Boyds/boids field-sim into SCENE_CITY, (B) remove the city’s hard respawn bounds, and (C) make the city feel alive with more creep primitives + real combat/XP loops (including the missing “killable + XP to nearby teammates” part that your stadium spec doesn’t currently spell out).

I’m grounding the XP/kill plumbing in what’s already in the construct: you already have team-range XP sharing via award_creep_xp() and NPC damage/death/respawn via city_npc_apply_damage() (it sets respawn time and calls XP award on death). 

SHANKPIT_CONSTRUCT

 

SHANKPIT_CONSTRUCT

0) Goals (what Codex must deliver)
G0.1 — City feels “alive”

Ambient motion: flocking “Boyds” (boids) in the sky + ground “agents” that do stuff.

NPCs cluster in districts (market/lane/security/entropy/etc), move with intent, and react to players.

G0.2 — Combat loop works everywhere (stadium + city)

Creeps are killable, have HP, take damage from player attacks, die, respawn, and award XP:

Killer gets full XP.

Nearby teammates (same team) within radius get a share. (Already implemented; spec must formalize it.) 

SHANKPIT_CONSTRUCT

 

SHANKPIT_CONSTRUCT

G0.3 — No hard “respawn bounds” in city

City can be explored without teleporting / snapping back.

If the engine needs bounds for physics, use soft bounds (pushback + warning) or streaming tiles (preferred).

1) What’s already in the build (so we don’t reinvent)
1.1 XP / team-share exists (but stadium spec doesn’t mention it)

award_creep_xp():

Computes reward by NPC type (creep_reward_for_type).

Iterates all players in same scene + same team as killer.

Gives XP if within xp_radius.

Killer gets base_xp, teammates get base_xp * team_share_pct. 

SHANKPIT_CONSTRUCT

1.2 Kill → respawn exists (for city NPCs)

city_npc_apply_damage():

Finds nearest active NPC to hit point.

Subtracts HP.

On death: deactivates, schedules respawn, calls award_creep_xp(). 

SHANKPIT_CONSTRUCT

Implication: Your stadium spec is missing the documentation + wiring for this loop (and city creep types are likely spawned but not driven by meaningful AI).

2) Stadium spec patch (the “missing part” you asked for)

Codex: Update the Stadium spec doc/section (wherever it lives in repo) to include:

2.1 Creep combat contract (applies to stadium + city)

Each creep has:

type, hp/max_hp, alive, scene_id, team_affiliation (usually neutral), spawn_zone, respawn_time.

Damage sources:

Hitscan / projectile / melee all call a single function:

npc_apply_damage(scene_id, hit_pos, damage, attacker_client_id, now_ms)

That function routes to the correct NPC pool for that scene.

2.2 Death + respawn

When HP reaches 0:

Mark inactive.

Set respawn_time_ms = now_ms + respawn_delay_ms (per spawn zone / per type).

Trigger XP award:

Determine killer (last hit within N seconds).

Determine killer team.

Call award_creep_xp(npc, killer_id, killer_team) (already done for city NPCs). 

SHANKPIT_CONSTRUCT

2.3 XP distribution

XP reward defined per creep type:

base_xp

xp_radius

team_share_pct

Award rule:

Killer gets base_xp.

Teammates in same scene + team within radius get floor(base_xp * team_share_pct). 

SHANKPIT_CONSTRUCT

2.4 UI feedback (minimal)

On kill:

Floating text “+XP” for killer and teammates who received share.

Optional: mini feed “<player> killed <creep type>”.

3) City expansion: remove hard respawn bounds

Codex: find where the city is enforcing “hard bounds” (common patterns: clamping x/z, teleport to spawn when out-of-range, or “respawn volume” checks).

3.1 Replace hard teleport with one of these (pick A now, keep B as future)

A) Soft bounds (fast, minimal code risk)

Define CITY_SOFT_RADIUS (e.g., 2400m).

If player crosses:

Apply gentle inward acceleration to velocity (like wind).

Gradually vignette/warn “Leaving city”.

Never teleport.

Projectiles/NPCs can still be culled beyond a “sim radius” for perf.

B) Streaming tiles (best feel)

City becomes “infinite-ish” via repeating tiles:

Keep player world coords unbounded.

Render + collision are generated from a tile coordinate:

tile_x = floor(player.x / TILE_SIZE)

tile_z = floor(player.z / TILE_SIZE)

Each tile instantiates roads/buildings/props deterministically via hash(tile_x,tile_z).

NPC spawn zones attach to tiles.

Deliverable now: implement A and lay scaffolding for B.

4) Add “Boyds” field simulation to SCENE_CITY (your Go example → Shankpit)

You want the behavioral feel of your Go sim:

boids (ambient)

goblins (agent types)

foxes (agent types)

fields (pheromone/power/city/entropy/rubble/market/lane/security/spotlight/dragonHeat)

4.1 Implementation strategy in Shankpit

Codex: implement a lightweight CityFieldSim that runs only when a city scene is active and costs ~O(grid + agents) per tick.

Data

Grid:

CITY_FIELD_W x CITY_FIELD_H (start 64x64).

Each cell stores the same channels as your Go sim (float arrays).

Agents:

NUM_BOIDS (visual only; can be client-only)

NUM_GOBLINS, NUM_FOXES (map these to “city NPC primitives” or drive spawn weights)

Optional DRAGON_EVENT toggles.

Determinism

For multiplayer readiness: drive random with a deterministic hash:

hash(scene_seed, tick, agent_id) not rand().

If you’re still local-only, you can use rand() but structure it so it’s swappable.

4.2 Where it plugs into game loop

Codex: locate the per-tick update for local simulation (often update_entity, local_update, or a scene update switch). Add:

city_fields_init_if_needed(scene_id)

city_fields_step(dt, now_ms, scene_id)

city_fields_debug_draw() (optional overlay)

4.3 How it affects gameplay (so it’s not “just a screensaver”)

Use fields to drive:

Spawn composition: merchant density in high market, raiders in high entropy, etc.

Patrol lanes: fox courier boosts lane; lane spawns “courier” NPCs.

Security hotspots: high security spawns guards / reduces hostile spawns.

Dragon event: temporarily spikes entropy/spotlight, attracts apex predators.

5) “More different types of creeps” — add primitives (Red Garden set)

Right now, creeps exist as types but “don’t do anything” (common symptom: spawned but no AI state machine / no attack / no navigation). Codex should implement a small set of primitives that combine to form many “types”.

5.1 Primitive behaviors (mix-and-match)

Implement these as reusable components:

WANDER

Roam within district radius; avoid blocked points.

SEEK_PLAYER

Acquire nearest player within aggro radius; path directly (no navmesh needed initially).

STRAFE_ORBIT

Circle target at preferred range.

RANGED_POKE

Fire slow projectiles or hitscan at cooldown.

MELEE_LUNGE

Short burst forward + damage if close.

FLEE

Run to home zone when low HP.

CALL_FOR_HELP

On damage, nearby same-faction creeps temporarily aggro.

DISTRICT_JOB (flavor AI)

Merchant moves between market nodes.

Tinkerer hangs around power nodes.

Scavenger goes to rubble nodes.

5.2 Red Garden creep families (example mapping)

Codex: define a table mapping CityNpcType -> {hp, speed, aggro, behaviors, reward}

Tier 1

Militia: WANDER + SEEK_PLAYER + MELEE_LUNGE (low XP)

Scout: WANDER + SEEK_PLAYER + STRAFE_ORBIT (fast, low HP)

Swarmling: SEEK_PLAYER + MELEE_LUNGE (packs, low XP each)

Ravager: SEEK_PLAYER + MELEE_LUNGE + CALL_FOR_HELP (mid XP)

Tier 2

Hexbound: SEEK_PLAYER + RANGED_POKE + STRAFE_ORBIT (status effect optional later)

Behemoth: WANDER + SEEK_PLAYER (slow, high HP, big XP)

Civilians / City fauna

GoblinScavenger/Tinkerer/Raider/Merchant: DISTRICT_JOB + flee logic (some can turn hostile)

FoxCourier/PitFix/Apex/Show: DISTRICT_JOB + buffs to fields (lane/security/spotlight)

5.3 “Killable + XP” wiring for these types

Ensure all hostile types route damage through the same function used by city (city_npc_apply_damage-like). The kill+respawn+XP pattern is already solid and should be generalized for stadium too. 

SHANKPIT_CONSTRUCT

6) Make city bigger (content + spawn architecture)
6.1 Expand geometry/content without heavy art

Codex: expand “city” by adding procedural prop clusters:

Roads: lane strips (grid-aligned)

Blocks: rectangles of “building” collision boxes

District landmarks: market squares, security outposts, rubble yards, neon spotlight corners

6.2 Spawn zones per district

You already have NpcSpawnZone and spawning that tags home_district and picks NPC type based on district. 

SHANKPIT_CONSTRUCT

Codex should:

Add more zones (or tile-based zones if doing streaming).

Tie zone weight to CityFieldSim channels.

7) Concrete Codex task list (do this in one PR)
Task A — Stadium spec update

Update the stadium spec doc to include sections in §2 (combat/death/XP/team-share/respawn/UI).

Ensure it references the existing behavior (XP radius + team share) as the contract. 

SHANKPIT_CONSTRUCT

Task B — Generalize NPC damage API across scenes

Create npc_apply_damage(scene_id, ...) wrapper:

Routes to city NPC pool for city/stadium as appropriate.

Calls award_creep_xp on death just like city does now. 

SHANKPIT_CONSTRUCT

Hook all weapon hit paths to call this function.

Task C — Remove city hard bounds

Find the city bound check and replace with Soft bounds behavior.

Add a constant + small inward force; never teleport.

Task D — Add CityFieldSim (Boyds)

Implement grid + decay + boids + goblin/fox agents (lightweight).

Connect outputs to:

spawn composition

patrol preferences

occasional “dragon event”

Task E — Implement creep primitives + AI state machine

Add the primitive behaviors and map them to your Red Garden creep families.

Ensure they:

move

aggro

attack (even simple)

die + respawn + award XP

Task F — Make city “bigger”

Expand or tile the city content.

Add more spawn zones.

Ensure perf: cull sim to radius around active players.

8) Codex-ready prompt (copy/paste)

Implement City Alive v0 (Boyds + Creep Primitives + No Hard Bounds + Stadium Combat Spec).
Repo: SHANKPIT.
Goals:

City scene feels alive: add a lightweight deterministic CityFieldSim inspired by the provided Go boids/goblin/fox field sim.

Remove hard respawn bounds in city; replace any teleport/clamp with soft bounds (pushback + warning).

Add creep primitives + AI state machine so different NPC types actually move/aggro/attack.

Ensure creeps are killable and award XP to killer + nearby teammates in range; update stadium spec docs to include this contract.

Constraints:

Use existing XP and NPC death plumbing where possible. The code already awards team-range XP in award_creep_xp() and kills/respawns NPCs in city_npc_apply_damage(); keep/extend these patterns.

Keep sim cost bounded (grid 64x64; agents limited; cull beyond radius).

Make randomness deterministic (hash-based) where feasible.

Deliverables:

New/updated code implementing CityFieldSim, creep primitives, and soft bounds.

Stadium spec updated with explicit sections: creep HP/damage/death/respawn/XP radius/team share/UI feedback.

Tests or debug toggles: simple on-screen overlay showing field channels + NPC counts per district.

Acceptance:

In city and stadium, a player can kill a hostile creep; the killer gets XP; teammates nearby get shared XP; creep respawns after delay.

City exploration no longer snaps you back with hard respawn bounds.

City has visibly different NPC behaviors by type/district (merchants cluster, raiders hunt, guards patrol, etc).