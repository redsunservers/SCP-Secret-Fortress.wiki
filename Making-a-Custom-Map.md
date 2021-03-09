# Spawn Points
Each class as their own specific spawn point they'll go to upon spawning in.

## In Hammer
Normal spawn points are still necessary as a player will spawn at that point before teleporting to their respective spawn point. `info_target` is used to set spawn points of specific classes, like normal spawn points, they should be slightly above the ground to prevent clipping into the ground. The entity's `targetname` determines which class should spawn at that point. Names are specified in the plugin's config and can be changed per map for anything custom.

## In Config
Each class has a set spawn point, if left blank, it'll default to a normal spawn point. The `"spawn"` key specify the `targetname` of the entity it'll check for, if multiple matches are found, it'll choose one at random for the player. A `StrContains` check will be used so it can find similar matches. _For example: `scp_spawn_scientist` will match with `scp_spawn_s`._ It is possible to modify spawn points by deleting/creating entities as it only checks when a player spawns in and goes to a specific spawn point.

## Default Table
Classes | Info Target Name | Team Spawn
------- | ---------------- | ----------
Spectator | | Blue
Class-D Personnel | scp_spawn_d | Red
Chaos Insurgency Agent | scp_spawn_chaos | Red
Scientist | scp_spawn_s | Blue
Facility Guard | scp_spawn_g | Blue
Nine-Tailed Fox (All Ranks) | scp_spawn_mtf | Blue
SCP-049 | scp_spawn_049 | Red
SCP-076-2 | scp_spawn_076 | Red
SCP-096 | scp_spawn_096 | Red
SCP-106 | scp_spawn_106 | Red
SCP-173 | scp_spawn_173 | Red
SCP-939 | scp_spawn_939 | Red


# Escape Zones
Escape zones are necessary is a rescue mode map. They're simple enough to add. To consider a Scientist or Class-D Personal escaped, `TF_COND_TELEPORTED ` (or condition 6) needs to be applied. This can be done with entities such as `trigger_add_tf_player_condition`. You can apply a team filter like `filter_activator_tfteam`. 


# Filter Logic
There may be conflicts with team-based filters due to SCPs being on team 0 (Unassigned). To get if a player is in the SCP team, use a `filter_multi`, checking if the player is neither on RED or BLU team.

![Example of a filter_multi for checking SCP team](https://static.wikia.nocookie.net/firefriendly/images/3/3e/Scp_mapping_filter.png/revision/latest/scale-to-width-down/1000?cb=20201117195039)


# Items