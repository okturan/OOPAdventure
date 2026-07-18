# Simple Adventure Game

> **Status:** completed object-oriented Java learning project. This is a console RPG exercise, not a maintained game or distributable package.

Choose a character, explore safe and combat locations, buy equipment, collect location rewards, and clear every combat area to win. The repository's useful proof is its class decomposition: game flow, player interaction, locations, enemies, equipment, and rewards are modeled separately instead of placed in one procedural file.

## What it demonstrates

- Character and enemy hierarchies with specialized stats.
- Factory-based creation of characters and items.
- Safe-location and combat-location abstractions.
- Inventory, weapons, armor, drops, shopping, and healing.
- A central game loop with explicit win and defeat conditions.

## Run it

Requires a JDK:

```bash
mkdir -p out
find . -name '*.java' -print0 | xargs -0 javac -d out
java -cp out Main
```

## Structure

```text
characters/  playable archetypes and character factory
enemies/     combat opponents
game/        initialization, navigation, and win-state loop
items/       inventory, drops, armor, and weapons
locations/   safe and combat locations
players/     player state and console interaction
Main.java    entry point
```

The game is intentionally local and in-memory. There is no save system, network service, hosted demo, release stream, or package publication, and none is implied by this learning archive.
