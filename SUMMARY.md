# Table of contents

* [ETG Modding Guide](README.md)

## Getting started

* [Modding EtG: Installing Mods](getting-started/mod-etg-installation.md)
* [Modding EtG: Creating a Mod](getting-started/setting-up-visual-studio.md)
* [Uploading a Mod](getting-started/uploading-a-mod.md)
* [Useful Tools](getting-started/useful-tools/README.md)
  * [Using IlSpy](getting-started/useful-tools/using-ilspy.md)
* [Useful Tools (OUTDATED)](getting-started/useful-tools-1.md)

## Sprites

* [Setting Sprites](sprites/setting-sprites.md)
* [Loading Custom Sprites](sprites/loading-custom-sprites.md)
* [Perpendicularity & Height Off Ground](sprites/perpendicularity-and-height-off-ground.md)
* [Important Sprite Creation Information.](sprites/important-sprite-creation-information..md)
* [Importing a Sprite To Visual Studios](sprites/importing-a-sprite-to-visual-studios.md)

## Items <a href="#making-mods-setup" id="making-mods-setup"></a>

* [Creating A Passive](making-mods-setup/creating-a-passive.md)
* [Creating An Active](making-mods-setup/creating-an-active.md)
* [Creating An Ammolet](making-mods-setup/creating-an-ammolet.md)
* [Creating A Guon](making-mods-setup/making-a-guon.md)
* [Synergies](making-mods-setup/synergies.md)

## Weapons <a href="#making-a-gun" id="making-a-gun"></a>

* [The Code of a Gun](making-a-gun/the-code-of-a-gun/README.md)
  * [Gun Flavour](making-a-gun/the-code-of-a-gun/gun-flavour.md)
  * [Gun Stats and Projectile Modules](making-a-gun/the-code-of-a-gun/gun-stats-and-projectile-modules.md)
  * [Projectiles](making-a-gun/the-code-of-a-gun/setting-up-projectiles/README.md)
    * [Adding Components To A Projectile](making-a-gun/the-code-of-a-gun/setting-up-projectiles/adding-components-to-a-projectile.md)
    * [Projectile HitEffects (Visual Effects)](making-a-gun/the-code-of-a-gun/setting-up-projectiles/projectile-hiteffects.md)
    * [Adding status effects to a projectile](making-a-gun/the-code-of-a-gun/setting-up-projectiles/adding-status-effects-to-a-projectile.md)
* [Gun Sprites](making-a-gun/gun-sprites/README.md)
  * [Setting Up Gun Sprite Folders](making-a-gun/gun-sprites/setting-up-gun-sprite-folders.md)
  * [Naming/Assigning Gun Sprites](making-a-gun/gun-sprites/naming-assigning-gun-sprites.md)
  * [Creating Gun Jsons/Jtk2ds](making-a-gun/gun-sprites/creating-gun-jsons/README.md)
    * [Pixel Measurement Conversions](making-a-gun/gun-sprites/creating-gun-jsons/pixel-measurement-conversions.md)
* [Additional Functions and Documentation](making-a-gun/additional-functions-and-documentation/README.md)
  * [Continuous Fire Animations](making-a-gun/additional-functions-and-documentation/continuous-fire-animations.md)
  * [Gun Ammo Types](making-a-gun/additional-functions-and-documentation/gun-ammo-types.md)

## Custom Characters

* [Creating A Standalone Custom Character](custom-characters/creating-a-standalone-custom-character.md)

## Levels <a href="#making-a-floor" id="making-a-floor"></a>

* [Introduction](making-a-floor/introduction.md)
* [Setup](making-a-floor/setup.md)
* [Making The Dungeon](making-a-floor/making-the-dungeon.md)
* [Tileset](making-a-floor/tileset.md)
* [Rooms](making-a-floor/rooms.md)
* [Making the flow](making-a-floor/making-the-flow.md)
* [Making the Entrance](making-a-floor/making-the-entrance.md)
* [All Files](making-a-floor/all-files.md)

## Text, Text Boxes, Etc

* [Textboxes](text-text-boxes-etc/textboxes.md)
* [Text Formatting](text-text-boxes-etc/text-formatting.md)

## Sounds

* [Playing Audio](sounds/playing-audio.md)
* [Using Custom Sounds](sounds/using-custom-sounds.md)
* [Customising Gun Sounds](sounds/customising-gun-sounds.md)
* [Basegame Sound List](sounds/sound-list.md)
* [wwise Sound Dump](sounds/wwise-sound-dump.md)
* [(OUTDATED) Using Custom Sounds](sounds/using-custom-sounds-1.md)

## Misc

* [Making Asset bundles](misc/making-asset-bundles.md)
* [Assetbundles: How-To](misc/assetbundles-how-to.md)
* [How to create a hook](misc/how-to-create-a-hook.md)
* [Creating A Command](misc/creating-a-command.md)
* [Subscribing Methods to Actions](misc/subscribing-methods-to-actions.md)
* [Reversing Player Controls](misc/reversing-player-controls.md)
* [Undodgeable Projectiles](misc/undodgeable-projectiles.md)
* [Creating An Enemy](misc/making-an-enemy.md)
* [Tags](misc/tags.md)

## Shaders

* [Creating Shaders](shaders/creating-shaders.md)

## Class Documentation <a href="#monobehaviour-documentation" id="monobehaviour-documentation"></a>

* [BounceProjModifier](monobehaviour-documentation/bounceprojmodifier.md)
* [PierceProjModifier](monobehaviour-documentation/pierceprojmodifier.md)
* [KeyProjModifier](monobehaviour-documentation/keyprojmodifier.md)
* [CompanionFollowPlayerBehaviour](monobehaviour-documentation/companionfollowplayerbehaviour.md)

## Various Lists of IDs, Sounds, Etc.

* [List of Item and Gun IDs](various-lists-of-ids-sounds-etc./list-of-item-and-gun-ids.md)
* [Enemy Guids](various-lists-of-ids-sounds-etc./enemy-guids.md)
* [List of Base Game Synergies](various-lists-of-ids-sounds-etc./list-of-base-game-synergies.md)
* [dfSpriteList](various-lists-of-ids-sounds-etc./dfspritelist.md)
* [All Custom Ammo Types](various-lists-of-ids-sounds-etc./all-custom-ammo-types.md)
* [Gun .Json Dump](various-lists-of-ids-sounds-etc./gun-.json-dump.md)

## TwitchAPI and poll system guide

* [introduction and general functionality](twitchapi-and-poll-system-guide/introduction-and-general-functionality.md)
* [The GlobalChatDelegate and GlobalToggleStatusNotification events](twitchapi-and-poll-system-guide/the-globalchatdelegate-and-globaltogglestatusnotification-events.md)
* [The poll system](twitchapi-and-poll-system-guide/the-poll-system.md)
* [Example of simple mod that uses polls](twitchapi-and-poll-system-guide/example-of-simple-mod-that-uses-polls.md)

## OFF TOPIC MEMES

* [Modders Anthem](off-topic-memes/modders-anthem.md)
