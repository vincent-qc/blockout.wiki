# Introduction

Commands are used to control the lockoout game.<br>
There exists currently two usable commands

For development, they are found [here](https://github.com/vincor-qc/blockout/tree/main/src/main/java/io/github/vincorqc/lockout/commands), in the `lockout/commands` folder


## Start Command
**Syntax:** `lockoutStart`<br>

**Permissions:** Admin (3)<br>

**Function:** The command starts the lockout game and generates the grid.<br>

## Team Command
**Syntax:** `lockoutTeam <player> <team>`<br>
`<player>` must be a valid player entity<br>
`<team>` must be an integer either 1 or 2, which denotes the team to assign<br>

**Permissions:** Admin (3)<br>

**Function:** The command assigned a player to either team 1 or 2

