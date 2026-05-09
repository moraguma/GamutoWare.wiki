Minigames in Gamutoware must have certain signals and variables that will interact with the minigame loader. This page will explain the basics of minigame implementation.

## Resolution

<p align="center">
  <img src="https://user-images.githubusercontent.com/63124011/230733790-315ba01d-e9b1-40a8-9605-f648bedd7824.png">
</p>

Minigames will be loaded with the resolution given by the WIDTH and HEIGHT constants and then scaled up to fit the screen. You can change these to any value, but the must maintain the aspect ratio of 16:9

## Minigame Call

<p align="center">
  <img src="https://user-images.githubusercontent.com/63124011/230733860-2cbd223a-e29a-4446-abcb-ced820abcc74.png">
</p>

The default _ready() function uses NotificationCenter to display an explanation text at the start of a minigame. It is recommended that minigames change this text to provide a clue as to what the player should do once the minigame starts.

## Victory Conditions

<p align="center">
    <img width="899" height="477" alt="image" src="https://github.com/user-attachments/assets/3cb63299-b93d-4c5b-97fe-1858c5a86455" />
</p>

The minigame loader will constantly listen to the win and lose signals in the minigame's script to determine whether the minigame has been won or lost. By default, the minigame will be lost. The functions register_win() and register_lose() can be called to change the won state of the minigame. At the end of the minigame time, either the last function called will determine whether the game was won or lost or, if neither function was ever called, the minigame will be lost.