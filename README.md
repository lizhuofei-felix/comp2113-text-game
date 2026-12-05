# Shelter Seconds

Shelter Seconds is a single-player, terminal-based survival game built in C++ for HKU COMP2113. You, Emma, and Noah take shelter after a disaster. Keep at least one survivor alive through the target day.

[Gameplay demo](https://drive.google.com/file/d/1eEQ0hlKQH1g_NqAJ0Q2wi6Lo4T0Smea3/view?usp=sharing)

## Gameplay

Start by moving between locations and scavenging for food, water, medicine, and tools. Each move or search spends one action. After entering the shelter, the survivors use food and water each day. Use medicine to heal them, respond to random events, and decide whether to send someone outside for supplies.

| Difficulty | Opening actions | Days to survive |
| --- | ---: | ---: |
| Easy | 8 | 10 |
| Normal | 6 | 14 |
| Hard | 5 | 20 |

Difficulty also changes starting supplies, daily resource use, and the risks from events and exploration.

## Build and run

Use GNU Make, a C++11 compiler available as `g++`, and a UTF-8 terminal with ANSI escape support. The course targeted Linux terminals. The commands below were verified on Apple silicon macOS with GNU Make and Apple Clang. The game uses the C++ standard library.

Run these commands from the repository root.

```sh
make
./shelter_seconds
```

`make -B` rebuilds the executable. The existing `make clean` rule deletes all `.txt` files in the repository root, including save files.

## Controls

Enter the displayed number and press Enter. When the game asks you to continue, press Enter again.

| Screen | Options |
| --- | --- |
| Main menu | `1` new game, `2` load, `3` quit |
| Difficulty | `1` Easy, `2` Normal, `3` Hard |
| Opening scavenging | `1` search here, `2` move and choose a destination, `3` enter the shelter |
| Shelter menu | `1` advance the day, `2` save, `3` return to the main menu |
| Exploration | `1` explore and choose a survivor, `0` skip |
| Save or load | `1`–`5` select a slot, `0` cancel |

Medicine and event choices appear when available.

## Save files

Saving is manual and available from the shelter menu at the start of a day. The game writes five local plain-text slots, `save_1.txt` through `save_5.txt`, in the directory where you launch it. You can name a slot. Saving to an occupied slot overwrites it immediately. Choose **Load Saved Games** from the main menu in the same directory to resume the saved day.

## Project structure

| File | Responsibility |
| --- | --- |
| `main.cpp` | Seeds the random number generator, initializes events, and starts the game. |
| `config.cpp` | Sets starting resources, survival targets, and event chances for each difficulty. |
| `config.h` | Declares the difficulty configuration and selection functions. |
| `event.cpp` | Implements weighted shelter events, their effects, and tool-based responses. |
| `event.h` | Declares the event record and event entry points. |
| `exploration.cpp` | Selects an explorer and handles outcomes and cooldowns. |
| `exploration.h` | Declares the shelter-phase exploration entry point. |
| `game.cpp` | Runs the menus and daily loop, initializes game state, and prints the final summary. |
| `game.h` | Defines survivors, inventory, and game state, and declares the game loop API. |
| `player.cpp` | Applies resource consumption, hunger, thirst, health changes, and medicine. |
| `player.h` | Declares survivor status, supplies, and medicine operations. |
| `save.cpp` | Lists slots and reads and writes their plain-text state. |
| `save.h` | Declares save, load, and slot-listing operations. |
| `scavenging.cpp` | Runs the opening phase, including location selection, the action budget, and loot. |
| `scavenging.h` | Declares the opening scavenging entry point. |
| `makefile` | Builds the executable and provides the cleanup target. |
| `Requirements.pdf` | Contains the original course project brief. |

## Team

Shelter Seconds is a six-person group project for HKU COMP2113. Git records contributions under these author names, including aliases.

- Chen Yilin
- Eugenia Wang
- Felix
- Felix-Li-0306
- Gu Xiangyi
- Li Zhuofei Felix
- lisasa10
- Meditator Wayne

## Status

This repository contains the course project. Play requires an interactive terminal. The plain-text saves use a fixed field order and have no format version.
