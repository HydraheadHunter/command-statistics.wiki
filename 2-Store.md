The Store mood reads a target's stats and writes it to a scoreboard objective (for that target) for later use.

`statistics store [@p] [stat type] [stat] [scoreboard objective] [? unit]`

# Arguments
Store takes the standard three arguments: player target(s), stat type, stat. It additionally takes a scoreboard objective.

Optionally it can take a unit.

## Scoreboard Objective
The scoreboard object you want the mod to store the stat's value in. The objective must exist before running the command or the command will fail.

## Unit (Optional)
Unit is a string word argument which is associated with a conversion factor (eg, an in is 2.54 cm).

# Function
For each of its targets, store checks the stat requested value, writes it to the objective on that targets scoreboard, and provides that as feedback. When it finished doing that for all targets, it returns the sum of all stats stored. 

If it cannot find a player, a stat, scoreboard objectives or otherwise incurs an error, it returns -1.

## With Units
When given a string as a unit, it will check if that string can be parsed as a unit, if that unit make sense for the stat being opperated. If no, it will return provide feedback about the error and return -1 early. If the unit can be parsed and is sensical, it will divide the result of each query while writing to the stat to the scoreboard (rounding down) and while giving feedback, but it will still return a sums based on the raw values.