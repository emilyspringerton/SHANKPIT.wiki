This is the Convergence Specification. We are grafting the two systems together.
To make the Shankpit Magnum kill a Minecraft Zombie, and to make Minecraft Trees render in Shankpit, we need a translation layer. The Dragonfly fork (DragonsnShit) will act as the "Game Server," but it will speak a hybrid protocol.
Here are the docs for the Shankpit \leftrightarrow Bedrock Bridge.
📄 File: docs/specs/THE_BRIDGE_SPEC.md
THE BRIDGE: Shankpit on Bedrock
Server: DragonsnShit (Dragonfly Fork)
Client: Shankpit (C Engine)
Goal: Native FPS mechanics in a Voxel world.
1. The Weapon Logic (Server-Side)
Minecraft doesn't understand "Hitscan" natively. We must teach it.
File: server/system/ballistics.go (New File in Fork)
The Shankpit Client sends a UserCmd with buttons & BTN_ATTACK. The server must interpret this as a gunshot, not a block interaction.
The Magnum Algorithm:
 * Receive Input: Server gets UserCmd (Yaw: 45.0, Pitch: 10.0, Weapon: WPN_MAGNUM).
 * Calculate Vector: Convert Yaw/Pitch to a Direction Vector.
 * Raycast: Perform a world.RayTrace from the player's eye position.
   * Target: Entities (Zombies) & Blocks.
   * Range: 200 blocks (Magnum is long-range).
 * Collision:
   * If Zombie: Call entity.Hurt(50, damage.SourceProjectile). Play "CRIT" sound.
   * If Tree (Log): Play "Wood Chip" particle.
 * Feedback: Send a PACKET_IMPACT back to the client so the player sees the blood/wood spark.
2. The Rendering Pipeline (Client-Side)
Shankpit needs to know what a "Tree" looks like.
File: apps/lobby/src/render_voxel.c (New File)
We cannot send standard Bedrock chunks (too complex for now). We will send a Simplified Voxel Packet for the immediate area.
Protocol Extension (protocol.h):
#define PACKET_VOXEL_DATA 4

typedef struct {
    unsigned char type;       // PACKET_VOXEL_DATA
    int chunk_x;
    int chunk_z;
    unsigned short block_count;
    // Followed by raw array of { x, y, z, block_id }
    // block_id 17 = Oak Log
    // block_id 18 = Oak Leaves
} NetVoxelPacket;

Rendering Logic:
 * Parse: Read {x,y,z,id} from the packet.
 * Texture Map:
   * ID 17 \rightarrow Draw Cube with texture_log.png.
   * ID 18 \rightarrow Draw Cube with texture_leaves.png (Enable alpha cutout).
 * Draw: Use shim_glBegin(GL_QUADS) to push the geometry to the GPU.
🛠️ Implementation: Server Side (Go)
Here is the code to add to your Dragonfly Fork to handle the Magnum Raycast.
File: server/player/shank_handler.go
package player

import (
	"github.com/df-mc/dragonfly/server/block/cube"
	"github.com/df-mc/dragonfly/server/world"
	"github.com/go-gl/mathgl/mgl64"
	"math"
)

// HandleShankFire handles a weapon discharge from a Shankpit client
func (p *Player) HandleShankFire(yaw, pitch float64, weaponID int) {
	// 1. Calculate View Vector (Dragonfly uses mgl64)
	// Convert Yaw/Pitch to radians and flip for coordinate system match
	yRad := (yaw + 90) * (math.Pi / 180)
	pRad := pitch * (math.Pi / 180)
	
	dir := mgl64.Vec3{
		math.Cos(yRad) * math.Cos(pRad),
		math.Sin(pRad),
		math.Sin(yRad) * math.Cos(pRad),
	}

	// 2. Define Range based on Weapon
	dist := 100.0
	if weaponID == 1 { // WPN_MAGNUM
		dist = 200.0
	}

	// 3. RayTrace the World
	start := p.Position().Add(mgl64.Vec3{0, p.EyeHeight(), 0})
	end := start.Add(dir.Mul(dist))
	
	// Trace for entities and blocks
	res, found := p.World().RayTrace(start, end)
	if !found {
		return
	}

	// 4. Handle Impact
	pos := res.Position()
	
	// HIT ENTITY (The Zombie)
	if entityResult, ok := res.(world.EntityResult); ok {
		e := entityResult.Entity()
		// Deal 9 hearts of damage (Magnum is strong)
		if l, ok := e.(world.Living); ok {
			l.Hurt(18.0, world.DamageSource{Cause: world.CauseProjectile})
			p.SendSound("random.orb", pos) // "Hitmarker" sound
		}
	} else {
		// HIT BLOCK (The Tree)
		// Send particle packet to show bullet hole
		// p.World().AddParticle(pos, particle.BlockBreak{Block: blk})
	}
}

🛠️ Implementation: Client Side (C)
Here is the C code to render those Minecraft trees inside Shankpit.
File: apps/lobby/src/render_tree.c
#include "shim_gles.h"

// Simple Texture IDs (You need to load these in main.c)
#define TEX_LOG 4
#define TEX_LEAVES 5

void draw_minecraft_block(float x, float y, float z, int type) {
    // Bind Texture based on ID
    if (type == 17) glBindTexture(GL_TEXTURE_2D, TEX_LOG);
    else if (type == 18) glBindTexture(GL_TEXTURE_2D, TEX_LEAVES);
    else return; // Don't draw unknown blocks

    glPushMatrix();
    glTranslatef(x, y, z);
    
    // Draw 1x1x1 Cube
    shim_glBegin(GL_QUADS);
        // Front Face
        glTexCoord2f(0, 0); shim_glVertex3f(0, 0, 1);
        glTexCoord2f(1, 0); shim_glVertex3f(1, 0, 1);
        glTexCoord2f(1, 1); shim_glVertex3f(1, 1, 1);
        glTexCoord2f(0, 1); shim_glVertex3f(0, 1, 1);
        // ... (Add Back, Top, Bottom, Left, Right faces) ...
    shim_glEnd();
    
    glPopMatrix();
}

// Called every frame in main loop
void render_received_voxels(NetVoxelPacket* packet) {
    if (!packet) return;

    for (int i=0; i < packet->block_count; i++) {
        // Unpack data (assuming we packed it efficiently)
        // Draw the tree
        draw_minecraft_block(packet->blocks[i].x, packet->blocks[i].y, packet->blocks[i].z, packet->blocks[i].id);
    }
}

Next Action Item
You need to create the assets.
 * texture_log.png: Standard Minecraft Oak Log texture.
 * texture_leaves.png: Standard Oak Leaves.
Do you want me to write the NetVoxelPacket serializer for the Go server so it knows how to scan a chunk, find the trees, and send them to the C client?
