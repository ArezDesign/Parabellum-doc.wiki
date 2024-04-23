# gamemodes.txt

> [!NOTE]
> This file can be found under the /csgo/ folder.


`gamemodes.txt` file is used to define CS:GO gamemodes.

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

## Assets

> [!NOTE]
> Maps related assets can be found under the /csgo_pak/materials/panorama/images/map_icons/ folder.

### Map icon

The map icon represents a small icon for the map.
It should be either in `.svg` or `.png` file format.

`.svg` icons should have a view box size of 32x32px

`.png` icons should have a size of 80x80px

> [!TIP]
> Both of theses support the alpha channel

### Map preview

The map preview is used in the map loading screen and the map selection menu.
It should be made in 2 variants: 360p and 1080p

Both variants should be in `.png` file format.
- 360p variant should have a size of 640x360px
- 1080p variant should have a size of 1920x1080px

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

```json
"map"
{
  "nameID"				"#SFUI_Map_de_lake"
  "name"					"de_lake"
  "imagename"				"map-boathouse-overall"
  "default_game_type"		"1" // GunGame
  "default_game_mode"		"1" // Bomb
  "t_arms"				"models/weapons/t_arms_phoenix.mdl"
  "t_models"
  {
    "tm_phoenix"		""
    "tm_phoenix_variantA"	""
    "tm_phoenix_variantB"	""
    "tm_phoenix_variantC"	""
    "tm_phoenix_variantD"	""
  }
  "ct_arms"			"models/weapons/ct_arms_st6.mdl"
  "ct_models"
  {
    "ctm_st6"		""
    "ctm_st6_variantA"	""
    "ctm_st6_variantB"	""
    "ctm_st6_variantC"	""
    "ctm_st6_variantD"	""
  }
}
```

### Adding Custom Mapgroup

```json
"mg_active"
{
  "imagename"  "mapgroup-active"
  "nameID"				"#SFUI_Mapgroup_active"
  "tooltipID"				"#SFUI_MapGroup_Tooltip_Desc_Active"
  "tooltipMaps"			""
  "name"					"mg_active"
  "grouptype"				"active"
  "icon_image_path"		"map_icons/mapgroup_icon_active"
  "maps"
  {
    "de_inferno"	""
    "de_train"		""
  }
}
```