# Dungeon Stacker Design Document
### By Carlos Borrego Fajardo, José Carmona Rodríguez, Gonzalo Casas Rey, Rubén Gómez Bellido and Eduardo Pacheco Soto for Game Off 2026

## Introduction
### Game Overview
Dungeon Stacker is a game that combines a tile placement puzzle with dungeon crawler exploration, allowing the player to place tiles to build their own dungeon.

### Inspiration
Using the Game Off theme (**SHIFT**) as a basis, we started with the idea of switching between two completely different game mechanics; the first being Tetris, alongside dungeon games such as The Legend of Zelda or The Binding of Isaac. We have created an interesting blend where we use a Tetris board to allow the player to generate their own explorable dungeon.
  <div align="center">
    <table>
    <tr>
      <td>Tetris</td>
      <td>The Legend of Zelda</td>
      <td>The Binding of Isaac</td>
    </tr>
    <tr>
      <td><img width="256" height="224" alt="tetris" src="https://github.com/user-attachments/assets/091c2222-19d9-4c14-98d9-cb67ffae9b3e" />
  </td>
      <td><img width="256" height="224" alt="zelda" src="https://github.com/user-attachments/assets/6224b8fa-1109-4c21-a577-64b04e245306" />
  </td>
      <td><img width="256" height="224" alt="isaac" src="https://github.com/user-attachments/assets/3312d58b-79b6-454f-9d6c-d428c2a50f6d" />
  </td>
    </tr>
  </table>
</div>

### Player Experience
Across the five levels, the player must experiment with the block-placing mechanics of the world-famous game Tetris to create an explorable dungeon where they can encounter puzzle challenges, combat and reward pieces to continue building the dungeon.

### Platform
It will be developed for two platforms: PC and web. The web version is required to publish the game on itch.io and, as the ultimate goal is to release the game on Steam, both versions must be developed.

### Development Software
  + Godot v4.7
  + Krita
  + Git

### Genre
  The game blends the **Puzzle** genre with a **dungeon crawler**.

### Target Audience
The main target audience is the Game Off developers. We are also targeting puzzle game enthusiasts and those who enjoy dungeon crawlers with a distinctive twist.

## Concept
### Gameplay
The gameplay is based on a blend of puzzle mechanics involving the creation of the dungeon and dungeon exploration. Players will be able to place pieces to create a path leading to their desired destination. The ‘shift’ theme proposed for the jam is explored further through the collection of pieces within the dungeon, limiting the number of pieces you can place and forcing you to change your approach to obtain more pieces and complete the level. Once inside the dungeon, the player will encounter the typical mechanics of a dungeon crawler, such as attacking enemies, solving puzzles, collecting healing items, etc.

### Interpretation of the theme
The theme, **Shift**, has been incorporated into the game’s design; the two completely distinct mechanics one involving block placement and the other dungeon exploration force the player to change their approach to the game through the collection of blocks within the dungeon.

### Main Mechanics
+ **Collecting Pieces:** The player will explore the dungeon to find pieces. These can be obtained in various ways, either from chests or by defeating enemies.
+ **Placing Pieces:** Pieces will fall from top to bottom over time, and the player must place them wherever they wish. This also involves the following submechanics.
  - **Moving pieces:** Pieces can be moved from left to right.
  - **Rotating pieces:** Pieces can be rotated clockwise and anti clockwise.
  - **Row removal:** If the player fills all the squares in a row, that row will be removed and the remaining pieces will fall down.
+ **Objectives:** Extra objectives on the map to make the levels more challenging.
  - **Checkpoints:** Points on the map that must be passed through to open the final door.
  - **Doors with keys:** Doors that open when keys are obtained.
  - **Enemy doors:** Doors that open only if the player defeats a certain number of enemies.
+ **Piece types:** The pieces to be placed come in a variety of types
  - **Normal pieces:** Each part of the piece will be assigned different types of rooms and can be connected from all directions.
  - **Directional pieces:** Each part of the piece will be assigned different types of rooms and can only be connected in the direction indicated.
  - **Non rotatable tiles:** Each part of the tile is assigned different types of rooms, but rotation is disabled
  - **Locked tile:** The parts of the tile are not assigned any rooms and are inaccessible.
+ **Board modification:* The board may feature various modifications, such as a level where pieces cannot be rotated, or horizontal boards.
+ **Rooms:** Each section of the pieces will have a room, with various possibilities.
  - **Combat rooms:** The player will have to fight enemies.
  - **Challenge rooms:** The player will find a puzzle to solve.
  - **Treasure rooms:** The player will find a chest containing pieces.
  - **Empty rooms:** The player will find a room which they can pass straight through.
  - **Healing rooms:** The player will find something that will heal them.
+ **Health:** The player will have health, which will decrease due to enemy attacks and traps. There will also be rooms that allow you to increase your health.
+ **Attack:** The player will be able to attack any enemies they encounter in the room.

### Secondary Mechanics

+ **Combined Rooms:** Players may encounter rooms that combine several types, such as a combat room and a treasure room.
+ **Puzzles**: Some challenge rooms will feature puzzles to solve.
## Artwork

The artwork will feature a hand-drawn style with different styles and colour palettes depending on the area; depending on the room, the colour palette will be darker or lighter, with warm or cool colours.
It features striking colours and is very intuitive for solving the puzzles found throughout the rooms.

<img width="256" height="224" alt="Trap" src="https://github.com/user-attachments/assets/e1ad97ca-2364-4487-80d0-9f73935e5250" />
<img width="256" height="224" alt="Concept Dungeon Stacker" src="https://github.com/user-attachments/assets/d6488cc4-31ad-4601-aada-ac72d564695f" />
<img width="256" height="224" alt="King" src="https://github.com/user-attachments/assets/881a8203-757c-4024-a8ed-c7054701fcba" />


### Theme

The game board and basic decorations feature a medieval theme, which is also used in the first level. As you progress, rooms from different eras are added, such as futuristic or Ice Age settings. Each room, corresponding to its respective era, features elements tailored to that period, such as enemies, traps, scenery, puzzles, etc.

## Audio

The audio aspect of Dungeon Stacker consists of two main elements: music and sound effects. Both aim to complement the visual and gameplay experience, enhancing immersion and helping to convey the different situations that arise during the game.

Sound plays an important role in accompanying the player’s actions, reinforcing interactions with elements of the environment and contributing to the atmosphere of the different areas of the dungeon.

### Music

The game’s music has been composed and created entirely by the band members, making it original content developed specifically for Dungeon Stacker.

The soundtrack aims to accompany the player through the various stages of the game, helping to set the atmosphere and tone of each situation. The intention is for the music to fit the game’s theme which combines elements of puzzle-solving and dungeon exploration so that it complements rather than interferes with the gameplay experience.

Furthermore, the music serves as a supporting element to reinforce the game’s identity and set it apart from other titles, by featuring original compositions rather than relying exclusively on external soundtracks.

As the music is created by the team themselves, there is greater freedom to adapt it to the game’s needs, allowing its duration, structure or characteristics to be adjusted according to the moments in which it is used.

### Sound Effects

The sound effects used in Dungeon Stacker come from a publicly accessible resource folder obtained by one of the team members. These resources have been incorporated into the project to accompany the various actions, interactions and events that take place during gameplay.

Their main function is to provide an auditory response to the player’s actions, making interactions clearer and more satisfying. In this way, the sound effects complement the visual information and help convey what is happening at any given moment.

The sound effects are used to represent different situations in the game, including:

- **Player actions:** sounds that accompany the various actions performed during gameplay, such as movements, attacks and interactions.
- **Dungeon building mode:** effects associated with manipulating the pieces, such as their movement, rotation, placement and the removal of rows.
- **Combat:** sounds related to battles against enemies and the actions that take place during them.
- **Interactions with objects:** effects that accompany the collecting items, opening chests and obtaining key elements needed to progress.
- **Environment elements:** sounds associated with doors, traps and other interactive elements that the player may encounter whilst exploring.
- **Puzzles and challenges:** effects that accompany interactions and events related to solving the various challenges within the dungeons.

The selection of these effects aims to ensure that every action has a recognisable auditory response and that there is consistency between the sound, the action performed and the context in which it occurs.

Taken together, the original music and sound effects sourced from external resources help to shape the soundscape of Dungeon Stacker, complementing its visual style and enhancing the gameplay experience.
## Gameplay Experience
### UI

The user interface (UI) of Dungeon Stacker aims to provide the player with all the information needed to understand their situation during the game and to facilitate interaction with the various game mechanics.

As Dungeon Stacker combines two distinct game modes one based on placing tiles and the other centred on dungeon exploration the interface must adapt to the needs of each. The aim is therefore to enable the player to quickly identify the most important information at any given moment without visual elements interfering with gameplay.

The interface features the following main elements:

- **Number of pieces:** Displays the number of pieces available to the player for building and expanding the dungeon. This indicator is particularly important during the creation mode, as it allows the player to see the available resources and plan the placement of new pieces.

- **Player health:** Represents the character’s current health via a visual indicator. It allows the player to monitor their status during exploration and combat, as well as to identify when they are in danger. This element is important for managing encounters with enemies and avoiding damage caused by traps.

- **Minimap:** Displays a scaled down representation of the dungeon structure that the player has been creating. Its purpose is to aid navigation and enable the player to understand the layout of the rooms and the available paths. This feature is particularly important during exploration, as it helps the player to understand the layout of the environment and plan their movements.

- **Key:** An indicator is displayed to show whether the player possesses a key. This element is useful for determining whether the player has the item required to open doors that need a key and to continue progressing through the dungeon.

The layout of these elements aims to keep information organised and accessible, whilst avoiding overloading the screen with unnecessary indicators. The intention is for the most important elements to be easily recognisable and for the player to be able to consult them without losing sight of the main action.

Furthermore, as there are two game modes with different mechanics, the interface must provide the appropriate information depending on the context. During dungeon creation, greater emphasis is placed on information relating to available pieces and their placement, whilst during exploration, the character’s health, the mini-map and the items needed to progress take on greater importance.

Visually, the interface will adhere to an aesthetic consistent with the game’s art direction, maintaining the fantasy and dungeon theme. The aim is for the UI elements to blend in with the overall graphic style, using clear and intuitive visual cues that allow players to quickly identify the information they represent.

*Screenshot of the game interface:*

<img width="1277" height="717" alt="Screenshot 2026-12-01 102018" src="https://github.com/user-attachments/assets/9dd50ca7-1dbe-468c-9616-9b3a3442bd41" />

### Controls
The game has two sets of controls: one for dungeon creation mode and another for exploration mode. The table below shows the controls for both modes
<div align="center">
  <table>
    <tbody>
      <tr>
        <td colspan="3" align="center"><strong> ⚒️ Dungeon creation mode</strong></td>
      </tr>
      <tr>
        <th bgcolor="#343a40" style="color: white; padding: 14px; font-size: 16px;">
          ACTION
        </th>
        <th bgcolor="#343a40" style="color: white; padding: 14px; font-size: 16px;">
          ⌨️ KEYBOARD
        </th>
        <th bgcolor="#343a40" style="color: white; padding: 14px; font-size: 16px;">
          🎮 CONTROLLER
        </th>
      </tr>
      <tr>
        <td>Move left</td>
        <td>A</td>
        <td>Left joystick</td>
      </tr>
      <tr>
        <td>Move right</td>
        <td>D</td>
        <td>Joystick right</td>
      </tr>
      <tr>
        <td>Rotate clockwise</td>
        <td>R</td>
        <td>R1</td>
      </tr>
      <tr>
        <td>Anti-clockwise rotation</td>
        <td>Q</td>
        <td>L1</td>
      </tr>
      <tr>
        <td>Quick drop</td>
        <td>S</td>
        <td>Joystick down</td>
      </tr>
    </tbody>
  </table>
</div>
<div align="center">
  <table>
    <tbody>
      <tr>
        <td colspan="3" align="center"><strong> 🗺️ Dungeon exploration mode</strong></td>
      </tr>
      <tr>
        <th bgcolor="#343a40" style="color: white; padding: 14px; font-size: 16px;">
          ACTION
        </th>
        <th bgcolor="#343a40" style="color: white; padding: 14px; font-size: 16px;">
          ⌨️ KEYBOARD
        </th>
        <th bgcolor="#343a40" style="color: white; padding: 14px; font-size: 16px;">
          🎮 CONTROLLER
        </th>
      </tr>
      <tr>
        <td>Move up</td>
        <td>W</td>
        <td>Joystick up</td>
      </tr>
      <tr>
        <td>Move down</td>
        <td>S</td>
        <td>Joystick down</td>
      </tr>
      <tr>
        <td>Move left</td>
        <td>A</td>
        <td>Joystick left</td>
      </tr>
      <tr>
        <td>Move right</td>
        <td>D</td>
        <td>Joystick right.</td>
      </tr>
      <tr>
        <td>Attack</td>
        <td>Left Click</td>
        <td>Square</td>
      </tr>
    </tbody>
  </table>
</div>
