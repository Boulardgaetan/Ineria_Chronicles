# General Game Operation

## 1. Application Startup

When the `run` script is executed, the following operations take place:

1. The application's general configuration files are loaded from the `config/` directory. Their integrity and the validity of their values are checked. If a configuration is invalid or corrupted, a warning is displayed to the user, and only the affected values or data are restored to their default values.

   Default configurations are stored in `config/default/`, versioned with the project and accompanied by SHA-256 fingerprints to verify their integrity.

2. The `LanguageManager` is initialized to load the text corresponding to the selected language. A fallback language is provided to ensure that necessary messages can always be displayed, particularly in the event of a configuration error.

3. The startup menu, game selection menu and settings menu are built using the loaded configurations and the text provided by the `LanguageManager`.

4. By default, menu navigation relies on the arrow keys and the Space key.

5. Other user inputs are captured only when the user requests a key binding change. The system then temporarily switches to input capture mode. The user must be able to cancel this operation.

Pygame event retrieval and processing remain active at all times, particularly to allow the application to be closed regardless of the currently displayed interface.

## 2. Save Organization

Game data is stored in the `parties/` directory.

The files required to initialize a new game are grouped in `parties/default/`. They are versioned with the project and accompanied by SHA-256 fingerprints to verify their integrity.

Each game has its own directory, named according to the `slot_{id}` convention, where `id` corresponds to the index of the selected save slot, starting at 1.

Example:

```text
parties/
├── default/
│   ├── ...
│
├── slot_1/
│   ├── ...
│   └── last_valid_save/
│       └── ...
│
└── slot_2/
    ├── ...
    └── last_valid_save/
        └── ...
```

The files directly located in `slot_{id}/` constitute the main save for the corresponding slot.

The `last_valid_save/` directory contains a copy of the most recent generation of the main save whose integrity and consistency have been verified. It is used exclusively as a backup in the event that the main save becomes corrupted.

### Save Writing

Game progress is saved exclusively at meditation points. Each save operation generates a new consistent set of files representing the state of the game at the time of meditation.

The writing process follows these principles:

1. The consistent state of the game is retrieved to create a new save generation.
2. The existing main save is checked. If it is valid, it is copied to `last_valid_save/`, replacing the previous backup.
3. The new files are written to a temporary location without directly modifying the existing main save.
4. Their integrity and consistency are verified, particularly through their SHA-256 fingerprints.
5. Once the new generation has been validated, it replaces the main save.

Each save generation has a shared generation date and time, recorded in the headers of its files. A save format version is also stored to allow the format to evolve alongside future game updates.

This organization is intended to preserve the most recent valid main save in the event of an interruption during a write operation.

## 3. Starting a Game

When a game with index `id` is selected, the following operations take place:

1. The files corresponding to the selected game are retrieved and their integrity is checked.
   - If the slot does not exist yet, it is created and initialized using the files located in `parties/default/`.
   - If the save files are corrupted, meaning that their state is inconsistent or their SHA-256 fingerprint is invalid, the most recent valid save is searched for in `parties/slot_{id}/last_valid_save/`. If one exists and is valid, it is restored to the game's directory.
   - If no valid save is available, the user is notified. No existing data is overwritten without their consent.

2. Once the checks have been completed, a new `GameSession` instance is created to represent the active game. It groups together the systems, objects, managers and states specific to that game.

3. The interfaces required for a game session are instantiated:
   - The in-game menu, whose composition will be detailed later.
   - The pause menu.
   - The player's interfaces: map, inventory and memories/cutscenes.

4. The world is loaded based on the saved state. This includes the map, the player, monsters, NPCs and gameplay interface elements (HUD and hearts).

5. The game loop starts.

## 4. Game Loop

The following operations are performed during each iteration of the game loop:

### a) User Input Handling

Pygame events are retrieved and processed, and user inputs are translated into game actions.

Discrete inputs, such as pressing the jump key, are retained until they have been processed by the simulation.

If the player chooses to open the pause menu or one of the player interfaces (map, inventory, memories or cutscenes), the world simulation is suspended. Steps b) and c) are then skipped.

### b) Physics and Simulation Updates

Physics is applied to the entities present in the current map.

The simulation runs at a fixed timestep of 1/60 of a second using a time accumulator. A single rendering iteration can therefore correspond to zero, one or several simulation steps.

Physics, artificial intelligence, interactions and damage-related mechanisms are updated at this fixed timestep.

Forces and movement are primarily considered along the vertical axis (Y). Horizontal movement (X) is directly determined by horizontal velocity, except in knockback situations, which follow specific rules.

The accumulator is capped to prevent excessive simulation catch-up after a significant slowdown.

### c) Damage Application

Received damage is applied to the affected entities during simulation updates.

Associated mechanisms, particularly invulnerability periods, are also managed at a fixed timestep.

This step is only performed while the world simulation is active.

### d) Rendering

The map, entities and interface elements are rendered.

Rendering continues even when the world simulation is suspended, allowing interfaces to be displayed and updated.

### e) Sound Effects

The necessary sound effects are triggered according to the events that occurred during gameplay.

### f) Music Management

If music is currently playing, it continues until an event causes it to stop or be replaced.

The game loop then continues.

## 5. What Happens When the Player Leaves the Game?

When a player decides to leave their game and return to the startup menu, they are asked to confirm their choice and warned that all progress made since the last meditation will be lost.

No automatic save is performed on this occasion. Progress can only be saved at meditation points.

If the player confirms their choice, the game session is stopped and its resources are released.

The return-to-menu process follows these steps:

1. **Stopping the simulation:** World updates are suspended to prevent the game state from changing further while the session is being closed.
2. **Stopping the systems:** The `GameManager` coordinates the shutdown of the systems belonging to the game session, respecting any dependencies between them.
3. **Destroying objects:** Objects specific to the session are destroyed, including the player, enemies, NPCs, loaded rooms and interfaces associated with the game.
4. **Releasing resources:** Resources used exclusively by the session are released. Temporary `EventBus` subscriptions are also cleaned up. The use of weak references makes it easier to release subscribed objects that are no longer referenced.
5. **Destroying the session:** The `GameSession` instance, along with its associated managers and temporary states, is discarded. Starting a new game will require creating a new instance.
6. **Returning to the startup menu:** Once the session has been fully shut down, the `Application` reactivates the startup menu.

Global application resources and services, such as language management and general configurations, are preserved and are not destroyed during this operation.

Fully closing the application follows a similar process, except that it also involves stopping global services and releasing their resources.

## 6. Player Death and Return to the Meditation Point

When the player's health reaches zero:

1. The player is returned to the last meditation point they used.
2. Their health is reset according to the respawn rules.
3. Ordinary enemies respawn in the relevant rooms, according to the game's respawn rules.
4. Bosses and special combat rooms follow specific rules and are not automatically reset.
5. The session state is preserved, except for elements explicitly affected by the death and respawn rules. Temporary states are reset to return the player and the world to a consistent state after death.

Player death does not trigger a new save. The most recent persistent save remains the one created at the previous meditation point.

## 7. Room Management and State Persistence

The world consists of independent rooms connected to one another. Each room change counts as a transition.

Room states are preserved in memory throughout a game session. Leaving a room therefore does not automatically reset its contents when the player returns.

This state may include the status of enemies, collected items, completed interactions and progression elements specific to the room.

The persistence of this information beyond the current session depends on the most recent save performed at a meditation point.

### Enemy Respawning

The respawning of ordinary enemies depends on several parameters:

- A number of room transitions that must occur before they can respawn, defined in the game's general configuration.
- Certain enemy categories, particularly bosses, do not follow this rule.
- Certain special combat rooms may also be excluded from this mechanism.
- Meditation does not trigger enemy respawning.

Some rooms can be permanently cleared. In this case, once all relevant enemies have been defeated, respawning is disabled for that room.

This state must be preserved when changing rooms and recorded during meditation.

## 8. General Combat System Principles

The combat system is primarily based on melee encounters, following an approach similar to that of Hollow Knight.

The player also has access to ranged attacks, particularly shurikens.

Shurikens have a cooldown of a few seconds, initially estimated at between two and three seconds. No resource gauge system is planned initially.

Details concerning damage, enemy behaviour, abilities and balancing will be progressively defined throughout development.

## 9. Potion and Healing System

The player has access to healing potions directly from the HUD.

- Each potion restores one heart.
- Using a potion triggers a ten-second cooldown.
- Potions can be obtained by picking up items in the world or crafted using materials collected from enemies.
- Crafting is available at meditation points and through a specialized NPC located in the hub.
- This NPC can unlock new recipes as the player progresses.

Meditation also fully restores the player's health.
