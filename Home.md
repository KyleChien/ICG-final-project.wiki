---
title: ICG final
tags: CAE
---
{%hackmd @KyleChien/dark-theme %}

# aMAZEing game
- Welcome to aMAZEing game, players need to find the right key to the right door to escape from this maze.

## maze generator
- the maze is spawned automatically at runtime by recursive backtrack algorithm.
- the recursive backtrack algorithm starts with walls built around every blocks of the maze, and followed by looping two processes, which are,
  - forward: from current position (blocks), randomly move one block (which are not yet visited) and break the wall between them.
  - backward: if there is no avaialble movement, go back to the previous visited block.
![](https://i.imgur.com/cbFMnCI.png)
![](https://i.imgur.com/sv7f6rk.png)
![](https://i.imgur.com/0Jd4zjn.png)

## player control
- the game uses first person controller
  - `wsad` to move
  - `space` to jump
  - hold `right click` to dash
  - `F` to select object
  - `ctrl` to lock/unlock cursor
![](https://i.imgur.com/O8UQQIo.png)
![](https://i.imgur.com/NNC4k1w.png)
![](https://i.imgur.com/koq4ewN.png)

## Goals
- this part is extended from the lab ui-based escape game.
- several treasure boxes will be randomly spawned in the maze while game starts, and they stands for different type of entities, e.g. key, door, etc.
- the open/close animation of treasure boxes will be played while selecting/unselecting the boxes.
![](https://i.imgur.com/DeDrEBX.png)
![](https://i.imgur.com/zy8ffgB.png)


## monster
- after interacting with the wrong door (monster door), a monster will be spawned (that chicken)
- the monster have the component, Nav Mesh Agent, and the required Nav Mesh is baked at runtime after spawning maze.
- the monster will chase player while player is nearby, otherwise it will wander randomly.
![](https://i.imgur.com/A3hLUYv.png)
![](https://i.imgur.com/TsKzhym.png)

## UI
- The UI is designed similar to the class' lab. Note that the tutorial is kept on the bottom left so the player will not get confused while playing.
- A `GIVE UP` button is added so the player can exit the game at any time.
![](https://i.imgur.com/K2e34kp.png)

## Scenes
To fulfill the completeness of the game, several scenes are created according to different circumstances.
![](https://i.imgur.com/Is7TIE1.png)

1. Starting Scene
![](https://i.imgur.com/9MIgH7Q.jpg)
Make the player be ready to be aMAZEd (i.e. to start the game).

2. Success Scene
![](https://i.imgur.com/fytvc5L.jpg)
  - Played when the player escapes the maze successfully.
  - A replay button is provided so the player can reaMAZE.

3. Give Up Scene
![](https://i.imgur.com/39XK4On.png)
Played when the player `GIVE UP`.

4. Dead Scene
![](https://i.imgur.com/v8a9wMl.png)
Played when the player is killed by the MONSTER.

## works division

**簡子堯:** automatic maze generator, 3D model

**羅昱恆:** UI

## gameplay video
[![https://youtu.be/u_Ok0-m_nYU](https://img.youtube.com/vi/u_Ok0-m_nYU/0.jpg)](https://www.youtube.com/watch?v=u_Ok0-m_nYU)