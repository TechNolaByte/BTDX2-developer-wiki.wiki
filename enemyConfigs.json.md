# enemyConfigs.json
Contains all the data which defines specific enemy bloons.<br>
The Profiler will scan this data and complain about any invalid data it finds. (If that invalid data is important. Sometimes it won't complain about minor things.)

## Outline of enemyConfigs.json
- **create** (string) <br> 
A unique identifier for the bloon

- **objectID** (obj) <br>
Defines what GML object to use when creating this enemy

- **customPreviewIcon** (list{sprite, index}) <br>
If needed, a custom preview icon for wave rounds. Using a sprite and the icon's index within the sprite

- **sprite** (sprite) <br>
Defines what sprite to use when creating this enemy

- **xscale/yscale** (int) <br>
Scale factor for each dimension [???]

- **index** (int) <br>
The frame of the sprite to use [???]

- **indexRange** (array[int])
The list of frames to use as a sprite for bloons with multiple states (eg. ceramics having multiple damage states) [???]

- **bloonSize** (int) <br>
Defines the size of the bloon (red bloons have a size of 1)

- **baseSpeed** (real) <br>
Defines the base speed of the bloon (red bloons have a speed of 1) [???] tiles/second?

- **children** (array[bloon]) <br>
An array of the child bloons that should be spawned when popped <br>
(uses the same identifier as named in the **create** property)
For more complex child bloon structures, a list may be necessary:
	- **quantity** (int) <br>
		The amount of bloons of this type that should be spawned
	- **id** (string) <br>
		The type of bloon that should be spawned (using the identifier used in **create**) <br>
	- **camo** (boolean, default `false`) <br>
		If the children bloon(s) should have the camo property
	- **lead** (boolean, default `false`) <br>
		If the children bloon(s) should have the lead property
		(This will change, ramaf making lead a bloon, not a property but for now it's here)
	- **tattered** (boolean, default `false`) <br>
		If the children bloon(s) should have the tattered property
	- **shield** (boolean, defaulr `false`) <br>
		If the children bloon(s) should have the shield property
	- **spacing** (int, default `[???]`) <br>
		How many pixels apart to space the bloons / How many frames to wait between each spawned bloon [???]

	For example, a blue bloon would use `children: ["Red"]` <br>
	Whereas a black bloon would have to use `children: [{"quantity": 2, "id": "Pink"}]` <br>

- **damageRelations** (list{}, default `null`) <br>
Defines the relations each bloon has to different attack properties: <br>
This property is optional, but may be added to modify specific values.
	- **explosive**
	- **freezing**
	- **energy**
	- **magic**
	- **knockback** <br>
		- *immune* (boolean, default `false`) <br>
			If the bloon is immune to a certain damage type or to knockback

	- **extraShell**
	- **extraBlimp**
	- **blimpKnockback**
		- *susceptibility* (int, default `0`) <br>
			If the bloon is affected by an "extra" damage modifier or by a specific type of knockback (blimpKnockback) [???] why aren't these boolean?
	- **pierce** <br>
		- *reduction* (int, default `0`) <br>
		Used for special damage requirements. For example, `"pierce": {"reduction": 5}` indicates that the bloon can only be damaged by a projectile with at least 5 pierce

- **hidden** (boolean, default `false`) <br>
If the bloon is shown on screen [???]

- **baseHealth** (int, default `1`) <br>
Defines the base health of a bloon. (a ceramic bloon has a base health of 10)

- **Config** (list{}, default `null`) <br>
This property is optional, but may be added to add specific behavior to certain bloon types

	#### Paint Bloons
	- **speedBoost** (multiplier) <br>
	Used in paint bloons to signify how much to speed up bloons that touch it
	- **splashAgeLimit** (frames) <br>
	How long a bloons' "splash" should last before disappearing
	- **splashSpawningRate** (real) <br>
	How often to "splash" (1 / frames)
	- **trailRate** (real) <br>
	[???]
	- **randomColour** (boolean) <br>
	[???]
	- **puddle** (string) <br>
	[???]

	---

	#### Blimps
	- **prop** (sprite) <br>
	Defines which propeller sprite to use for blimps
	- **moabTier** (int) <br>
	Defines the blimps' tier, which is used in the game for effects such as knockback, slowdown, etc
	- **postBoostSprite** (sprite) <br>
	Defines which sprite to use after a bloon uses up its boost. Used only for rocket blimp at the moment.
	- **slowSpeed** (int) <br>
	What speed the bloon should change to once its boost is used up. Used only for rocket blimp at the moment.
	- **midChildren** (children) <br>
	What children a bloon should spawn once it reaches half health

	---

	#### Bounty Bloons
	- **angrySprite** (sprite) <br>
	What sprite to use when the bloon is "mad"
	- **boostMax** (int) <br>
	[???]
	- **boostInc** (int) <br>
	[???]
	- **boostDec** (int) <br>
	[???]
	- **decreaseFrequency** (int) <br>
	How often to decrease the boost (in frames) [???]
	- **mad** (list{}) <br>
	Defining behavior for a bloons' "mad" state:
		- *hpThreshold* <br>
		[???]
		- *speedInc* <br>
		[???]
		- *chargeMultInc* <br>
		[???]
		- *chargeMax* <br>
		[???]
		- *chargeAtDist* <br>
		[???]
		- *stunDamage* <br>
		[???]
		- *selfStunOnHitTime* <br>
		[???]

	---

	#### Misc
	- **ageLimit** (frames) <br>
	How long since its creation until the bloon is destroyed
	- **ageWobble** (frames) <br>
	[???]
	- **moveBoost** (multiplier) <br>
	Factor by which to speed up when hit [???]
	- **attackDelay** (frames) <br>
	How long a tower should be stunned for when hit by bloon [???]
	- **shieldHealth** (int) <br>
	How much damage a shield bloon can absorb before it breaks
	- **postShieldSpeed** (int) <br>
	What speed the bloon should change to once its shield is broken
	- **attack** (list{}) <br>
	List specifying how this bloon attacks towers:
		- *frameDelay* (int) <br>
		How often the bloon should attack
		- *stunStrength* (int) <br>
		How strong the stun is (% of slowdown [???])
		- *range* (int) <br>
		How far away the bloon can attack from in pixels (1 tile = 16x16 pixels)