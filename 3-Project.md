Project is the sixth and final mood of The statistics command which allows stats to be tracked over indivdual timesframes (or under certain conditions given datapack predicate magic). This is acheived by creating a new directory inside the /stats folder for each project as well as a UUID.json file for each player who is added to the project, and while a player is active in a project saving new stats to both the main .json and the /project .json.

Someone with more paitence than me for this sort of thing could make a companion mod that makes it possible to view these project stats from a UI like the vanilla statistics menu.

The project mood has six submoods: List, start, pause, stop, query, and store.

`statistics project list [@p]`

`statistics project start [@p] [project name]`

`statistics project pause [@p] [project name | all]`

`statistics project stop [@p] [project name | all]`

`statisitcs project query [@p] [project name] [stat type] [stat]`

`statisitcs project store [@p] [project name] [stat type] [stat] [scoreboard objective]`

# List
List takes any number of players as an argument and provides feedback for each player by listing all of that player's active and inactive projects.

# Start
Start takes a player and a project name as arguments. If the project


