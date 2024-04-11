## Structure

```
"GameModes.txt"
{
  "gameTypes"
  {
  
  }

  "mapgroups"
  {
  }

  "maps"
  {
  }

  "botDifficulty"
  {
  }

 "maptypes"
  {
    "de_"
    {
      "nameID" "#SFUI_BombMap"
      "imagename" "icon-overview-bomb"
    }
    ...
  }
}
```

## References

`gameMode`

| field                         | optional | desc             |
|-------------------------------|----------|------------------|
| value                         |          |                  |
| nameID                        |          |                  |
| descID                        |          |                  |
| descID_List                   |          |                  |
| uid                           |          |                  |
| maxplayers                    |          |                  |
| ui                            | X        |                  |
| exec                          |          |                  |
| mapgroupsSP                   |          | Offline mapgroup |
| mapgroupsMP                   |          | Online mapgroup  |
| show_rich_presence_map_game   |          |                  |
| show_rich_presence_map_watch  |          |                  |
| show_rich_presence_map_review |          |                  |
| weaponprogression_ct          |          |                  |
| weaponprogression_t           |          |                  |
| showdisclaimer                |          |                  |

`mapgroup`

| field           | optional | desc |
|-----------------|----------|------|
| imagename       |          |      |
| nameID          |          |      |
| tooltipID       |          |      |
| name            |          |      |
| icontag         | X        |      |
| grouptype       |          |      |
| icon_image_type |          |      |
| maps            |          |      |

`map`

| field             | optional | desc |
|-------------------|----------|------|
| nameID            |          |      |
| name              |          |      |
| imagename         |          |      |
| default_game_type |          |      |
| default_game_mode |          |      |
| t_arms            | X        |      |
| t_models          | X        |      |
| ct_arms           | X        |      |
| ct_models         | X        |      |
| hostage_models    | X        |      |

`botDiffculty`

| field                 | optional | desc |
|-----------------------|----------|------|
| nameID                |          |      |
| value                 |          |      |
| awardProgressDisabled |          |      |
| convars               |          |      |

`maptype`

| field     | optional | desc |
|-----------|----------|------|
| nameID    |          |      |
| imagename | X        |      |