This list contains the engine-related Squirrel classes, functions and variables available for VScript in Parabellum. The official documentation can be printed in the console by setting `developer` to non-zero, loading a map, and executing `script_help`.

## Variables

Name | Description
-- | --
[Entities](#CEntities) | Provides access to spawned entities in the server.

##### Added with Parabellum
Name | Description
-- | --
[Convars](#Convars) | Provides an interface for getting and setting convars on the server.
[Scheduler](#Scheduler) | Create scheduled tasks.
[GameEvents](#CGameEvents) | Operate subscriptions to game events.
[NetProps](#CNetPropManager) | (Legacy) Used to get/set entity network fields.
SessionVars | Allows to store session-specific variables and settings, persisting throughout level changes until the process is terminated.<br><br>Supports primitive basic types (int, float, string, null, bool, table), [Vector](#Vector), [Vector2D](#Vector2D), [Vector4D](#Vector4D), [Quaternion](#Quaternion), [VMatrix](#VMatrix).

## Constants
See [VScript API Constants](VScript-API-Constants).

## Entry Points
These scripts will be executed on map load:
- `server.nut`
- `maps/init_MAP.nut`
- `gametypes/init_GAMETYPE.nut`
- `gametypes/GAMETYPE/maps/init_MAP.nut`
- `gametypes/GAMETYPE/gamemodes/init_GAMEMODE.nut`
- `gametypes/GAMETYPE/gamemodes/GAMEMODE/maps/init_MAP.nut`

`GAMETYPE` and `GAMEMODE` are respective key names from `gamemodes.txt`. `MAP` is a map name without `.bsp`.

## Classes

### CBaseEntity
This is a script handle class for entities. All entities spawned have a script handle using this or one of its subclasses. 

All script handles in-game are accessible from [Entities](#CEntities). Entity scripts can use `self` to access their own script handle. `activator` and `caller` variables can be accessed on function calls.


#### Methods
Signature | Description
-- | --
`bool __KeyValueFromInt(string key, int value)` | Sets entity [keyvalue][vdc:Keyvalue] from an integer.
`bool __KeyValueFromFloat(string key, float value)` | Sets entity keyvalue from a float.
`bool __KeyValueFromString(string key, string value)` | Sets entity keyvalue from a string.
`bool __KeyValueFromVector(string key, Vector value)` | Sets entity keyvalue from a [Vector](#Vector).
`void ConnectOutput(string output, string function)` | Adds an [I/O][vdc:I/O] connection that will call the named function when the specified output fires. 
`void DisconnectOutput(string output, string function)` | Removes a connected script function from an I/O event.
`void Destroy()` | Kills the entity.
`void EmitSound(string soundname)` | Plays a sound from this entity.
`int entindex()` | Returns the entity index.
`Vector EyePosition()` | Get vector to the eye position - absolute coordinates.
`handle FirstMoveChild()` | If in hierarchy, get the first move child.
`QAngle GetAngles()` | Get the entity local [angles (pitch, yaw, roll)][vdc:Angles] as a QAngle object.
`Vector GetAngularVelocity()` | Get the local angular velocity - returns a Vector of pitch, yaw, roll.
`Vector GetBoundingMaxs()` | Get a vector containing max bounds in local space.
`Vector GetBoundingMaxsOriented()` | Get a vector containing max bounds, centered on object, taking the object's orientation into account.
`Vector GetBoundingMins()` | Get a vector containing min bounds in local space.
`Vector GetBoundingMinsOriented()` | Get a vector containing min bounds, centered on object, taking the object's orientation into account.
`Vector GetCenter()` | Get vector to center of object in world space.
`string GetClassname()` | Get entity [classname][vdc:Classname].
`Vector GetForwardVector()` | Get the forward vector of the entity in world space.
`int GetHealth()` | Returns the current [health][vdc:Health].
`Vector GetLeftVector()` | Get the right vector of the entity in world space.
`int GetMaxHealth()` | Returns the maximum health.
`CScriptKeyValues GetModelKeyValues()` | Returns the [$keyvalues][vdc:$keyvalues] block of the entity's model as a [CScriptKeyValues](#CScriptKeyValues) object. Note that this is not the keyvalues of the entity itself.
`string GetModelName()` | Returns the value of the entity's `model` keyvalue or `""`.
`handle GetMoveParent()` | If in hierarchy, retrieves the entity's parent.
`string GetName()` | Returns the [targetname][vdc:Targetname] of the entity.
`Vector GetOrigin()` | Returns this entity's local origin.
`handle GetOwner()` | Gets this entity's owner.
`string GetPreTemplateName()` | Get the entity name stripped of template unique decoration. This is the `&048` suffix added by templates that do not preserve the entity name.
`handle GetRootMoveParent()` | If in hierarchy, walks up the hierarchy to find the root parent.
`string GetScriptId()` | Returns the thinkfunction keyvalue of the entity.
`handle GetScriptScope()` | Retrieve the table storing the Entity Script data associated with this entity.
`float GetSoundDuration(string soundname, string actormodel)` | Returns float duration of the sound. {{todo|Does this work correctly only with .wav files?}}
`int GetTeam()` | Get the team this entity is on.
`Vector GetUpVector()` | Get the up vector of the entity in world space.
`Vector GetVelocity()` | Get the velocity of the entity.
`bool IsValid()` | Whether the handle belongs to a valid entity.
`handle NextMovePeer()` | Return the next entity in the same movement hierarchy.
`void PrecacheModel(string modelname)` | Precache a model. Expensive.
`void PrecacheScriptSound(string soundname)` | Precache a sound. Expensive.
`void PrecacheSoundScript(string soundscript)` | Precache a sound for later playing. Expensive.
`void SetAbsOrigin(Vector position)` | Set absolute origin.
`void SetAngles(float pitch, float yaw, float roll)` | Set entity local angles ([pitch, yaw, roll][vdc:Angles]).
`void SetAngularVelocity(float pitch, float yaw, float roll)` | Set the local angular velocity - takes float pitch, yaw, roll velocities.
`void SetForwardVector(Vector forwardvec)` | Sets entity forward vector in local space.
`void SetHealth(int health)` | Sets the current [health][vdc:Health].
`void SetMaxHealth(int health)` | Sets the maximum health.
`void SetModel(string modelname)` | Changes the model of the entity. Does not precache the model.
`void SetOrigin(Vector position)` | Set local origin. "Teleports" the entity.
`void SetOwner(handle owner)` | Sets this entity's owner.
`void SetSize(Vector mins, Vector maxs)` | Sets the bounding box size.
`void SetTeam(int team)` | Set the team this entity is on.
`void SetVelocity(Vector velocity)` | Set local velocity.
`void StopSound(string soundname)` | Stops a sound on this entity.
`bool ValidateScriptScope()` | Ensure that an entity's script scope has been created.

##### Added with Parabellum
Signature | Description
-- | --
`QAngle EyeAngles()` | Returns the direction the entity is looking.
`void ApplyAbsVelocityImpulse(Vector impulse)` | Apply a Velocity Impulse as a world space impulse vector.
`void ApplyLocalAngularVelocityImpulse(Vector impulse)` | Apply an Angular Velocity Impulse in entity local space. The direction of the input vector is the rotation axis, and the length is the magnitude of the impulse.
`void SetThink(string name)` | Sets a function in the entity's script to rerun by itself constantly.
`bool HasDataProp(string name)` | WIP
`any GetDataProp(string name)` | WIP
`void SetDataProp(string name, any value)` | WIP
`bool HasSendProp(string name)` | WIP
`any GetSendProp(string name)` | WIP
`void SetSendProp(string name, any value)` | WIP
`any GetSendPropArray(string name, int element)` | WIP
`void SetSendPropArray(string name, int element, any value)` | WIP
`table\|null GetTable(string name)` | WIP

#### Hooks
If one of these functions are declared in an Entity Script, the entity will run this function automatically in the appropriate situation. 

Signature | Description
-- | --
`bool InputInputName()` | Called when the entity receives an input from the I/O system. The name of the function needs to be `Input` followed by the name of the input in CamelCase, for example `InputFireUser1` for the FireUser1 input. The function needs to return a boolean value. Setting it to `true` allows the entity to process the input, while `false` cancels it.
`void OnPostSpawn()` | This is called after the entity has spawned.
`void Precache()` | This is called during entity spawning and after restore to allow scripts to precache any resources they need.


### CBaseAnimating
Extends [CBaseEntity](#CBaseEntity)

Script handle class for animating entities such as props.

#### Methods
Signature | Description
-- | --
`Vector GetAttachmentAngles(int id)` | Get the attachment ID's angles as a pitch, yaw, roll vector.
`Vector GetAttachmentOrigin(int id)` | Get the attachment ID's origin vector.
`bool IsSequenceFinished()` | Ask whether the main sequence is done playing.
`int LookupAttachment(string attachmentName)` | Get the named attachment ID.
`void SetBodygroup(int groupIndex, int value)` | Sets the models bodygroup value by index.


### CBaseFlex
Extends [CBaseAnimating](#CBaseAnimating)

#### Methods
Signature | Description
-- | --
`handle GetCurrentScene()` | Returns the instance of the oldest active scene entity (if any).
`handle GetSceneByIndex(int index)` | Returns the instance of the scene entity at the specified index.


### CBaseCombatWeapon
Extends [CBaseFlex](#CBaseFlex)

#### Methods
Signature | Description
-- | --
`int GetMaxClip1()` | 
`int GetMaxClip2()` | 
`int GetDefaultClip1()` | 
`int GetDefaultClip2()` | 
`int GetPrimaryReserveAmmoMax()` | 
`int GetSecondaryReserveAmmoMax()` | 
`int GetClip1()` | 
`int GetClip2()` | 
`void SetClip1(int amount)` | 
`void SetClip2(int amount)` | 
`int GetPrimaryReserveAmmoCount()` | 
`int GetSecondaryReserveAmmoCount()` | 
`void SetPrimaryReserveAmmoCount(int amount)` | 
`void SetSecondaryReserveAmmoCount(int amount)` | 
`EWeaponSlotType GetSlot()` | 
`int GetWeight()` | 


### CBasePlayer
Extends [CBaseAnimating](#CBaseAnimating)

#### Methods
Signature | Description
-- | --
`bool IsNoclipping()` | Returns true if the player is in noclip mode.

##### Added with Parabellum
Signature | Description
-- | --
`bool IsBot()` | Returns whether is player a bot.
`int GetUserID()` | Returns user id of a player.
`EInputFlags GetButtonMask()` | Returns a bitfield of currently pressed buttons.
`int GetArmorValue()` | 
`void SetArmorValue(int value)` | 
`handle GetActiveWeapon()` | 
`void SetActiveWeapon(handle weapon)` | 
`handle GetLastWeapon()` | 
`handle GetWeaponInSlot(EWeaponSlotType slot)` | 
`void RemoveAllItems()` | 
`void RemoveAllWeapons()` | 


### CBaseMultiplayerPlayer
Extends [CBasePlayer](#CBasePlayer)

Script handle class for the CS:GO players. No additional methods.


### CEnvEntityMaker
Extends [CBaseEntity](#CBaseEntity)

Script handle class for [env_entity_maker][vdc:Env_entity_maker].

#### Methods
Signature | Description
-- | --
`void SpawnEntity()` | Create an entity at the location of the maker
`void SpawnEntityAtEntityOrigin(handle entity)` | Create an entity at the location of a specified entity instance.
`void SpawnEntityAtLocation(Vector origin, Vector orientation)` | Create an entity at a specified location and orientation, orientation is Euler angle in degrees (pitch, yaw, roll).
`void SpawnEntityAtNamedEntityOrigin(string targetname)` | Create an entity at the location of a named entity. If multiple entities have the same name, only the one with the lowest entity index will be targeted.


### CPointTemplate
Extends [CBaseEntity](#CBaseEntity)

Script handle class for [point_template][vdc:Point_template].

#### Hooks
`table PreSpawnInstance(string entityClass, string entityName)`

If this is defined, it will be called right before the entity is created, and any keyvalues returned will be assigned to the entity.

```js
function PreSpawnInstance( entityClass, entityName )
{
	local keyvalues =
	{ 
		rendercolor = "0 255 0",
		targetname = "mySpawnedEntity"
	}

	return keyvalues
}
```

`void PostSpawn(table entities)`

Called after the entities are spawned. A table with the handles of the spawned entities indexed by name is passed to the function. Could use this to connect outputs or do whatever needs to be done after the entity was created.

PostSpawn() will not be called unless the PreSpawnInstance() function is also defined in the script.

```js
function PostSpawn( entities )
{
	foreach( targetname, handle in entities )
	{
		printl( targetname + ": " + handle )
	}
}
```

##### Example
Spawned entities can be accessed synchronously in script by using an entity maker. The following generalised example creates a global `SpawnMyEntity()` function which spawns and returns the templated entity. It can be modified to support multiple templated entities.

```js
m_hSpawnedEntity <- null;
m_KeyValues <- null;

m_hSpawner <- Entities.CreateByClassname( "env_entity_maker" );
m_hSpawner.__KeyValueFromString( "EntityTemplate", self.GetName() );

function PreSpawnInstance( classname, targetname )
{
	return m_KeyValues;
}

function PostSpawn( entities )
{
	foreach ( targetname, entity in entities )
	{
		m_hSpawnedEntity = entity;
		break;
	}
}

::SpawnMyEntity <- function( keyvalues = null )
{
	m_KeyValues = keyvalues;
	m_hSpawner.SpawnEntity();
	return m_hSpawnedEntity;
}.bindenv(this)
```

Spawn templated entities from any script.

```js

local ent = SpawnMyEntity( {
	rendercolor = Vector( RandomInt(0, 255), RandomInt(0, 255), RandomInt(0, 255) )
} )

printl( ent )
```


### CSceneEntity
Extends [CBaseEntity](#CBaseEntity)

#### Methods
Signature | Description
-- | --
`void AddBroadcastTeamTarget(int index)` | Adds a team (by index) to the broadcast list.
`float EstimateLength()` | Returns length of this scene in seconds.
`handle FindNamedEntity(string reference)` | given an entity reference, such as !target, get actual entity from scene object.
`bool IsPaused()` | If this scene is currently paused.
`bool IsPlayingBack()` | If this scene is currently playing.
`bool LoadSceneFromString(string sceneName, string scene)` | Given a dummy scene name and a vcd string, load the scene.
`void RemoveBroadcastTeamTarget(int index)` | Removes a team (by index) from the broadcast list.


### CTriggerCamera
Extends [CBaseEntity](#CBaseEntity)

#### Methods
Signature | Description
-- | --
`int GetFov()` | Get cameras current Field Of View setting as integer.
`void SetFov(int fov, float rate)` | Set cameras current FOV in integer degrees and FOV change rate as float.

#### Hooks
`void ScriptStartCameraShot(string shotType, handle sceneEntity, handle actor1, handle actor2, float duration)`

Called from SceneEntity in response to a CChoreoEvent::CAMERA sent from a VCD.


### CFuncTrackTrain
Extends [CBaseEntity](#CBaseEntity)

#### Methods
Signature | Description
-- | --
`Vector GetFuturePosition(float x, float speed)` | Get a position on the track x seconds in the future.


### CHostage
Extends [CBaseEntity](#CBaseEntity)

#### Methods
Signature | Description
-- | --
`bool IsBeingCarried()` | Get whether the hostage is currently being carried or not. 


### CGameCoopMissionManager
Extends [CBaseEntity](#CBaseEntity)

#### Methods
Signature | Description
-- | --
`int GetWaveNumber()` | Get the number of waves the players have completed.


### CEntities
Script instance: `Entities`

An interface to find and iterate over the script handles for the entities in play. 

To iterate over a set of entities, pass `null` to the previous argument in the appropriate method to start an iteration, or reference to a previously found entity to continue a search.

The following are two equivalent examples and iterate over all weapons on the map:

```js
local ent = null;
while ( ent = Entities.FindByClassname(ent, "weapon_*") )
{
	// ...
}
```

```js
for (local ent; ent = Entities.FindByName(ent, "weapon_*"); )
{
	// ...
}
```

* The variable name `ent` is arbitrary.
* Indeed, we mean "=" and not "==" in the loop conditions! The loops end if `ent` becomes `null`, which happens when no matching entities have an [entity index][vdc:Entity_index] higher to the one in previous parameter.
* Semicolons are optional, except in the header of the `for` statement.
* The string parameters of the `FindBy...` functions support the wildcard star `*`. In the above example, `FindByClassname` only returns either a handle of an entity whose classname begins with "`weapon_`" or it returns `null`.

#### Methods
Signature | Description
-- | --
`handle CreateByClassname(string classname)` | Creates an entity by [classname][vdc:Classname] with the initial origin `(0,0,0)`. {{note|The classname keyvalue of an entity can be manipulated and does not necessarily reflect its code class. Also, there are entities that have a different classname than the one they are created with.}}
`handle FindByClassname(handle previous, string classname)` | Find entities by the value of their `classname` keyvalue.
`handle FindByClassnameNearest(string class, Vector origin, float radius)` | Find the entity by the value of its `classname` keyvalue nearest to the specified `origin`.
`handle FindByClassnameWithin(handle previous, string classname, Vector origin, float radius)` | Find entities by the value of their `classname` keyvalue within a `radius` around an `origin`.
`handle FindByModel(handle previous, string modelname)` | Find entities by the value of their `model` keyvalue. {{tip|Useful to distinguish between entities with an identical classname keyvalue, for example {{ent|weapon_mp7}} and {{ent|weapon_mp5sd}}, see [Category: CS:GO Weapons][vdc:Manipulating_Weapons].}}
`handle FindByName(handle previous, string targetname)` | Find entities by the value of their [`targetname`][vdc:Targetname] keyvalue.
`handle FindByNameNearest(string targetname, Vector origin, float radius)` | Find entities by the value of their `targetname` keyvalue nearest to a point.
`handle FindByNameWithin(handle previous, string targetname, Vector origin, float radius)` | Find entities by the value of their `targetname` keyvalue within a radius.
`handle FindByTarget(handle previous, string target)` | Find entities by the value of their `target` keyvalue.
`handle FindInSphere(handle previous, Vector origin, float radius)` | Find entities within a `radius` around an `origin`.
`handle First()` | Returns the first entity, typically [worldspawn][vdc:Worldspawn]. Equivalent to `Entities.Next(null)`
`handle Next(handle previous)` | At the given reference of a previously-found entity, returns the next one after it in the list.
`bool IsValid()` | Whether the handle belongs to a valid entity.


### Convars
Script instance: `Convars`

An interface for getting and setting convars on the server.

#### Methods
Signature | Description
-- | --
`number\|string\|null GetValue(string convar)` | Returns the convar as a float. May return null if no such convar.
`string\|null GetStringValue(string convar)` | Returns the convar as a string. May return null if no such convar.
`void SetValue(string convar, number\|string\|null value)` | Sets the value of the convar to a given value. Pass null to set a value to default.
`string\|null GetClientValue(int client_index, string convar)` | Returns the convar value for the clientIndex as a string. Only works with client convars with the FCVAR_USERINFO flag.
`void ExecuteCommand(string command)` | Executes the console command.


### CGameEvents
Script instance: `GameEvents`

An interface for operating subscriptions to game events.

#### Methods
Signature | Description
-- | --
`void AddListener(string name, string\|table identifier, EventCallback callback)` | Subscribe to a game event using unique identifier (table will be used as a scope in callback).
`void RemoveListener(string name, string\|table identifier)` | Unsubscribe a specific listener using its identifier.
`void RemoveAllListeners(string name)` | Unsubscribe all listeners from event.

* `table EventData`
	* `string _event_name`
	* `int _event_id`
	* `string|table _event_identifier`
	* `any param1`
	* `any param2` ...

* `bool EventCallback(EventData params)` - supports weak references.


### CPlayerVoiceListener
* Broken! This class is implemented in CS:GO, but the required `PlayerVoiceListener` instance is not.

#### Methods
Signature | Description
-- | --
`float GetPlayerSpeechDuration(int playerIndex)` | Returns the number of seconds the player has been continuously speaking.
`bool IsPlayerSpeaking(int playerIndex)` | Returns whether the player specified is speaking.
`bool IsValid()` | Whether the handle belongs to a valid entity.


### CScriptKeyValues
Script handle representation of a models [$keyvalues][vdc:$keyvalues] block.
Sub keys are instances of the same class.

#### Methods
Signature | Description
-- | --
`constructor` | 
`CScriptKeyValues FindKey(string key)` | Find a sub key by the key name.
`CScriptKeyValues GetFirstSubKey()` | Return the first sub key object.
`bool GetKeyBool(string key)` | Return the key value as a bool.
`float GetKeyFloat(string key)` | Return the key value as a float.
`int GetKeyInt(string key)` | Return the key value as an integer.
`string GetKeyString(string key)` | Return the key value as a string.
`CScriptKeyValues GetNextKey()` | Return the next neighbor key object to the one the method is called on.
`bool IsKeyEmpty(string key)` | Returns true if the named key has no value.
`bool IsValid()` | Whether the handle belongs to a valid key.
`void ReleaseKeyValues()` | Releases the contents of the instance.


### CCallChainer
'CCallChainer' objects collect all functions with a matching prefix in a given scope, then inserts it all into the `chains` table with the prefix removed. All collected unprefixed functions can then be called in a chain using the class's `Call()` method, given the method's event argument matches the functions' name.

Whenever a 'CCallChainer' object is created, a function named `Dispatch` followed by its given prefix will also be created, which  the class binds the environment of its `Call()` method to.

#### Methods
Signature | Description
-- | --
`constructor(string functionPrefix, table scope = null)` | Creates a CCallChainer object that'll collect functions that have a matching prefix in the given scope.
`void PostScriptExecute()` | Search for all non-native functions with matching prefixes, then push them into the `chains` table.
`bool Call(string event, any ...)` | Find an unprefixed function name in the `chains` table and call it with the given arguments.

#### Members
Name | Description
-- | --
`table chains` | Contains names of unprefixed functions, each with an array of functions to call.
`string prefix` | Prefix that functions should have to be added into the `chains` table. Set by the constructor.
`table scope` | If set, seek functions in this scope instead. Set by the constructor.


### CSimpleCallChainer
Intended to be simpler to use than [CCallChainer](#CCallChainer), the class 'CSimpleCallChainer' holds only a single chain of functions inside an array instead of multiple inside a table. As such, its `Call()` method does not need a function's name.

This class is also used internally by these [CBaseEntity](#CBaseEntity) hooks: `Precache()` and `OnPostSpawn()`.

#### Methods
Signature | Description
-- | --
`constructor(string functionPrefix, table scope = null, exactMatch = false)` | Creates a CSimpleCallChainer object that'll collect functions that have a matching prefix in the given scope, unless it seek for an exact name match.
`void PostScriptExecute()` | Begin searching for all non-native functions with matching prefixes, then push them into the `chain` array.
`bool Call(any ...)` | Call all functions inside the `chain` array with the given arguments.

#### Members
Name | Description
-- | --
`array chain` | All functions to be called by the `Call()` method.
`bool exactMatch` | If set, names of non-native functions and `prefix` must be an exact match.  Set by the constructor.
`string prefix` | Prefix that functions should have to be added into the `chain` array. Set by the constructor.
`table scope` | If set, seek functions in this scope instead. Set by the constructor.


### LateBinder
Late binding: allows a table to refer to parts of itself, it's children, it's owner, and then have the references fixed up after it's fully parsed.
```js
// Usage:
lateBinder <- LateBinder();
lateBinder.Begin( this );

Test1 <-
{   
	Foo = 1
}   

Test2 <-
{   
	FooFoo = "I'm foo foo"
	BarBar = "@Test1.Foo"
	SubTable = { boo = [ bah, "@Test2.FooFoo", "@Test1.Foo" ], booboo2 = { one = bah, two = "@Test2.FooFoo", three = "@Test1.Foo" } }
	booboo = [ bah, "@Test2.FooFoo", "@Test1.Foo" ]
	booboo2 = { one = bah, two = "@Test2.FooFoo", three = "@Test1.Foo" }
	bah = wha
}

lateBinder.End();
delete lateBinder;
```

When End() is called, all of the unresolved symbols in the tables and arrays will be resolved, any left unresolved will become a string prepended with '~', which later code can deal with.

#### Methods
Signature | Description
-- | --
`void Begin( table target, bool log = false )` | 
`void End()` | 
`void HookRootMetamethod( string name, any value )` | 
`void UnhookRootMetamethod( string name )` | 
`void EstablishDelegation( table parentTable, table childTable )` | 
`void RemoveDelegation( table childTable )` | 
`bool Resolve( table lookupTable, table\|array subTableOrArray, bool throwException = false )` | 
`void Log( string string )` | 

#### Members
Name | Description
-- | --
`table m_targetTable` | 
`array m_fixupSet` | 
`array m_bindNamesStack` | 
`bool m_log` | 
`int m_logIndent` | 

### regexp
The built-in [Squirrel class](http://squirrel-lang.org/doc/sqstdlib2.pdf#Regexp%20class) for regular expressions.

#### Methods
Signature | Description
-- | --
`constructor()` | 
`[table] capture(str, [start])` | Returns an array of tables containing two indexes("begin" and "end")of the first match of the regular expression in the string str. An array entry is created for each captured sub expressions. If no match occurs returns null. The search starts from the index start of the string, if start is omitted the search starts from the beginning of the string. 
`bool match(str)` | Returns a true if the regular expression matches the string str, otherwise returns false. 
`table search(str, [start])` | Returns a table containing two indexes("begin" and "end") of the first match of the regular expression in the string str, otherwise if no match occurs returns null. The search starts from the index start of the string, if start is omitted the search starts from the beginning of the string. 
`subexpcount` | 


### Vector
Squirrel equivalent of the cpp Vector class.

Three-dimensional vector.

Has overloaded operations for the following:
* `Vector * number`
* `Vector + Vector`
* `- Vector`
* `clone Vector`
* `Vector[0 | 1 | 2]`
* `Vector['x' | 'y' | 'z']`
* `foreach(idx,val in Vector)`

#### Methods
Signature | Description
-- | --
`constructor(float x = 0, float y = 0, float z = 0)` | Creates a new vector with the specified Cartesian coordinates.
`bool IsValid()` | Checks if the vector's components (x, y, z) are all valid floating-point numbers, not infinite or NaN (Not a Number).
`bool IsZero()` | Checks if a vector's components (x, y, z) are all equal to zero.
`float Cross(Vector factor)` | The [vector product][wiki:Cross product] of two vectors. Returns a vector orthogonal to the input vectors.
`float Dot(Vector factor)` | The [scalar product][wiki:Dot product] of two vectors. 
`float Length()` | Length of the vector.
`float LengthSqr()` | Length of the vector squared. Cheaper than the above method.
`float Length2D()` | Returns the length of the vector on the x-y plane.
`float Length2DSqr()` | Returns the square of the length of the vector on the x-y plane. Cheaper than the above method.
`Vector Negate()` | Inverts the direction of the vector, changing its components to their respective negatives.
`float Norm()` | Normalises the vector, returns the vector length.
`Vector Normalized()` | Returns a normalized copy of the vector.
`string ToKVString()` | Returns a string without separations commas.
`QAngle ToQAngle()` | Returns a QAngle representation.
`Vector2D ToVector2D()` | Returns a new Vector2D out of vector's x, y coordinates.
`array ToArray()` | Returns a new array[3].

#### Members
Name | Description
-- | --
`float x` | Cartesian X axis.
`float y` | Cartesian Y axis.
`float z` | Cartesian Z axis.


### Vector4D
Squirrel equivalent of the cpp Vector4D class.

Four-dimensional vector.

Has overloaded operations for the following:
* `Vector4D + Vector4D`
* `Vector4D - Vector4D`
* `Vector4D * Vector4D`
* `Vector4D / Vector4D`
* `Vector4D * number`
* `Vector4D / number`
* `- Vector4D`
* `clone Vector4D`
* `Vector4D[0 | 1 | 2 | 3]`
* `Vector4D['x' | 'y' | 'z' | 'w']`
* `foreach(idx,val in Vector4D)`

#### Methods
Signature | Description
-- | --
`constructor(float x = 0, float y = 0, float z = 0, float w = 0)` | Creates a new vector with the specified coordinates.
`bool IsValid()` | Checks if the vector's components (x, y, z) are all valid floating-point numbers, not infinite or NaN (Not a Number).
`bool IsZero()` | Checks if a vector's components (x, y, z) are all equal to zero.
`Vector4D Negate()` | Inverts the direction of the vector, changing its components to their respective negatives.
`Vector4D Normalized()` | Returns a normalized copy of the vector.
`float Length()` | Length of the vector.
`float LengthSqr()` | Length of the vector squared. Cheaper than the above method.
`float Dot(Vector4D factor)` | The [scalar product][wiki:Dot product] of two Vector4D.
`float Norm()` | Normalises the vector, returns the vector length.
`Vector ToVector3D()` | Returns a new Vector out of vector's x, y, z coordinates.
`Vector2D ToVector2D()` | Returns a new Vector2D out of vector's x, y coordinates.
`string ToKVString()` | Returns a string without separations commas.
`array ToArray()` | Returns a new array[4].

#### Members
Name | Description
-- | --
`float x` | X axis.
`float y` | Y axis.
`float z` | Z axis.
`float w` | W axis.


### QAngle
Squirrel equivalent of the cpp QAngle class.

Represents pitch, yaw, and roll angles.

Has overloaded operations for the following:
* `QAngle + QAngle`
* `QAngle - QAngle`
* `QAngle * number`
* `QAngle / number`
* `- QAngle`
* `clone QAngle`
* `QAngle[0 | 1 | 2]`
* `QAngle['x' | 'y' | 'z']`
* `foreach(idx,val in QAngle)`

#### Methods
Signature | Description
-- | --
`constructor(float x = 0, float y = 0, float z = 0)` | Creates a new QAngle with the specified angles.
`bool IsValid()` | Checks if the components (x, y, z) are all valid floating-point numbers, not infinite or NaN (Not a Number).
`float Pitch()` | Returns the pitch angle in degrees.
`float Roll()` | Returns the roll angle in degrees.
`float Yaw()` | Returns the yaw angle in degrees.
`Vector Forward()` | Returns the forward Vector of the angles.
`Vector Left()` | Returns the left Vector of the angles.
`Vector Up()` | Returns the up Vector of the angles.
`Vector ToVector()` | Returns a Vector representation.
`Quaternion ToQuat()` | Returns a Quaternion representation.
`string ToKVString()` | Returns a string without separations commas.
`array ToArray()` | Returns a new array[3].

#### Members
Name | Description
-- | --
`float x` | Pitch in degrees.
`float y` | Roll in degrees.
`float z` | Yaw in degrees.


### Quaternion
Squirrel equivalent of the cpp Quaternion class.

Represents rotations and orientations in 3D space.

Has overloaded operations for the following:
* `Quaternion + Quaternion`
* `Quaternion - Quaternion`
* `Quaternion * Quaternion`
* `Quaternion / Quaternion`
* `Quaternion * number`
* `Quaternion / number`
* `clone Quaternion`
* `Quaternion[0 | 1 | 2 | 3]`
* `Quaternion['x' | 'y' | 'z' | 'w']`
* `foreach(idx,val in Quaternion)`

#### Methods
Signature | Description
-- | --
`constructor(float x = 0, float y = 0, float z = 0, float w = 0)` | Creates a new Quaternion with the specified values.
`bool IsValid()` | Checks if the components are all valid floating-point numbers, not infinite or NaN (Not a Number).
`bool Invert()` | Returns an inverted copy of the Quaternion.
`float Norm()` | Normalises the Quaternion, returns its length.
`Quaternion Normalized()` | Returns a normalized copy of the Quaternion.
`float Dot(Quaternion factor)` | The [scalar product][wiki:Dot product] of two Quaternion.
`QAngle ToQAngle()` | Returns a QAngle.
`string ToKVString()` | Returns a string without separations commas.
`array ToArray()` | Returns a new array[4].

#### Members
Name | Description
-- | --
`float x` | X axis.
`float y` | Y axis.
`float z` | Z axis.
`float w` | W axis.


### VMatrix
Squirrel equivalent of the cpp VMatrix class.

4x4 transformation matrix for representing rotations, translations, and scaling.

Has overloaded operations for the following:
* `VMatrix + VMatrix`
* `VMatrix - VMatrix`
* `VMatrix * VMatrix`
* `VMatrix / VMatrix`
* `VMatrix * number`
* `VMatrix / number`
* `- VMatrix`
* `clone VMatrix`
* `VMatrix[0-15]`
* `foreach(idx,val in VMatrix)`

#### Methods
Signature | Description
-- | --
`constructor(float v1 = 0, float v2 = 0, ..., float v16 = 0)` | Creates a new matrix with the specified values.
`bool IsValid()` | Checks if the components are all valid floating-point numbers, not infinite or NaN (Not a Number).
`float Get(int i, int j)` | 
`void Set(int i, int j, float value)` | 
`Vector GetForward()` | Returns the forward component of the matrix.
`Vector GetLeft()` | Returns the left component of the matrix.
`Vector GetUp()` | Returns the up component of the matrix.
`Vector GetTranslation()` | Returns the translation component of the matrix.
`void SetForward(Vector forward)` | Sets the forward component of the matrix.
`void SetLeft(Vector left)` | Sets the left component of the matrix.
`void SetUp(Vector up)` | Sets the up component of the matrix.
`void SetTranslation(Vector translation)` | Sets the translation component of the matrix.
`void Negate()` | 
`void Norm()` | 
`VMatrix Normalized()` | 
`bool InverseGeneral()` | Inverts the matrix if possible, returning true if successful.
`float Dot(VMatrix factor)` | The [scalar product][wiki:Dot product] of two matrices.
`array ToArray()` | Returns a new array[16].
`array[4] To4DArray()` | Returns a new four-dimensional array out of matrix values.


### Color
Squirrel equivalent of the cpp Color class.

Basic handler for an RBGA set of colors.

#### Methods
Signature | Description
-- | --
`constructor(int a = 0, int g = 0, int b = 0, int a = 255)` | Creates a new Color with the specified parameters.
`string ToRGBAString()` | Returns a string without separations commas.
`string ToRGBString()` | Returns a string without separations commas.
`array ToArray()` | Returns a new array[4].

#### Members
Name | Description
-- | --
`int r` | Red.
`int g` | Green.
`int b` | Blue.
`int a` | Alpha.


## Global functions
### Printing and drawing

Signature | Description
-- | --
`void DebugDrawBox(vector origin, vector mins, vector maxs, int r, int g, int b, int alpha, float duration)` | Draw a debug overlay box in the specified color for the specified duration with two corners being `origin + mins` and `origin + maxs`. The `alpha` is the fill rate (0-255). Set duration to 0 if drawn every tick.
`void DebugDrawBoxAngles(Vector origin, Vector mins, Vector maxs, Vector angles, int r, int g, int b, int alpha, float duration)` | Draw a debug overlay box with angles in the specified color for the specified duration with two corners being `origin + mins` and `origin + maxs` + `angles`. The `alpha` is the fill rate (0-255). Set duration to 0 if drawn every tick.
`void DebugDrawLine(Vector start, Vector end, int r, int g, int b, bool noDepthTest, float duration)` | Draw a debug line between the points `start` and `end` in the specified color for the specified duration. Set duration to 0 if drawn every tick.
`void Msg(string fmtstr, ...)` | Equivalent to `print`, supports string formatting
`void Info(string fmtstr, ...)` | 
`void Warning(string fmtstr, ...)` | 
`void Error(string fmtstr, ...)` | 
`void ColorMsg(Color clr, string fmtstr, ...)` | 
`void DevMsg(string fmtstr, ...)` | 
`void DevWarning(string fmtstr, ...)` | 
`void print(string message)` | Prints the given message to the developer console.
`void printl(string message)` | Prints the given message to the developer console with newline. Equivalent to `print(message + "\n")`
`void ScriptPrintMessageCenterAll(string message)` | Prints an alert message in the center of the screen to all players.
`void ScriptPrintMessageCenterAllWithParams(string message, string param1, string param2, string param3)` | Prints an alert message in the center print method to all players. Needs to pass token/message.
`void ScriptPrintMessageCenterTeam(int, string)` | Prints an alert message in the center of the screen to the specified [team](#Team Index).
`void ScriptPrintMessageChatAll(string message)` | Prints a message in chat to all players.
`void ScriptPrintMessageChatTeam(int team, string message)` | Prints a message in chat to the specified team. {{Warning|Game crashes for other team numbers than the above!}}
`void ShowMessage(string)` | Print a hud message on all clients. {{Note|Uses localized strings as found in `/scripts/titles.txt`}}
`void __DumpScope(int indentation, table scope)` | Dumps the contents of scope.


### Training Course

Signature | Description
-- | --
`int ScriptGetBestTrainingCourseTime()` | Gets the player's best time for completing the timed course.
`bool ScriptGetPlayerCompletedTraining()` | Returns true if the player has completed the initial portion of the training map.
`int ScriptGetValveTrainingCourseTime()` | Gets Valve's best time for completing the timed course.
`void ScriptHighlightAmmoCounter()` | Sends an event that is just used by the instructor system to show a hint highlighting the ammo counter.
`void ScriptSetBestTrainingCourseTime(int time)` | Sets the player's best time for completing the timed course.
`void ScriptSetMiniScoreHidden(bool hide)` | Toggles the visibility of the miniscoreboard hud element.
`void ScriptSetPlayerCompletedTraining(bool completed)` | Sets whether the player has completed the initial portion of the training map.
`void ScriptSetRadarHidden(bool hide)` | Toggles the visibility of the radar hud element.
`void ScriptShowExitDoorMsg()` | Shows a message box in trainign when the player exits through the exit door
`void ScriptShowFinishMsgBox()` | Shows a message box to let players know what to do next after finishing the training course.
`void ScriptTrainingGivePlayerAmmo()` | Refills ammo to max for all weapons the player has (only works in training).


### [Creating a Co-op Strike Map][vdc:Co-op Strike]

Signature | Description
-- | --
`void ScriptCoopCollectBonusCoin()` | Marks one of the [bonus coins][vdc:Item coop coin] as collected.
`void ScriptCoopGiveC4sToCTs(int)` | Will give the number of specified [C4][vdc:Weapon_c4]s to all alive CT players.
`int ScriptCoopMissionGetMissionNumber()` | Gets the mission number for the current map - maps can have multiple missions on them.
`void ScriptCoopMissionRespawnDeadPlayers()` | Respawns players only.
`void ScriptCoopMissionSetDeadPlayerRespawnEnabled(bool)` | Controls whether player respawns can happen.
`void ScriptCoopMissionSetNextRespawnIn(float, bool)` | Set the next respawn wave to happen in this many seconds.
`void ScriptCoopMissionSpawnFirstEnemies(int)` | Spawns the first wave of enemies in coop.
`void ScriptCoopMissionSpawnNextWave(int)` | Tells the next wave of enemies to spawn in coop.  Also respawns player.
`void ScriptCoopResetRoundStartTime()` | Resets the round time and starts the mission.
`void ScriptCoopSetBotQuotaAndRefreshSpawns(int)` | Sets the [bot quota][vdc:bot_quota] considering the # of players connected and refreshes the spawns.
`void ScriptCoopExtendRoundDurationTime(float)` | Extends the round time after checkpoint during the mission.
`void ScriptCoopToggleEntityOutlineHighlights(bool)` | Highlights all dropped weapons for players, or removes all highlights.
`void ScriptMissionResetDangerZones()` | Resets all danger zone entities.
`void ScriptMissionCreateAndDetonateDangerZone(Vector, Vector)` | Creates and detonates a danger zone at the given location moving towards target location.


### Premier Mode

Signature | Description
-- | --
`void ScriptLobbyMapVetoFinished(string mapname, bool, bool, string)` | Switch to the selected map after lobby map veto finished.


### Math

The built-in [Squirrel math library](http://squirrel-lang.org/doc/sqstdlib2.pdf#page=15).

Signature | Description
-- | --
`int abs(float x)` | Returns the absolute value of `x` as an integer.
`float acos(float x)` | Returns the arccosine of `x`.
`float asin(float x)` | Returns the arcsine of `x`.
`float atan(float x)` | Returns the arctangent of `x`.
`float atan2(float x, float y)` | Returns the arctangent of `x/y`.
`float ceil(float x)` | Returns a float value representing the smallest integer that is greater than or equal to `x`.
`float cos(float x)` | Returns the cosine of `x`.
`float exp(float x)` | Returns the exponential value (`e^x`) of the float parameter `x`.
`float fabs(float x)` | Returns the absolute value of `x` as a float.
`float floor(float x)` | Returns a float value representing the largest integer that is less than or equal to `x`.
`float log(float x)` | Returns the natural logarithm of `x`.
`float log10(float x)` | Returns the logarithm base-10 of `x`.
`float pow(float x, float y)` | Returns `x` raised to the power of `y`.
`int rand()` | Returns a pseudorandom integer in the range 0 to `RAND_MAX`.
`float sin(float x)` | Returns the sine of `x`.
`float sqrt(float x)` | Returns the square root of `x`.
`void srand(float seed)` | Sets the starting point for generating a series of pseudorandom integers.
`float tan(float x)` | Returns the tangent of `x`.

##### Added with Parabellum
Signature | Description
-- | --
`number min(number x)` | Returns the smaller of the given values.
`number max(number x)` | Returns the greater of the given values.
`number clamp(number x, number y)` | Returns a value limited to a specified range, returning the value if it's within the range, or the nearest range boundary if it's outside.
`bool isfinite(float x)` | Checks if a given floating-point number is finite, meaning it is neither infinite nor NaN (Not a Number).
`bool isnan(float x)` | Checks if a floating-point number is NaN (Not a Number).

### Tracing
Signature | Description
-- | --
`TraceResult TraceRay({ Vector startpos, Vector endpos, handle ignore = null, FilterEntityCallback callback = null, int mask = MASK_VISIBLE_AND_NPCS, ETraceType type = TRACE_EVERYTHING } options)` | 
`TraceResult TraceHull({ Vector startpos, Vector endpos, Vector hullmin, Vector hullmax, handle ignore = null, FilterEntityCallback callback = null, int mask = MASK_VISIBLE_AND_NPCS, ETraceType type = TRACE_EVERYTHING } options)` | 
`void EnumerateEntities({ Vector startpos, Vector endpos, EnumerateCallback callback, EPartitionFlags flags = PARTITION_ENGINE_SOLID_EDICTS } options)` | 
`void EnumerateEntitiesHull({ Vector startpos, Vector endpos, Vector hullmin, Vector hullmax, EnumerateCallback callback, EPartitionFlags flags = PARTITION_ENGINE_SOLID_EDICTS } options)` | 
`void EnumerateEntitiesAtPoint({ Vector pos, EnumerateCallback callback, EPartitionFlags flags = PARTITION_ENGINE_SOLID_EDICTS } options)` | 
`void EnumerateEntitiesInBox({ Vector mins, Vector maxs, EnumerateCallback callback, EPartitionFlags flags = PARTITION_ENGINE_SOLID_EDICTS } options)` | 
`void EnumerateEntitiesSphere({ Vector center, float radius, EnumerateCallback callback, EPartitionFlags flags = PARTITION_ENGINE_SOLID_EDICTS } options)` | 

* `table TraceResult`
	* `float fraction`
	* `bool hit`
	* `handle enthit`
	* `bool allsolid`
	* `Vector startpos`
	* `Vector endpos`
	* `bool startsolid`
	* `Vector plane_normal`
	* `float plane_dist`
	* `string surface_name`
	* `int surface_flags`
	* `int surface_props`

* `bool EnumerateCallback(handle entity)`
* `bool FilterEntityCallback(handle entity)`

### Other
Signature | Description
-- | --
`void Assert(exp, string message = null)` | Throws an exception if exp equates to false, optionally with message.
`handle CreateProp(string classname, Vector origin, string model, int animation)` | Create a prop with the specified class and model. Both [prop_physics][vdc:Prop_physics], [prop_dynamic][vdc:Prop_physics] as well as some other entity classes with models work. Does not precache the model.
`CSceneEntity CreateSceneEntity(string scene)` | Create a scene entity to play the specified scene [.vcd file][vdc:VCD].
`void DispatchParticleEffect(string particle, Vector position, Vector orientation)` | Dispatches a one-off particle system. See [List of CS:GO Particles][vdc:List of CS:GO Particles]. Does not work if the particle is not precached.{{how}} {{note|Looped animations will stay until the round is reset.}}
`bool DoIncludeScript(string filename, table scope)` | Execute the script file `"csgo/scripts/vscripts/" + filename` in the scope of `scope`. The extension `.nut` can be omitted. Returns true if the script was found and executed, otherwise false.
`bool IncludeScript(string filename, table scope = null)` | Execute the script file `"csgo/scripts/vscripts/" + filename` in the scope of `scope`, `this` by default. The extension `.nut` can be omitted. Returns true if the script was found and executed, otherwise false.
`void DoEntFire(string target, string action, string value, float delay, handle activator, handle caller)` | Generate an entity [I/O][vdc:I/O] event.
`void EntFire(string target, string action, string value = "", float delay = 0.0, handle activator = null)` | Generate an entity I/O event.
`void EntFireByHandle(handle target, string action, string value, float delay, handle activator, handle caller)` | Generate an entity I/O event.
`float FrameTime()` | Get the time spent on the server in the last frame.
`float TickInterval()` | Returns tick interval.
`int TickCount()` | Returns current tick.
`int GetDeveloperLevel()` | Gets the level of the developer mode. Equivalent to `developer()`.
`string GetMapName()` | Get the name of the map, e.g. `"de_dust2"`.
`bool LoopSinglePlayerMaps()` | Returns the boolean value of the ConVar `loopsingleplayermaps`, i.e. whether the single player maps are run in a continuous loop.
`void PrintHelp(string string = "*", bool exact = false)` | Output help for script functions, optionally with a search string.
`float RandomFloat(float min, float max)` | Generate a random floating point number within a range, inclusive.
`int RandomInt(int min, int max)` | Generate a random integer within a range, inclusive.
`void RecordAchievementEvent(string, int)` | Records achievement event or progress.
`void RetrieveNativeSignature(string nativeFunction)` | 
`int ScriptGetGameMode()` | Gets the current [game mode][vdc:Game_mode].
`int ScriptGetGameType()` | Gets the current [game type][vdc:Game_type].
`int ScriptGetRoundsPlayed()` | Get the number of rounds that any team has won so far. {{Warning | Drawn rounds are not counted, except they were ended using a [game_round_end][vdc:Game_round_end] entity.}}
`bool ScriptIsLocalPlayerUsingController()` | Returns whether the player is playing with a controller or not.
`bool ScriptIsWarmupPeriod()` | Is it warmup or not.
`void SendToConsole(string command)` | Send a string to the console as a client command. The command is executed through the local player or listen server host. If no player is found, this function will only print the developer message `Cannot execute "<command>", no player` in the console.
`void SendToConsoleServer(string command)` | Send a string that gets executed on the server as a ServerCommand using [whitelistcmd][vdc:Whitelistcmd]. Commands or ConVars that are not whitelisted are not executed or changed.
`float Time()` | Get the current server time in seconds.
`float TraceLine(Vector start, Vector end, handle ignore)` | Given 2 points and an entity to ignore, returns fraction along line that only hits world.
`float TraceLinePlayersIncluded(Vector start, Vector end, handle ignore)` | Given 2 points and entity to ignore, returns fraction along line that hits world, models, players and NPCs. {{Note| Blocking entities are not limited to [player][vdc:Player], almost everything will block it.}}
`string UniqueString(string suffix = "")` | Generate a string guaranteed to be unique across the life of the script VM, with an optional root string. Useful for adding data to tables when not sure what keys are already in use in that table. Equivalent to `DoUniqueString(suffix)`.
`string DoUniqueString(string suffix)` | Generate a string guaranteed to be unique across the life of the script VM, with an optional root string. Useful for adding data to tables when not sure what keys are already in use in that table.
`void __ReplaceClosures(function script, table scope)` | Internal function called in `script_reload_` server commands.

##### Added with Parabellum
Signature | Description
-- | --
`handle GameRules()` | Retrieve gamerules proxy entity.
`handle PlayerResource()` | Retrieve player resource entity.
`handle Ent(int entindex)` | Retrieve entity from index.
`handle GetPlayerFromUserID(int userid)` | Retrieve player from user id.
`handle CreateBot(int team)` | Spawn a bot.
`bool IsLookingTowards(Vector src, QAngle dir, Vector dst, float cosTolerance)` | Return true if our view direction is pointing at the given target, within the cosine of the angular tolerance.
`handle GetListenServerHost()` | Get the local player on a listen server.

### built-in [array](http://squirrel-lang.org/doc/squirrel2.html#d0e2921)
Signature | Description
-- | --
`any find(any value)` | Performs a linear search for the value in the array. Returns the index of the value if it was found null otherwise.

## Scheduler

### Class `Scheduler`
#### Static methods
Signature | Description
-- | --
`Timer Timeout(float delay, CallbackFn callback[, string identifier = null])` | Execute `callback` once after `delay` seconds.
`Timer Interval(float delay, CallbackFn callback[, string identifier = null])` | Execute `callback` indefinitely every `delay` seconds.
`Timer IntervalTimes(float delay, int times, CallbackFn callback[, string identifier = null])` | Execute `callback` specified amount of times every `delay` seconds.
`Timer FindTimer(string identifier)` | Returns a timer that matches identifier.

### Class `Timer`
#### Methods
Signature | Description
-- | --
`string _tostring()` | 
`string _typeof()` | 
`float GetTimeLeft()` | Returns time left until next trigger.
`void ConvertToInterval([int repetitions = -1])` | Force timer to fire indefinitely.
`void Adjust(float delay[, CallbackFn callback[, int repetitions = -1]])` | Set each or individual properties of timer.
`float GetDelay()` | Returns current delay.
`void SetDelay(float delay)` | Sets new delay in seconds.
`int GetTickDelta()` | Returns current delay in ticks.
`void SetTickDelta(int ticks)` | Sets new delay given ticks amount.
`void SetCallback(CallbackFn callback)` | Sets new callback.
`string GetIdentifier()` | Returns current identifier if timer was created using one.
`int GetRepetitions()` | Returns total number of repetitions.
`void SetRepetitions(int repetitions)` | Sets total number of repetitions.
`int GetRepetitionsLeft()` | Returns number of repetitions left.
`void Trigger([bool reset = false])` | Execute timer callback. Pass `true` to reset timer (see `Reset()`).
`void Pause()` | Pause execution of a timer.
`void Unpause()` | Resume execution of a timer.
`void Toggle()` | Toggle pause state.
`void Reset([float newDelay = null])` | Reset timer to trigger in set delay.
`void Start()` | Reset and resume timer.
`void Stop()` | Stop timer and reset.

`bool CallbackFn() [weakref]` - Return `true` for repeating timers to abort execution. Supports weak references.

## File IO

### Class `File`
#### Static methods
Signature | Description
-- | --
`bool exists(string name, string pathid = null)` | 
`FileHandle open(string name, string mode, string pathid = null)` | 
`bool rename(string oldname, string newname, string pathid = null)` | 
`void delete(string name, string pathid = null)` | 
`string read(string name, string pathid = null)` | 
`int write(string name, string contents, string pathid = null)` | 
`bool serialize(any value, string name, string pathid = null)` | 
`any deserialize(string name, string pathid = null)` | 
`bool isdir(string name, string pathid = null)` | 
`void newdir(string name, string pathid = null)` | 
`int time(string name, string pathid = null)` | 
`int size(string name, string pathid = null)` | 

### Class `FileHandle`
#### Methods
Signature | Description
-- | --
`string _tostring()` | 
`string _typeof()` | 
`void close()` | 
`bool bad()` | 
`bool eof()` | 
`any readn(string type)` | 
`int writen(string type, any value, bool term = false)` | 
`string readl()` | 
`int writel(string value)` | 
`void flush()` | 
`int tell()` | 
`void seek(int pos, ESeekType type)` | 
`int size()` | 
`void skip(int bytes)` | 

[vdc:Keyvalue]: https://developer.valvesoftware.com/wiki/Keyvalue "VDC: Keyvalue"
[vdc:I/O]: https://developer.valvesoftware.com/wiki/I/O "VDC: I/O"
[vdc:Angles]: https://developer.valvesoftware.com/wiki/Angles "VDC: angles"
[vdc:Classname]: https://developer.valvesoftware.com/wiki/Classname "VDC: classname"
[vdc:Health]: https://developer.valvesoftware.com/wiki/Health "VDC: health"
[vdc:Player]: https://developer.valvesoftware.com/wiki/Player "VDC: player"
[vdc:$keyvalues]: https://developer.valvesoftware.com/wiki/$keyvalues "VDC: $keyvalues"
[vdc:Targetname]: https://developer.valvesoftware.com/wiki/Targetname "VDC: targetname"
[vdc:Env_entity_maker]: https://developer.valvesoftware.com/wiki/Env_entity_maker "VDC: env_entity_maker"
[vdc:Point_template]: https://developer.valvesoftware.com/wiki/Point_template "VDC: point_template"
[vdc:Entity_index]: https://developer.valvesoftware.com/wiki/Entity_index "VDC: Point_template"
[vdc:Co-op Strike]: https://developer.valvesoftware.com/wiki/Co-op_Strike "VDC: Co-op Strike"
[vdc:Game_mode]: https://developer.valvesoftware.com/wiki/Game_mode "VDC: Game mode"
[vdc:Game_type]: https://developer.valvesoftware.com/wiki/Game_type "VDC: Game type"
[vdc:Whitelistcmd]: https://developer.valvesoftware.com/wiki/Whitelistcmd "VDC: whitelistcmd"
[vdc:List of CS:GO Particles]: https://developer.valvesoftware.com/wiki/List_of_CS:GO_Particles "VDC: List of CS:GO Particles"
[vdc:Manipulating_Weapons]: https://developer.valvesoftware.com/wiki/Category:Counter-Strike:_Global_Offensive_Weapons#Manipulating_Weapons "VDC: Category:Counter-Strike:_Global_Offensive_Weapons#Manipulating_Weapons"

[vdc:Item coop coin]: https://developer.valvesoftware.com/wiki/Item_coop_coin "VDC: item_coop_coin"
[vdc:Weapon_c4]: https://developer.valvesoftware.com/wiki/Weapon_c4 "VDC: weapon_c4"
[vdc:Prop_physics]: https://developer.valvesoftware.com/wiki/Prop_physics "VDC: prop_physics"
[vdc:Game_round_end]: https://developer.valvesoftware.com/wiki/Game_round_end "VDC: Game_round_end"
[vdc:VCD]: https://developer.valvesoftware.com/wiki/VCD "VDC: VCD"
[vdc:bot_quota]: https://developer.valvesoftware.com/wiki/Bot_quota "VDC: bot_quota"

[wiki:Cross product]: http://en.wikipedia.org/wiki/Cross_product
[wiki:Dot product]: http://en.wikipedia.org/wiki/Dot_product
