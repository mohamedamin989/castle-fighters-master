# Castle War

C++ two-player castle battle game built with the CMU Graphics Library, designed around data-structure-driven game logic and real-time simulation.

## Overview

This project simulates a two-player castle war scenario where each side controls a castle and a group of fighters. The objective is to reduce the opponent castle health to zero.

## Key contributions

- Developed and programmed a two-player castle war game with two castles and ten fighters per player.
- Implemented battle logic and gameplay flow using C++ and CMU Graphics Library.
- Used core data structures (linked lists, stacks, and queues) to represent and manage castles, enemies, and battle events.
- Built input/output simulation flow using scenario files for reproducible testing.

## Tech stack

- C++
- CMU Graphics Library
- Data structures: linked lists, stacks, queues

## Repository contents

- `Battle.cpp` / `Battle.h`: Core battle simulation logic and coordination.
- `Castle/`: Castle-related logic and behavior.
- `Enemies/`: Enemy/fighter definitions and behavior.
- `DS/`: Data structure implementations used by the simulation.
- `GUI/`: Rendering and user interface utilities.
- `CMUgraphicsLib/`: Graphics and multimedia support library.
- `Images/`: Game asset files.
- `Demo_Main.cpp`: Main entry point for running the game simulation.
- `input*.txt` and `output*.txt`: Sample test scenarios and outputs.

## Build and run

This project includes Visual Studio project files:

- `CastleDSProject.sln`
- `CastleDSProject.vcxproj`

Open the solution in Visual Studio, choose a build configuration, then run.

## Notes

- Audio files (`*.wav`) and assets are included as part of the original game experience.
- Build/user-specific artifacts are excluded using `.gitignore`.
