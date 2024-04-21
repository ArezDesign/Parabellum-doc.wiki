# gamemodes.txt

> [!NOTE]
> This file can be found under the /csgo/ folder.


`gamemodes.txt` file is a 

## Structure

```
"GameModes.txt"
{
  "gameTypes"
  {
    "classic"
    {
      
    }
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

<details>
<summary><code>gameMode</code></summary>

| field                         | optional | desc             |
|-------------------------------|----------|------------------|
| value                         |          |                  |
| nameID                        |          |                  |
| descID                        |          |                  |
| descID_List                   |          |                  |
| uid                           |          |                  |
| maxplayers                    |          |                  |
| ui                            | X        |                  |
| exec                          | X        |                  |
| mapgroupsSP                   |          | Offline mapgroup |
| mapgroupsMP                   |          | Online mapgroup  |
| show_rich_presence_map_game   |          |                  |
| show_rich_presence_map_watch  |          |                  |
| show_rich_presence_map_review |          |                  |
| weaponprogression_ct          |          |                  |
| weaponprogression_t           |          |                  |
| showdisclaimer                |          |                  |
</details>

<details>
<summary><code>mapgroup</code></summary>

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
</details>

<details>
<summary><code>map</code></summary>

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
</details>

<details>
<summary><code>botDiffculty</code></summary>

| field                 | optional | desc |
|-----------------------|----------|------|
| nameID                |          |      |
| value                 |          |      |
| awardProgressDisabled |          |      |
| convars               |          |      |
</details>

<details>
<summary><code>maptype</code></summary>

| field     | optional | desc |
|-----------|----------|------|
| nameID    |          |      |
| imagename | X        |      |
</details>

## Guide

### Adding Custom Mode

```json
"casual"
{
  "value"       "0"
  "nameID"      "#SFUI_GameModeCasual"
  "descID"      "#SFUI_GameModeCasualDesc"
  "descID_List" "#SFUI_GameModeCasualDescSPList"
  "uid"         "1"
  "maxplayers"  "20"

  "exec"
  {
    "exec" "gamemode_casual.cfg"
  }

  "mapgroupsSP"
  {
    "random_classic" "0"
    "mg_cs_assault"  "18"
  }

  "mapgroupsMP"
  {
    "mg_hostage" "3"
  }
}
```

### Adding Custom Map

...

### Adding Custom Mapgroup