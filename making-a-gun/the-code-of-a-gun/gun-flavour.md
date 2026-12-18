# Gun Flavour

This page is mainly meant for very new modders unfamiliar with code syntax. Most of these methods on this page are fairly self explanatory, so if you have some coding experience feel free to skim through or skip this page entirely.

Below is the next chunk of code that you should see setting up your gun:

{% code overflow="wrap" %}
```csharp
   [...]
   gun.SetShortDescription("I made a basic gun!"); // ...
   gun.SetLongDescription("A basic framework to learn how adding guns work.  It's a wooden training sword! But a gun. And still deadly."); // ...
   
   /* The variable at the end assigns a default FPS to all other animations. */
   gun.SetupSprite(null, $"{SPRITENAME}_idle_001", 15); 
   gun.SetAnimationFPS(gun.shootAnimation, 15);
   gun.SetAnimationFPS(gun.reloadAnimation, 15);
   gun.TrimGunSprites(); 
   
   /* ...
   */
   gun.gunSwitchGroup = $"{Plugin.MODPREFIX}_{FULLNAME.ToID()}";
   SoundManager.AddCustomSwitchData("WPN_Guns", gun.gunSwitchGroup, "Play_WPN_Gun_Shot_01", "Play_WPN_smileyrevolver_shot_01");
   SoundManager.AddCustomSwitchData("WPN_Guns", gun.gunSwitchGroup, "Play_WPN_Gun_Reload_01", "Play_WPN_crossbow_reload_01", "Play_WPN_SAA_spin_01");
```
{% endcode %}

### Descriptions

<mark style="color:orange;">`SetShortDescription()`</mark> and <mark style="color:orange;">`SetLongDescription()`</mark> are relatively self explanatory; the short description is the text that pops up when picking up the gun, and the long description is the text in the Ammonomicon.&#x20;

Note that a new line in the code is **not** a new line in the Ammonomicon, and you would use the escape character `\n` within the string to indicate a new line.

### Sprites

<mark style="color:orange;">`SetupSprite()`</mark> sets up the default gun sprite for the Ammonomicon and the "gun get" popup.  Your "...\_idle\_001" is often a good example.  Make sure this sprite is in your _Ammonomicon Encounter Icon Collection_ folder [when you set up your gun sprites](../gun-sprites/).

<mark style="color:orange;">`SetAnimationFPS()`</mark> should be relatively self explanatory - it sets the frames per second of each corresponding animation.

<mark style="color:orange;">`TrimGunSprites()`</mark> is there to trim out any white space present in your gun sprites so that when it appears on shops, pedestals, or in your inventory etc. there won't be any weird offset.

### Sounds

The three lines at the very bottom control what sounds your gun will play upon various actions (most commonly being _shooting_ and _reloading_). Learn more about how to use it in more detail on [this ](../../sounds/customising-gun-sounds.md)page.

As a brief rundown, a gun's _switch group_ is the game's way of handling what sounds it should play. By finding an existing one, or creating your own, you can control what your gun sounds like.&#x20;

Replace the last strings on each <mark style="color:orange;">`AddCustomSwitchData()`</mark> with whatever sound you wish to play on each event. You can have multiple sounds per event, just put another comma and add another string. List of basegame sounds [here](../../sounds/sound-list.md).
