This document describes the data formats used in the original Vangers game. We should be able to extract the levels, meshes, and sprites from it. Note: the data is *not* distributed freely. Please buy the game on [GoG](https://www.gog.com/game/vangers) or [Steam](http://store.steampowered.com/app/264080/) to work with it.
```rust
struct LevelConfig {
    width: Power,
    height: Power,
    geo: Power,
    section: Power,
}
```

### VPR
This file contains information about the flood levels.
```rust
let flood_size = 1 << (level.height - level.section);
let net_size = 1 << (level.width + level.height - 2 * level.geo);
```

| Type | Description |
| ---- | ----------- |
| `[u32; 2]` | ? |
| `[u32; 1+4+4]` | ? |
| `[u16; net_size]` | ? |
| `[u32; 2*level.geo]` | ? |
| `[u32; 2*level.geo*flood_size]` | ? |
| `[u32; flood_size]` | flood level per vertical line |

### VMC
This file contains the level geometry.
Each texel has 2 associated values:
  - altitude (float): how high the texel is above the ground level
  - meta (uint): encoding shadow/double-level flags and the terrain type

| Type | Description |
| ---- | ----------- |
| `[i32; 1<<level.height]` | compressed lines offsets |
| `[i16; 1<<level.height]` | compressed lines sizes |
| `[i32; 0x200]` | Huffman tree for the altitude stream |
| `[i32; 0x200]` | Huffman tree for the meta stream |
| `blob` | Compressed binary blob accessed using the offsets/sizes given per height line. Each line decompresses 0x800 altitudes first, and then 0x800 meta markers. |

The altitudes go in pairs. For even `i`, if `Mask[i] & DOUBLE_LEVEL != 0`, then `Altitude[i]` is the low level altitude for both `i` and `i+1` texels, and `Altitude[i+1]` is the high level altitude shared for both texels. Otherwise, altitudes for `i` and `i+1` are independent.

Meta format:
  - bits 0-1: delta mask (?)
  - bit 2: object shadow flag (?)
  - bits 3-5: terrain type
  - bit 6: double level flag
  - bit 7: shadow flag

### PAL
This file contains the color palette for a level. Note: main worlds use multiple palettes depending on the bunch, so the level's associated palette only makes sense for the offshore worlds.

| Type | Description |
| ---- | ----------- |
| `[[u8; 3]; 0x100]` | RGB components of 256 palette colors |
