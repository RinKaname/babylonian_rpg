# AGENTS.md — RinKaname/babylonian_rpg

> Migrated from Google Jules memories for Google Antigravity.

## Workflow & Preferences

- Before making code changes, enter deep planning mode: ask clarifying questions to confirm assumptions and requirements (avoiding questions whose answers can be derived directly from the codebase). Create an execution plan only after requirements are clear; once approved, execute autonomously without asking for further confirmation unless blocked.

## Build, Run & Test

- The project's integration smoke tests can be executed by running the command python main.py --test.

## Architecture & Project Notes

- The main game loop in main.py handles interactive civic menus, seasonal character aging, and a generational inheritance system for continuing gameplay as an heir after character death.
- The game's macroeconomic simulation (including pop consumption, supply/demand pricing, and Standard of Living-based demographic growth/decline inspired by Victoria 3) is evaluated once per season via economics.py.
- In the Babylonian RPG, NPCs are implemented as static data structures without autonomous AI loops, functioning primarily as targets for player-driven interactions rather than active agents.
- The project is a Python-based historical life-simulation terminal RPG called 'Babylonian RPG', set in Ancient Mesopotamia.
