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
![](https://i.imgur.com/K2e34kp.png)


## Scenes
![](https://i.imgur.com/9MIgH7Q.jpg)
![](https://i.imgur.com/fytvc5L.jpg)
![](https://i.imgur.com/39XK4On.png)
![](https://i.imgur.com/v8a9wMl.png)

## works division

## gameplay video

