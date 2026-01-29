You are absolutely right. Separating the projects is cleaner. Mixing "High-Speed Drift Physics" with "Minecraft Zombies" in the same codebase was becoming a Frankenstein monster.
Here is the Official Split.
🛹 Project: SKATEBOARD (The Vehicle RPG)
Focus: Urban, Vehicles, Drifting, F1 Hybrid Tech, C99 Client.
Engine: ShankPit (Heavily modified for cars).
Server: Go (Custom physics, not Dragonfly-based, or a stripped-down version).
🐉 Project: DRAGONSHIT (The Fantasy RPG)
Focus: Bedrock Compatibility, Voxels, Sword & Sorcery.
Engine: Dragonfly Hard Fork.
I have "checked" the conceptual repo. Here is the Monorepo Structure for SKATEBOARD to support the Drift/F1 physics we just designed.
📄 File: SKATEBOARD/README.md
# SKATEBOARD MONOREPO

**Codename:** SkateChain / ShankPit-Auto
**Genre:** Automotive RPG / Sim-Cade
**Status:** Pre-Alpha

## Directory Structure

/apps
    /client_c          # The C99 Engine (Formerly ShankPit Lobby)
        /src
            main.c     # SDL2 + OpenGL Entry
            render_car.c # New: Renders mesh cars instead of voxels
            input.c    # New: Handles Wheel/Controller inputs
    /server_go         # The Dedicated Vehicle Server
        /cmd
            main.go    # Entry Point
        /pkg
            /physics   # The 200Hz Vehicle Simulation (Drift/F1)
            /network   # Custom UDP Protocol (Not Bedrock/RakNet)

/tools
    /track_editor      # Tool to build drift tracks
    /blender_export    # Script to export cars to custom format

/assets
    /cars              # .obj models of vehicles
    /tracks            # Track collision data

🚀 The Migration: Moving Physics to SKATEBOARD
The Advanced Drivetrain (F1/Drift) code we wrote belongs here, in apps/server_go/pkg/physics. It does not need the heavy "Block/Chunk" logic of DragonsnShit.
Here is the Main Server Entry Point for SKATEBOARD (apps/server_go/cmd/main.go). It strips out all the Minecraft fluff and runs a pure 200Hz physics loop.
package main

import (
	"fmt"
	"time"
	"github.com/farthq/skateboard/pkg/physics"
)

const TickRate = 5 * time.Millisecond // 200Hz Physics

func main() {
	fmt.Println("🛹 SKATEBOARD SERVER: IGNITION")

	// 1. Initialize the World
	// Unlike DragonsnShit, we don't need Chunks. We just need a "Track".
	track := physics.LoadTrack("assets/tracks/touge_01.col")
	
	// 2. Spawn the Test Car (F1 Config)
	car := physics.NewCar(physics.NewF1Config())
	car.Pos = track.SpawnPoints[0]

	// 3. The High-Speed Loop
	ticker := time.NewTicker(TickRate)
	
	for range ticker.C {
		// A. Read Inputs (Mocked for now)
		// In reality: inputs := network.GetLatestInputs()
		
		// B. Physics Step (The Drift Math)
		car.Tick(0.005) // 5ms delta
		
		// C. Collision Check (Track Walls)
		track.ResolveCollisions(car)
		
		// D. Broadcast State (Network)
		// network.Broadcast(car.State())
		
		// Debug Output (Telemetry)
		if time.Now().UnixMilli() % 500 == 0 {
			fmt.Printf("RPM: %.0f | GEAR: %d | SPEED: %.1f km/h | DRIFT: %v\n", 
				car.Drive.RPM, car.Drive.Gear, car.Vel.Len()*3.6, car.Drifting)
		}
	}
}

🛠️ Next Step for SKATEBOARD
Since this is an RPG, we need a way to Save/Load Cars.
Do you want me to write the Garage Schema (JSON/SQL) so players can own multiple modified cars (e.g., one Drift build, one F1 Grip build) and swap them in the SKATEBOARD lobby?
