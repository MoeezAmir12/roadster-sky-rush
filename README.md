# Roadster Sky Rush

Build speed on the ramp, launch an electric hypercar into the sky, and fly it over four busy city highways.

**[Play it free on moeexgames.com](https://moeexgames.com/games/roadster-sky-rush/)** · no install, no account · [watch the trailer](media/trailer.mp4)

![Roadster Sky Rush](images/roadster-sky-rush.jpg)

> This is a showcase. The source code is in a private repository.

| Launch | Fly |
|---|---|
| ![Launching off the ramp](images/launch.jpg) | ![Flying over traffic](images/flying.jpg) |
| **Neon Night** | **Harbor Bridge** |
| ![Neon Night](images/neon-night.jpg) | ![Harbor Bridge](images/harbor-bridge.jpg) |
| **Storm Freeway** | **Racester mode** |
| ![Storm Freeway](images/storm-freeway.jpg) | ![Racester mode](images/racester.jpg) |

## The game

- Four highways: Downtown Dusk, Neon Night, Harbor Bridge and Storm Freeway, where a police pack hunts you through the rain.
- Fly low over the cars or high over the trucks, dodge gantries and overpasses, and barrel roll for points. When the fly meter runs dry you glide back to the road, and fly coins lift you off again.
- Surf the roof of a truck, or grab a rocket coin and leave everything behind for a few seconds.
- Racester mode: race rival roadsters and knock them out of the race.

## How it is built

- **three.js and TypeScript**, bundled with Vite, with post-processing.
- **A scripted art pipeline:** Blender scripts model the traffic, city, bridge, roadworks and coins, and build three levels of detail for the car. The build compresses everything with meshopt and KTX2, so the game stays fast on a phone.
- **All sound is synthesised in code:** the motor, thrusters, siren and one music loop per level. There are no audio files.
- **Automated playtests** in a real browser: take-off, damage, revive, finish, and the police chase.
- **Android build** with Capacitor, from the same code.

## Credits

Design and development: Moeez Amir ([@moeex.creates](https://www.instagram.com/moeex.creates/)).

- "Car Concept" by Eric Chadwick / Darmstadt Graphics Group GmbH, based on "FREE Concept Car 004" by Unity Fan (CC0). [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modified for the game.
- "Traffic Cone" by hinndia, with "Asphalt 02" textures by Rob Tuytel (Poly Haven, CC0). [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Skies by Greg Zaal and Jarod Guest, [Poly Haven](https://polyhaven.com), CC0.
- Barlow fonts by Jeremy Tribby, SIL Open Font License 1.1.

Copyright (c) 2026 Moeez Amir. All rights reserved.
