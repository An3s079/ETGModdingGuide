# Tags

**Tags** are a feature of the Alexandria library, allowing users to apply string identifiers to PickupObjects and AIActors. All Mods can access the same tag libraries, making them useful for things like defining enemy types across mods (such as Blobulons) or adding items to unified item pools regardless of where they come from.

### Methods

Tags are added and managed via the `AlexandriaTags` class in `Alexandria.ItemAPI`, though many of these methods are extension methods and don't necessarily require the player to specify the class itself.

#### Item Methods

<table><thead><tr><th width="274">Method</th><th>Usage</th></tr></thead><tbody><tr><td><code>SetTag(PickupObject, string)</code></td><td>An extension method of PickupObject that sets a tag for that PickupObject.<br>Eg; <code>item.SetTag("exampleTag")</code></td></tr><tr><td><code>SetTag(int, string)</code></td><td>Takes an integer item ID and sets a tag for the item at that ID. Useful for adding tags to vanilla items.<br>Eg; <code>AlexandriaTags.SetTag(86, "exampleTag")</code></td></tr><tr><td><code>HasTag(PickupObject, string)</code></td><td>An extension method of PickupObject that returns true if the item has the given tag, and false if it does not.<br>Eg; <code>item.HasTag("exampleTag")</code></td></tr><tr><td><code>GetAllItemsIdsWithTag(string)</code></td><td>Returns a list of all integer item IDs for items that have the given tag.<br>Eg; <code>AlexandriaTags.GetAllItemsIdsWithTag("exampleTag")</code></td></tr><tr><td><code>GetAllItemsWithTag(string)</code></td><td>Returns a list of all PickupObjects that have the given tag.<br>Eg; <code>AlexandriaTags.GetAllItemsWithTag("exampleTag")</code></td></tr></tbody></table>

#### Enemy Methods

<table><thead><tr><th width="291">Method</th><th>Usage</th></tr></thead><tbody><tr><td><code>SetTag(AIActor, string)</code></td><td><p>An extension method of AIActor that sets a tag for that actor.</p><p>Eg; <code>enemy.SetTag("exampleTag")</code></p></td></tr><tr><td><code>SetTag(string, string)</code></td><td>Takes an enemy guid string and sets a tag for the enemy with that guid.<br>Eg; <code>AlexandriaTags.SetTag("01972dee89fc4404a5c408d50007dad5", "exampleTag")</code></td></tr><tr><td><code>HasTag(string, string)</code></td><td>Takes an enemy guid and returns true if the enemy with that GUID has the given tag.<br>Eg; <code>AlexandriaTags.HasTag("01972dee89fc4404a5c408d50007dad5", "exampleTag")</code></td></tr><tr><td><code>HasTag(AIActor, string)</code></td><td>An extension method of AIActor that returns true if the enemy has the given tag.<br>Eg; <code>enemy.HasTag("exampleTag")</code></td></tr><tr><td><code>GetAllEnemyGuidsWithTag(string)</code></td><td>Returns a list of all guid strings corresponding to enemies who have the given tag.<br>Eg; <code>AlexandriaTags.GetAllEnemyGuidsWithTag("exampleTag")</code></td></tr><tr><td><code>GetAllEnemiesWithTag(string)</code></td><td>Returns a list of all enemy AIActors (loaded via <code>EnemyDatabase.GetOrLoadByGuid</code>) who have the given tag.<br>Eg; <code>AlexandriaTags.GetAllEnemiesWithTag("exampleTag")</code></td></tr><tr><td><code>HasTags(AIActor, List&#x3C;string>, bool)</code></td><td>An extension method of AIActor that returns true if the actor has any one of a number of tags in the provided list.<br><br>If the boolean argument is set to true, then the enemy must have ALL of the tags in the given list for the method to return true instead.<br><br>Eg; <code>enemy.HasTags(new List&#x3C;string>() {"exampleTag", "exampleTag2", "exampleTag3"}, false)</code><br></td></tr></tbody></table>

### List of Known Tags

Known Tags in Alexandria and other mods. Note that none of these tags _need_ to be set for an item to function correctly. A table tech will still work perfectly fine without the `table_tech` tag, but other mods that check for Table Tech items via tags will not recognise your item as one of them without it.&#x20;

#### Default Alexandria Tags

Items;

* `exclude_blessed` - Guns with this tag will instantly switch to another weapon if they are randomly rolled in Blessed Mode, effectively excluding them from Blessed Mode.
* `bullet_modifier` - Applied to items such as Hot Lead or Scattershot, which are generally understood to be 'bullet modifier' items.
* `kalashnikov` - AK weapons, like the AK-47, JK-47, or Akey-47.
* `guon_stone` - Guon Stone orbital items, like Green Guon Stone or Red Guon Stone.
* `table_tech` - Table Tech items, like Table Tech Stun or Table Tech Blanks.
* `ammolet` - Ammolets such as Copper Ammolet or Chaos Ammolet.
* `arrow_bolt_weapon` - Guns that fire arrows or bolts, such as Crossbow, Shotbow, or Charm Bow.
* `flora` - Items and guns that are made of living plantlife, such as Mahoguny or Triple Gun.
* `non_companion_living_item` - Items that are thematically supposed to be alive but are not companions, like Rattler or Gunther.
* `companion` - Companion items such as Super Space Turtle or Ser Junkan.

Enemies;

* `blobulon` - Blobulonian enemies, including the Blobulord.
* `titan_bullet_kin` - All three varieties of giant Bullet Kin from the R\&G Dept.
* `multiple_phase_enemy` - Non-boss enemies with multiple phases, like Shambling Rounds, Blooodbulons, and Shelletons.
* `mimic` - All different tiers of mimic, as well as Pedestal Mimics, Wall Mimics, and the Door Lord.
* `shotgun_kin` - All regular Shotgun Kin variants, as well as Shotgats and Creech.
* `sliding_cube` - Mountain Cubes, Lead Cubes, Flesh Cubes, and unused 'Rat Cubes'.
* `cube_blobulon` - Cubic blobulonians, like Cubulon and Cubulead.
* `bullat` - All varieties of Bullat, including King Bullats and Gargoyles.
* `small_bullat` - Small varieties of Bullat only.
* `skeleton` - Enemies that are thematically skeletons, such as Shelletons, Skullets, and the Lich.
* `gunjurer` - Different varieties of Gunjurer, from Apprentice to Lore.
* `gunsinger` - Gunsingers, Aged Gunsingers, Ammomancers, Jammomancers, and Jamerlegos.
* `bookllet` - Different tiers of Bookllet, including the special R\&G Dept variants.
* `regular_det` - All varieties of Det in the vanilla game.
* `robotic_mechanical` - All robots and machines. Includes Dets, Gats, Cylinders, Mechs, Mousers, and a number of mechanical bosses.
* `ghost` - Hollowpoints and Spectres.
* `mushroom` - Funguns and Spogres.
* `muzzle_wisp` - Muzzle Wisps and Muzzle Flares.
* `sniper_kin` - Sniper Shells and Professionals.
* `royalty` - Bullet King, Old King, _and_ King Bullats. Any enemy with royal connotations.

#### Tags From Other Mods

Known tags from other mods, organised here for convenience.

**Once More Into The Breach**

* `lucky` - Items with fortunate connotations. These items boost the odds of winning at the Slot Machine.
* `very_lucky` - Items with _very_ fortunate connotations. These items greatly boost the odds of winning at the Slot Machine.
* `unlucky` - Items with unfortunate connotations. These items reduce the odds of winning at the Slot Machine.
