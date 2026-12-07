# RunRun — Gameplay Scripts

<!-- TODO: add a short gameplay GIF (e.g. a "media" folder in this repo) -->
![RunRun gameplay](media/runrun.gif)

**How long can you outrun the police?** Drive around a tiny planet while a police car chases you. One hit and the run is over — your score is the time you survive.

This repository contains the **C# scripts** I wrote for RunRun, a mobile game made in Unity as a team school project. I was responsible for all of the programming.

▶ **Play it on itch.io:** https://aliencrimelord.itch.io/runrun
🌐 **Portfolio:** https://jossazuy.github.io

---

## What I built

### Driving on a planet — [`CarController_CurvedTerrain.cs`](Scripts/Player/CarController_CurvedTerrain.cs)
There is no global "down" on a planet, so the car can't rely on Unity's gravity or a flat ground plane.

- Every physics step, a raycast finds the surface below the car and its normal becomes the car's local "up" (smoothed, so the mesh edges can't be felt).
- Movement, steering and speed limit are all calculated on the plane tangent to the surface, and the car is snapped to the terrain.
- Tire grip: the sideways part of the velocity is damped while the forward part is kept, so the car drifts a little but doesn't slide like ice.
- **Auto-move mode for mobile:** the car always accelerates and the player only steers.

### Police chase AI — [`EnemyCarNavMesh.cs`](Scripts/Enemy/EnemyCarNavMesh.cs)
- The `NavMeshAgent` only plans the path; the script drives the car itself (steering, acceleration and braking), aligned to the curved surface like the player.
- It aims at a point **orbiting the player**, so several police cars surround the target instead of stacking behind it.
- **Turning-radius speed limit:** a fast car can't turn into a close target and ends up circling it. The AI caps its speed with `v = ω · d / (2 · sin θ)` so it can always reach the player.
- Perlin noise on the steering makes it feel less robotic.

### Camera and feel
- [`CameraFollow_Planet.cs`](Scripts/Camera/CameraFollow_Planet.cs): follow camera that uses the car's local "up", so it keeps working anywhere on the planet, and avoids clipping through obstacles.
- [`CarAudioManager.cs`](Scripts/Player/CarAudioManager.cs): engine pitch follows the speed, plus brake and skid sounds driven by the physics.
- Police sirens with alternating lights; only the closest car plays its siren so the sound doesn't stack.

### Game loop and mobile UI
- Survival timer with garbage-free text updates, best time saved with PlayerPrefs, game over screen.
- Pause system with audio ducking (keyboard on PC, on-screen button on mobile), tutorial panel with fades.
- Data-driven UI states: each screen is a group of objects to show/hide, configured in the Inspector.
- Animated main menu: endless ground with wheels rolling at a physically correct speed.

---

## Prototypes and original design

The original design of RunRun was a **round-based arena game** with combat and power-ups. These systems are not active in the current build, but they are included in [`Scripts/Prototypes`](Scripts/Prototypes):

| Folder | What it does |
|---|---|
| `RoundsAndCredits/` | Rounds with enemy waves and bosses; enemies drop credits (with a magnet effect) that fill a progress bar to finish the round |
| `PowerUps/` | Random choice of 3 power-ups between rounds: extra life, health recovery, ramming, double-tap shield, mines |
| `Combat/` | Auto-aim shooting at the nearest enemy with accelerating homing projectiles; enemy health with delayed destruction for death feedback |
| `Rockets/` | Rockets falling on the planet with ground warnings, player-leading aim, difficulty ramp and area damage with distance falloff |
| `ArenaCar/` | Original flat-arena car controller that bounces off the NavMesh edges |

---

## Repository structure

```
Scripts/
├── Player/          # Planet car controller, player death, car audio
├── Camera/          # Planet follow camera, zoom feedback
├── Enemy/           # Police chase AI, sirens
├── Managers/        # Game flow, pause, UI states, best time storage
├── UI/              # Timer, best time, game over time, pause button, tutorial, fades
├── MainMenu/        # Animated menu background and wheels
└── Prototypes/      # Original design systems (see above)
```

Every script starts with a short comment explaining what it does and how to set it up.

---

## Notes

- **This is not the full Unity project.** Art, audio and third-party assets are not included. The scripts are shared to show the code; they won't run on their own.
- Some scripts use the [Feel](https://feel.moremountains.com/) plugin (`MMFeedbacks`, `MMProgressBar`, `MMFader`) for game feel and UI effects.
- Built for mobile resolutions; a Google Play release is planned.

## Tech

Unity · C# · Mobile · Physics · AI Navigation (NavMesh)

## Author

**José Cruz** — Gameplay Programmer
[Portfolio](https://jossazuy.github.io) · [itch.io](https://aliencrimelord.itch.io/) · [GitHub](https://github.com/jossAzuy)
