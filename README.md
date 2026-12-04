# KeyForge: play the bots

The front door for a KeyForge game that runs on a home PC: https://jazzweller.github.io/keyforge/

The game's own address changes each time it starts. `link.json` holds the current one, and the page sends visitors there
once it answers. The game's `start.ps1 -Public` updates `link.json` when it starts and clears it when it stops.
