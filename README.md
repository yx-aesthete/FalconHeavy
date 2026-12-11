# Falcon Heavy

A small lunar-lander style game in Processing: steer a rocket through a star field and land it softly on the pad.

Made for the Image Synthesis course at UPV Valencia, 2020 (Erasmus semester).

Video demo: [youtu.be/FVJjnhOCeAU](https://youtu.be/FVJjnhOCeAU)

## What it does

- The rocket spawns at a random spot near the top of a 1920×1080 screen.
- Gravity pulls it down; the arrow keys fire the main engine (up) and the side thrusters (left, right).
- Land on the pad in the middle of the screen with a low vertical speed: the console prints `OK` and a new round starts.
- Touch the ground outside the pad, land too fast or leave the screen: `BOOM`, and the rocket respawns.
- Click the mouse to reset the round.

## How it works

- Frame-time based physics: each frame measures the time since the last one (`millis()`) and updates velocity and position with it, so motion does not depend on frame rate.
- Separate horizontal and vertical velocity; gravity is added to the vertical one every frame, thrust subtracts from it.
- A landing check compares position, pad bounds and vertical speed against a tolerance (`hardLandingTolerance`).
- The background is a 2000-star warp field (`Star.pde`), adapted from a Processing starfield tutorial.

## Tech stack

Processing (Java mode), no libraries.

## Run it locally

1. Install [Processing](https://processing.org/download).
2. Clone the repo; the folder name `FalconHeavy` must match the main sketch file.
3. Open `FalconHeavy/FalconHeavy.pde` in Processing (it loads `Star.pde` from the same folder) and press Run.

Or from the command line with `processing-java`:

```bash
processing-java --sketch="$(pwd)/FalconHeavy" --run
```

## Project structure

```
FalconHeavy.pde   game loop, rocket, landing pad, physics, keyboard input
Star.pde          star field background
```

## Status

Archived student project, not maintained.

---

More of my work: [madejski.ai](https://madejski.ai)
