This document describes the model data formats used in the original Vangers game. Note: the data is *not* distributed freely. Please buy the game on [GoG](https://www.gog.com/game/vangers) or [Steam](http://store.steampowered.com/app/264080/) to work with it.

### C3D

This is a basic 3D mesh format.

### M3D

The vehicles ("mechoes") format, containing multiple meshes (for the body and wheels) as well as some meta-data.

| Type | Description |
| ---- | ----------- |
| C3D | body model |
| `[u32; 3]` | body bounds (X,Y,Z) (what units?) |
| `u32` | body maximum radius (units?) |
| `u32` | number of wheels (`num_wheels`) |
| `u32` | number of debris (`num_debris`) |
| `(u32, u32)` | body color offset and shift |
| `[Wheel, num_wheels]` | wheels |
| `[Debris, num_debris]` | debris |
| C3Dvar | bound? |
| `bool`? | has attached slots (`has_slots`) |
| `Option<[Slot; MAX_SLOTS]>` | slots data, where `MAX_SLOTS = 3`; provided if `has_slots == true` |

Wheel format:

| Type | Description |
| ---- | ----------- |
| `u32` | steering? |
| `[f64; 3]` | ? |
| `u32` | width? |
| `u32` | radius? |
| `u32` | bound index? |
| `Option<C3D>` | wheel model, only provided if steering != 0 |

Debris format:

| Type | Description |
| ---- | ----------- |
| C3D | debris model |
| C3Dvar | debris bound? |

Slot format:

| Type | Description |
| ---- | ----------- |
| `[u32; 3]` | R? |
| C3Dvar | debris bound? |
| `u32` | location angle |

### A3D

Animated 3D model.

| Type | Description |
| ---- | ----------- |
| `u32` | model count (`num_models`) |
| `[u32; 3]` | body bounds (X,Y,Z) (what units?) |
| `u32` | body maximum radius (units?) |
| `(u32, u32)` | body color offset and shift |
| `[C3D; num_models]` | models |