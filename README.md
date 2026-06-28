# machin-game-demo-player

A **first-person 3D playground** in machin: walk on platforms, jump between them, push objects around. Toggle between **walk mode** (gravity + ground collision + platform stepping) and **fly mode** (free camera) with F.

Part of [**awesome-machin**](https://github.com/javimosch/awesome-machin).

```
      ___        machin — player
   __|   |__     First-person walk + jump + push
  | ●  ●  |     Walk on platforms · push objects
  |   ■   |     F toggle walk/fly · SPACE jump
  |________|
```

## Why it exists

The demo series has had fly cameras since the planet demo, but never a **walking character** — someone on the ground with gravity, collision, and physical interaction with the world. This is the missing layer between "demo" and "game": the player controller that every interactive 3D experience inherits.

| what | why |
|---|---|
| **First-person controller** | WASD moves relative to camera look direction (yaw only, horizontal). Mouse controls yaw/pitch. Gravity + ground collision + jump. Acceleration/deceleration for smooth movement. |
| **Platform stepping** | Four platforms at various heights. The player stands on them by detecting XZ bounds and snapping `foot_y = platform_top`. Walk between them, jump up. |
| **Object pushing** | Five colored spheres scattered around. Sphere-sphere collision pushes objects away from the player and the player back. Objects have their own gravity + ground physics. |
| **Walk/Fly toggle** | Press F to switch between walking and free-fly camera. Flymode unlocks the full 6DOF camera (WASD + Q/E up/down) to inspect the scene from any angle. |
| **Smooth acceleration** | Horizontal velocity interpolates toward the input direction with `12·dt` acceleration factor, then decays via friction when no input. No instant stop/start. |

## Build

```bash
./build.sh                        # → ./machin-game-demo-player
./machin-game-demo-player
```

Needs `machin` **v0.48.0+**, a C compiler, **raylib**, and a display.

## Controls

### Walk mode
| key | action |
|---|---|
| WASD | walk forward/back, strafe left/right (relative to camera) |
| Mouse | look around |
| SPACE | jump |
| Shift | sprint |
| F | toggle fly mode |
| Esc | quit |

### Fly mode
| key | action |
|---|---|
| WASD + Mouse | free camera (same as solar/physics) |
| Q / E | fly up / down |
| Shift | boost speed |
| F | toggle walk mode |
| Esc | quit |

## Scene

- **Ground**: 30×30 grid at y=0.
- **4 platforms**: stepping stones at heights 0.5, 1.5, 2.5, and 0.25, each a different colour.
- **5 pushable objects**: coloured spheres with gravity and ground collision. Walk into them to push them around. They can fall off platforms and roll on the ground.

## How it works

### Movement (walk mode)

```
// Horizontal direction from yaw (keyboard relative to look)
mx = sin(yaw) * W_key + cos(yaw) * D_key - ...
// Normalize to speed
mx, mz = normalize(h) * WALK_SPEED
// Smooth acceleration toward target
pvx += (mx - pvx) * clamp(accel * dt)
pvz += (mz - pvz) * clamp(accel * dt)
```

### Platform collision

For each platform: if the player's foot XZ is within the platform's bounds AND the foot Y is just above the platform top, snap `foot_y = top + EYE_HEIGHT` and set `grounded = 1`.

### Object physics

Each `PushObj` has position, velocity, and radius. Gravity pulls it down; ground collision stops it at `y = radius` with friction. Player-object collision pushes the object along the collision normal and pushes the player back.

## License

MIT
