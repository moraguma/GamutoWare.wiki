Other than the minigame paths, some extra information must be provided for the minigame to interact correctly with the different parts of Gamutoware. This page aims to explain how to implements this information and how it's used.

## Icons

<p align="center">
  <img src="https://user-images.githubusercontent.com/63124011/230739098-b0439fab-1d53-4b6f-8ff2-32cdbefbbc7b.png">
</p>

Minigames are represented by icons in different parts of Gamutoware. For these minigames to load correctly in these parts of the game, icons must be specified in a dictionary present in Minigames.gd. This dictionary relates a minigame's path to its cover's path. It also has an entry for "gamutoware", which is used only in the credits.

This bit specifies the cover path for the Shooting Range minigame.

```
const cover_paths = {
  "res://microjogos/demo/tiro_ao_alvo/cenas/main.tscn": "res://microjogos/demo/tiro_ao_alvo/capa.png"
}
```

## Credits

<p align="center">
  <img src="https://user-images.githubusercontent.com/63124011/230739246-e81f88d3-5ebc-45cc-afc7-87a545ff101a.png">
</p>

Minigame credits reference the creditos.gd file in each minigame's folder. For the credits to load correctly, a path to each minigame's credits must be specified in a dictionary present in Minigames.gd. This dictionary relates a minigame's path to its credit's path. It also has an entry for "gamutoware".

This bit specifies the credits path for the Shooting Range minigame.

```
const credit_paths = {
  "res://microjogos/demo/tiro_ao_alvo/cenas/main.tscn": "res://microjogos/demo/tiro_ao_alvo/creditos.gd"
}
```