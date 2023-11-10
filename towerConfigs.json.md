# towerConfigs.json
Contains all the data which defines specific towers.<br>
The Profiler will scan this data and complain about any invalid data it finds. (If that invalid data is important. Sometimes it won't complain about minor things.)

## A tower has three parts
1. **Base**<br>
One for each *Tower Type*.<br>
This specifies a collection of states as a tower, and it lists the hitbox size, what tiles it can be placed on, etc.
2. **Skin**<br>
One for each *Tower State*.<br>
Defines how it looks and animates.
3. **Brain**<br>
One for each *Tower State*.<br>
Defines stats and how it acts.

## Outline of towerConfigs.json
\_BaseOrder: array of tower types in the order they should be registered.<br>
\_AltOrder: array of alt tower types, the order must match \_BaseOrder.<br>
\_Hidden: array of hidden tower types. They are defined in gml, but if you remove them from this list then they will not be registered.<br>
\_Bases: struct of tower bases. For each *tower type*, IE "Dart"<br>
\_Skins: struct of tower skins. For each *tower state*, IE "Dart0", "Dart1"<br>
\_Brains: struct of tower brains. For each *tower state*.<br>

## Bases
These properties specify basic behavior of each *tower type*.

- **validTiles** <br>
	This property sets the tiles in which the tower can be placed.
	Must be specified as an array where: <br>
	1 - Land <br>
	2 - Water <br>
	There are other tiles, but not necessary for tower placing.<br>
- **width/height** <br>
	This property affects how many tiles the tower occupies. Most towers are 2x2, but some larger ones may be 3x3.


## _Skins
These properties specify how the tower looks and animates.
- **sprite**<br>
Lists the name of a sprite asset to use. This is optional and defaults to `"spr_T"+Skin_key`<br>
So "Dart8" defaults to sprite "spr_TDart8".

The bulk of a skin is indexing the frames of the sprite, mapping which frame goes with which feature.<br>
Basic Indices:<br>
- **attackStart** (index, default 0)<br>
The first frame of the attack animation.<br>
- **attackTriggers** (index or array of indices, defaults to *attackStart*)<br>
This connects to the tower Brain for timing purposes. The frame or frames to the attack animation to trigger the attack on/spawn the projectile on.<br>
- **attackEnd** (index, defaults to *attackStart*)<br>
The last frame of the attack animation.<br>
- **idleStart** (index, default 0)<br>
The first frame of the idle animation. This is also considered the true idle frame.<br>
- **idleEnd** (index, defaults to *idleStart*)<br>
The last frame of the idle animation.<br>
- **idleStartChance** (real, default (1/600))<br>
The chance per-tick that the idle animation will start.<br>
The default value is calibrated for blinking animations.<br>
If the idle animation is supposed to play constantly, *idleStartChance* should be set to 1.<br>

Uncommon features:
- **stunFrame** (index, defaults to *idleStart*)<br>
The frame used when tower is stunned.<br>
- **underlayIndex** (index, defaults to NULL)<br>
The frame drawn underneath the tower at all times.<br>
Used for tails, capes, smoke clouds, etc.<br>
🚧, this is currently only one frame but should be upgraded to an animation since I think capes are supposed to animate?<br>
🚧, this needs to have slow rotation added, for tails and stuff. See Kegg's example gif.<br>

Rare features:<br>
- **idleInReload** (binary, default true)<br>
If true, then *idleStart* is included between *attackEnd* and an immediately following *attackStart*.<br>
Used by default, but occasionally some tower with a rapid reload speed will need to ommit that frame.<br>
- **attackOnAnimation** (binary, default false)<br>
Used when there are multiple *attackTriggers* to command an attack on each trigger?<br>
Not gonna lie, I forgot why this exists.<br>
- **idleRate** and **attackRate** (real, defaults to (10/60) or 0.1666)<br>
Animation speed in frames-per-tick, only used as an override for weird animations.<br>
- **loopIdle** (binary, default true)<br>
Rarely used. Set to false to prevent *idleEnd* from scheduling a new *idleStart*.<br>
Useful if the idle animation is actually just a "reload and hold" animation.<br>

For technical details, or to see a few more advanced fields, see the definition in `Templates.TowerSkin` of `PROFILE_TEMPLATES.gml`

## _Brains
These properties affect how different towers "think" and interact with the game. <br>
*These are the most important when it comes to towers, as they define nearly everything each tower does*

This should be written as a list of every possible tower/upgrade. See [[Tower States|Tower-Type-vs-Tower-State#finding-these-values]].

- **name** (string) <br>
	Self explanatory, this is the name of the tower ("Dart", "Tack", "Boomerang", etc.)

- **description** (string) <br>
	The description text shown when hovering over the tower card in the Shop

- **cost** (real) <br>
	The cost for the tower/upgrade

- **range** (real) <br>
	The range of a tower in pixels (1 tile = 16x16 pixels)

- **detectCamo** (bool) <br>
	A boolean value that determines if the tower has inherent camo detection

- **objectID** (string, defaults to "obj_TDefault")<br>
	Specifies which GML object to use for the tower.
	Most towers have generic enough functionality, so they all use *obj_TDefault* just with different stats from the JSON.
	Some towers have special mechanics so they get their own code, IE *obj_TEliteDefender*.

## Prime Attacks
A list of regular attacks each tower uses. These will sync with the animation provided by the tower's Skin.

- **rate** <br>
	How many times the attack is performed per frame (usually calculated with `1 / frameCooldown`)
	
- **F** <br>
		Tells the game which GML function to use when attacking. See `TowerAttacks.gml` for a list of valid ones.

- **A** <br>
		These are the arguments that are passed to the function listed in `F`. See `TowerAttacks.gml` for the default A of each F.

- **P** <br>
		Tells the game what projectile to spawn. This could be a projectile ID as a string, like "Dart0P0", but is usually a projectile definition.

### Projectiles
Properties that define a projectile

- **objectID** <br>
	Specifies which GML object to use for the projectile: <br>

- **sprite** <br>
	What sprite to use for the projectile

- **index** <br>
	[???]

- **Config** <br>
	Optional configuration for the projectile <br>
	- *rotationSpeed* - How many degrees to rotate the projectile sprite per frame
	- *path* - The path the projectile should make (specified as `pth_name` files)
	- *delay* - [???]
	- *fromAbility* - [???]
	- *range* - How many pixels the projectile can travel before its destroyed [???] Is this not redundant with ageLimit?
	- *maxDeviation* - [???]
	- *lightningPierce* - [???]
	- *moabShockDuration* - [???]
	- *moabShockRate* - [???]
	- *moabShockRange* - [???]
	- *moabShockPierce* - [???]
	- *killOnBlunt* - [???]
	- *immuneToBlunt* - [???]
	- *refreshPierceDelay* - [???]
	- *maxBounces* - Maximum number of times this projectile can bounce off walls/obstacles before it is destroyed
		##### Knockback/Stuns/Slows
	- *knockbackTime* - How many frames the knockback lasts [???]
	- *maxTimeVariation* - +/- the knockbackTime time, so the time a bloon/blimp is knocked back is any amount of frames between `knockbackTime - maxTimeVariation` and `knockbackTime + maxTimeVariation`
	- *knocksbackMOABS* - If this projectile can knock back blimps
	- *moabSlowdown* - An array of multipliers that are applied to each blimp's speed (lowest tier first) [???]
	- *stunRelief* - [???]
	- *bloonStun* - The amount of frames to stun a hit bloon
	- *moabStun* - An array of numbers detailing the amount of frames each tier of blimp is stunned for [???]
		##### Ricochet
	- *maxJumpDist* - How many pixels a projectile can jump
	- *count* - Number of times a projectile can jump before it is destroyed
	- *instantMode* - If the projectile can jump instantly

- **xscale/yscale** <br>
	[???]

- **scaleToWidth** <br>
	[???]
	
- **immuneToObstacles** <br>
	A boolean value that determines if the projectile can collide with obstacles

- **baseSpeed** <br>
	The amount of pixels the projectile travels each frame (1 tile = [???] pixels)

- **ageLimit** <br>
	The amount of frames that need to pass before this projectile is destroyed <br>
	*Putting a `-1` here will make the projectile never be destroyed by time*

- **repopDelay** <br>
	The amount of frames that need to pass before the same projectile can harm the same bloon

- **onlyCollideWithTarget** <br>
	A boolean that specifies whether or not the projectile should collide with any other bloons except the one it was directed at (mostly used for abilities such as MOAB Assassin)

- **payload** <br>
	This is a list of base properties of the projectile:
	- **pierce** - How many bloons the projectile can hit before being destroyed
	- [**damage_type**] - The damage type followed by the amount of damage it inflicts:
		- *sharp* - cannot damage lead
		- *omni* - can damage all bloon types
		- *explosive* - cannot damage black bloons
		- *knockback* - the amount of knockback the attack inflicts on bloons [???] (Not sure if the number is like amount of pixels or something)
		- *blimpKnockback* - the amount of knockback the attack inflicts on blimps [???] (Not sure if the number is like amount of pixels or something)
	- [**extra_damage_type**] - Extra damage this projectile does against specified bloon types:
		- extraBlimp - additional damage done to blimps
		- extraShell - additional damage done to ceramic bloons
		- extraShield - additional damage done to shields

- **contagions** <br>
	Specifies any effects the projectile applies to bloons/blimps:
	- *effect* - The effect it applies to bloons
		- "DOT" - damage over time
		- "property" - adds the property indicated by the `property` tag
	- *id* - The id of what the effect looks like [???]
		- "burning"
	- *property* - A property that can be added to a bloon
		- "marked" [???]
		- "deathMarked" [???]
	- *value* - Sets a property to true or false
	- *canStack* - Boolean value indicating if the effect can apply multiple times
	- *doesInherit* - Boolean value indicating if child bloons will inherit this effect
	- *duration* - Number of frames the effect lasts for
	- *frequency* - How often the effect "ticks" in frames
	- *amplitude* - [???]

- **emitOnCollision** <br>
	Specifies a new projectile that should be spawned when its parent collides with something

- **emitOnCustom** <br>
	Specifies a new projectile that should be spawned when [???]

- **emitOnDeath** <br>
	Specifies a new projectile that should be spawned when its parent is destroyed [???]