---
description: A simple explanation of how to format gun sprite folders.
---

# Setting Up Gun Sprite Folders

### Difficulty: 1/10 <img src="../../.gitbook/assets/difficulty_1.png" alt="" data-size="line">&#x20;

If you want to add custom sprites to your guns and your projectiles, you'll first need to set up the sprite folders inside of your mod project.

This is what the inside of the Sprites folder should look like;

<figure><img src="../../.gitbook/assets/image (378).png" alt=""><figcaption></figcaption></figure>

These three folders hold all your gun and projectile sprites. If you do not see these folders inside of your sprites folder, you should create them. Naming is very important, and the folders should always have exactly the same names as you see in the example.

* Ammonomicon Encounter Icon Collection - This folder contains the sprites that appear in the Ammonomicon for the gun.
* ProjectileCollection - This folder contains the sprites for any and all custom projectiles.
* WeaponCollection - This folder contains the sprites and .json files for all guns and gun animations.

Make sure that all of your sprite and Json/Jtk2ds are named correctly (see [Naming/Assigning Gun Sprites](https://app.gitbook.com/o/-MQG0e4BBF1ZcwM_t36A/sites/site_YcwLx/s/-MQAkTlyeVttU3CJdmYk/~/edit/~/changes/196/making-a-gun/gun-sprites/naming-assigning-gun-sprites)) and listed as embedded resources (see [Importing a Sprite To Visual Studios](https://app.gitbook.com/o/-MQG0e4BBF1ZcwM_t36A/sites/site_YcwLx/s/-MQAkTlyeVttU3CJdmYk/~/edit/~/changes/196/all-things-spriting/importing-a-sprite-to-visual-studios)).&#x20;

Back in your main module, in your GMStart function call.

```csharp
ETGMod.Assets.SetupSpritesFromAssembly(Assembly.GetExecutingAssembly(), "YourModsDefaultNamespace/sprites");
```
