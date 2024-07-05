These are simply global variables, namely table slots in the root table. They can be changed at will, for example `::PI = 3`.

### Math Constants
Name | Value
-- | --
`PI` | 3.14159
`PI2` | 6.2831855
`E` | 2.71828
`LN10` | 2.30259
`LN2` | 0.693147
`LOG10E` | 0.434294
`LOG2E` | 1.4427
`SQRT1_2` | 0.707107
`SQRT2` | 1.41421
`FLT_EPSILON` | 1.19209e-07
`DEG2RAD` | 57.2958
`RAD2DEG` | 0.0174533
`MIN_COORD_FLOAT` | -16384
`MAX_COORD_FLOAT` | 16384
`MAX_TRACE_LENGTH` | 56755.8


### Limits
Name | Value
-- | --
`RAND_MAX` | 32767
`FLT_MIN` | 1.17549e-38
`FLT_MAX` | 3.40282e+38
`FLT_LOWEST` | -3.40282e+38
`INT_MIN` | -2147483648
`INT_MAX` | 2147483647


### Flags `EInputFlags`
Name | Description
-- | --
`IN_ATTACK` | 
`IN_JUMP` | 
`IN_DUCK` | 
`IN_FORWARD` | 
`IN_USE` | 
`IN_BACK` | 
`IN_LEFT` | 
`IN_RIGHT` | 
`IN_MOVELEFT` | 
`IN_MOVERIGHT` | 
`IN_ATTACK2` | 
`IN_RUN` | 
`IN_RELOAD` | 
`IN_SCORE` | 
`IN_SPEED` | 
`IN_WALK` | 


### Flags `ESurfaceFlags`
Name | Description
-- | --
`SURF_LIGHT` | 
`SURF_SKY2D` | 
`SURF_SKY` | 
`SURF_WARP` | 
`SURF_TRANS` | 
`SURF_NOPORTAL` | 
`SURF_TRIGGER` | 
`SURF_NODRAW` | 
`SURF_HINT` | 
`SURF_SKIP` | 
`SURF_NOLIGHT` | 
`SURF_BUMPLIGHT` | 
`SURF_NOSHADOWS` | 
`SURF_NODECALS` | 
`SURF_NOPAINT` | 
`SURF_NOCHOP` | 
`SURF_HITBOX` | 


### Flags `EContentsFlags`
Name | Description
-- | --
`CONTENTS_EMPTY` | 
`CONTENTS_SOLID` | 
`CONTENTS_WINDOW` | 
`CONTENTS_AUX` | 
`CONTENTS_GRATE` | 
`CONTENTS_SLIME` | 
`CONTENTS_WATER` | 
`CONTENTS_BLOCKLOS` | 
`CONTENTS_OPAQUE` | 
`ALL_VISIBLE_CONTENTS` | 
`CONTENTS_TESTFOGVOLUME` | 
`CONTENTS_BLOCKLIGHT` | 
`CONTENTS_TEAM1` | 
`CONTENTS_TEAM2` | 
`CONTENTS_IGNORE_NODRAW_OPAQUE` | 
`CONTENTS_MOVEABLE` | 
`CONTENTS_AREAPORTAL` | 
`CONTENTS_PLAYERCLIP` | 
`CONTENTS_MONSTERCLIP` | 
`CONTENTS_BRUSH_PAINT` | 
`CONTENTS_GRENADECLIP` | 
`CONTENTS_ORIGIN` | 
`CONTENTS_MONSTER` | 
`CONTENTS_DEBRIS` | 
`CONTENTS_DETAIL` | 
`CONTENTS_TRANSLUCENT` | 
`CONTENTS_LADDER` | 
`CONTENTS_HITBOX` | 


### Flags `EContentsMaskFlags`
Name | Description
-- | --
`MASK_ALL` | -1
`MASK_SOLID` | 
`MASK_PLAYERSOLID` | 
`MASK_NPCSOLID` | 
`MASK_NPCFLUID` | 
`MASK_WATER` | 
`MASK_OPAQUE` | 
`MASK_OPAQUE_AND_NPCS` | 
`MASK_BLOCKLOS` | 
`MASK_BLOCKLOS_AND_NPCS` | 
`MASK_VISIBLE` | 
`MASK_VISIBLE_AND_NPCS` | 
`MASK_SHOT` | 
`MASK_FLOORTRACE` | 
`MASK_WEAPONCLIPPING` | 
`MASK_SHOT_BRUSHONLY` | 
`MASK_SHOT_HULL` | 
`MASK_SHOT_PORTAL` | 
`MASK_SOLID_BRUSHONLY` | 
`MASK_PLAYERSOLID_BRUSHONLY` | 
`MASK_NPCSOLID_BRUSHONLY` | 
`MASK_NPCWORLDSTATIC` | 
`MASK_NPCWORLDSTATIC_FLUID` | 
`MASK_SPLITAREAPORTAL` | 
`MASK_DEADSOLID` | 


### Enum `ETraceType`
Name | Description
-- | --
`TRACE_EVERYTHING` | 
`TRACE_WORLD_ONLY` | 
`TRACE_ENTITIES_ONLY` | 
`TRACE_EVERYTHING_FILTER_PROPS` | 


### Flags `EPartitionFlags`
Name | Description
-- | --
`PARTITION_ENGINE_SOLID_EDICTS` | Every edict_t that isn't SOLID_TRIGGER or SOLID_NOT (and static props).
`PARTITION_ENGINE_TRIGGER_EDICTS` | Every edict_t that IS SOLID_TRIGGER.
`PARTITION_CLIENT_SOLID_EDICTS` | 
`PARTITION_CLIENT_RESPONSIVE_EDICTS` | These are client-side only objects that respond to being forces, etc.
`PARTITION_ENGINE_NON_STATIC_EDICTS` | Everything in solid & trigger except the static props, includes SOLID_NOTs.
`PARTITION_CLIENT_STATIC_PROPS` | 
`PARTITION_ENGINE_STATIC_PROPS` | 
`PARTITION_CLIENT_NON_STATIC_EDICTS` | Everything except the static props.
`PARTITION_CLIENT_TRIGGER_ENTITIES` | Client side prediction related triggers.
`PARTITION_CLIENT_IK_ATTACHMENT` | Can be used as an IK attachment.
`PARTITION_ALL_CLIENT_EDICTS` | Use this to look for all client edicts.
`PARTITION_CLIENT_GAME_EDICTS` | 
`PARTITION_SERVER_GAME_EDICTS` | 


### Enum `ETeamType`
Name | Description
-- | --
`TEAM_INVALID` | 
`TEAM_UNASSIGNED` | 
`TEAM_SPECTATOR` | Spectators.
`TEAM_TERRORIST` | Terrorists.
`TEAM_CT` | Counter-Terrorists.


### Enum `EWeaponSlotType`
Name | Description
-- | --
`WEAPON_SLOT_RIFLE` | 
`WEAPON_SLOT_PISTOL` | 
`WEAPON_SLOT_KNIFE` | 
`WEAPON_SLOT_GRENADES` | 
`WEAPON_SLOT_C4` | 


### Enum `ESeekType`
Name | Description
-- | --
`SEEK_SET` | Beginning of file.
`SEEK_CUR` | Current position.
`SEEK_END` | File end.


### Internal Constants
Name | Value
-- | --
`_charsize_` | 1
`_floatsize_` | 4
`_intsize_` | 4
`_version_` | "Squirrel 2.2.3 stable"
