The hard pivot is acknowledged. Since Dragonfly is MIT licensed, you are legally clear to hard fork it, modify it, or rewrite it in C without any proprietary blockers. You do not need to rewrite it solely for licensing reasons.
Here is the Package Documentation for your fork, DragonsnShit RPG, tailored for the Bedrock Server networking transition.
🐉 DragonsnShit RPG: Chunk Package Docs
Origin: Hard Fork of df-mc/dragonfly/server/world/chunk
Target: Bedrock Server Protocol (Native Networking)
License: MIT (Inherited from Dragonfly)
Overview
The chunk package implements the core storage unit of the DragonsnShit world. Unlike standard Minecraft implementations that might rely on 16x16x16 sections, this implementation optimizes for Bedrock's verticality and SubChunk architecture.
> ⚠️ Implementation Note: This package is not thread-safe. If you are multithreading your chunk generation or networking (which you likely are for the Bedrock networking switch), you must implement mutex locking at the World or Chunk manager level before accessing these methods.
> 
The Chunk Structure
A Chunk represents a 16x16x256 column of the world. It is the primary unit of data sent over the network to Bedrock clients.
type Chunk struct {
    // Hidden fields: r (Range), air (RuntimeID), sub ([]*SubChunk), biomes, etc.
}

Key Components
 * SubChunks: The world is divided vertically into SubChunk units. This allows the server to send only non-empty sections to the client, saving bandwidth during the LevelChunkPacket serialization.
 * Paletted Storage: Blocks and Biomes are stored using palettes to compress memory usage.
 * Height Map: Automatically recalculated when blocks change to support lighting and precipitation logic.
API Reference
Initialization
func New(air uint32, r cube.Range) *Chunk
Creates a new, empty chunk.
 * air: The runtime ID of the air block (essential for Bedrock's block palette synchronization).
 * r: The vertical range of the world (e.g., -64 to 320 for 1.18+ generation).
Block Manipulation
These methods are the bread and butter of your world generation and gameplay logic.
func (c *Chunk) SetBlock(x uint8, y int16, z uint8, layer uint8, block uint32)
Sets a block at specific coordinates.
 * layer: 0 for normal blocks, 1 for waterlogging/liquids.
 * Side Effect: Toggles recalculateHeightMap = true.
 * Optimization: If you set a block to air in a subchunk that doesn't exist yet, it essentially does nothing (returns early), saving memory.
func (c *Chunk) Block(x uint8, y int16, z uint8, layer uint8) uint32
Retrieves the Runtime ID of a block.
 * Returns: The air runtime ID if the subchunk is empty or missing.
Lighting Engine
Lighting in Dragonfly is handled per-chunk. If you are rewriting the networking for Bedrock, ensure these values are populated before serialization.
func (c *Chunk) Light(x uint8, y int16, z uint8) uint8
Returns the effective light level (MAX of SkyLight and BlockLight).
 * Useful for mob spawning logic and crop growth.
func (c *Chunk) SkyLight(x uint8, y int16, z uint8) uint8
Returns raw skylight data. Used for day/night cycle rendering calculations.
Height Maps & Optimization
func (c *Chunk) HeightMap() HeightMap
Returns the 256-value height map (16x16).
 * Auto-Recalculation: Checks recalculateHeightMap. If true, it scans from the top-down (HighestLightBlocker) to rebuild the map before returning it.
func (c *Chunk) Compact()
Crucial for Networking: Call this before serializing the chunk to send to the client.
 * It trims unused SubChunks.
 * It compacts the internal palettes of remaining SubChunks.
 * Use this to minimize the packet size for your custom Bedrock networking implementation.
"Shanks It" Implementation Guide (Bedrock Networking)
If you are switching the networking stack to interact directly with Bedrock clients (RakNet implementation), pay attention to Runtime IDs.
 * Air Runtime ID: The New() function requires the correct air ID. If this doesn't match the client's palette (defined in StartGamePacket), clients will crash or see "Update" blocks.
 * SubChunk Serialization: When you write the custom packet encoder, iterate c.sub and skip nil entries. Bedrock expects a continuous stream of subchunks or a bitmask indicating which are present.
 * Biome Storage: The biomes field uses PalettedStorage. You will need to encode this into the 3D biome format expected by modern Bedrock clients (since 1.18).
Here is a video explaining the underlying network protocol you are targeting:
Bedrock Protocol: How chunks are sent
This video covers the packet structure for chunks in Bedrock, which is critical if you are manually handling the networking layer.
