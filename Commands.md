# Introduction

Commands are used to control the lockoout game.<br>
There exists currently two usable commands

For development, they are found [here](https://github.com/vincor-qc/blockout/tree/main/src/main/java/io/github/vincorqc/lockout/commands), in the `lockout/commands` folder


## Start Command
**Syntax:** `blockoutStart`<br>

**Permissions:** Admin (3)<br>

**Function:** The command starts the lockout game and generates the grid. This command cannot be run when the game is not stopped<br>

## Team Command
**Syntax:** `blockoutTeam <player> <team>`<br>
`<player>` must be a valid player entity<br>
`<team>` must be an integer either 1 or 2, which denotes the team to assign<br>

**Permissions:** Admin (3)<br>

**Function:** The command assigned a player to either team 1 or 2.<br>

## Difficulty Command
**Syntax:** `blockoutDifficulty <easy> <medium> <hard> <expert>`<br>
`<easy>` is the amount of easy tasks that will appear<br>
`<medium>` is the amount of medium tasks that will appear<br>
`<hard>` is the amount of hard tasks that will appear<br>
`<expert>` is the amount of expert tasks that will appear<br>
*The sum of all the rates must be equal to 25*<br>

**Permissions:** Admin (3)<br>

**Function:** Sets the amount of times each task difficulty will appear. Will not automatically start/reset the game.<br>

## Reset Command
**Syntax:** `blockoutReset`<br>

**Permissions:** Admin (3)<br>

**Function:** Stops the game and resets every player's board.<br>