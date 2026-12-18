---
description: And other useful bits and bobs.
---

# Assetbundles: How-To

Why assetbundles?\
Assetbundles allow us to "pre-build" things we can use in the game without having to create/generate them when the game is loaded. Converting embedded sprites into usable textures during runtime take a very small amount of time, but when you have over a thousand sprites and VERY large sprites, like bosscards, can add up \*very\* fast. \
Using Assetbundles also allows you to import custom shaders, use DFGUI features such as creating atlases for custom UI elements, and allows you to easily make certain visual effects like particle systems, that you can import into the game.\
\
Step 0: **Install Unity Version 2017.4.40**. From what I understand, Gungeon uses this version of Unity specifically and loading assetbundles from different versions of Unity doesn't work.\
\
Step 0.1: **Download this boilerplate Unity project**, which should have a lot of tools deemed useful for advanced things, like custom shaders. Download it [here](https://github.com/Some-Bunny/Template-Gungeon-Mod-Project). **Note, do NOT use this project for anything else. I WILL kill you otherwise (I'll get executed)**.\
\
Step 0.2: Open the Unity version you just installed, and select the "Open" option.

\
<img src="../.gitbook/assets/image (244).png" alt="" data-size="original">\
Navigate to the newly installed Unity project, and select "select Folder".\
<br>

<figure><img src="../.gitbook/assets/image (221).png" alt=""><figcaption></figcaption></figure>

If everything was done right, it should start processing it, and after a bit, open the project.

\
\
**Now, we need some extra code in your mod project. That's right, we're not done yet!**

Step 0.3: Add this class to your mod, either by just copypasting the code into a fresh class or whatever, and change things as needed. \
This is a simple class that will let you load your assetbundle by just sticking it in the same folder as your mods DLL.\
There are 2 versions you can download, the first is the default version thats simpler to work with, but the latter loads assetbundles based on different operatiing systems (mainly MacOS and Linux), but requires generating assetbundles for each OS.<br>

{% file src="../.gitbook/assets/AssetBundleLoader.cs" %}

{% file src="../.gitbook/assets/AssetBundleLoaderVersions.txt" %}

If you **don't** have a FilePathFolder, set this up in your module.

<figure><img src="../.gitbook/assets/image (266).png" alt=""><figcaption></figcaption></figure>



You should also create a static reference to your Assetbundle, so when you load it, you can load anything from it from anywhere. Make it a habit to load your assetbundle before anything else.

![](<../.gitbook/assets/image (211).png>)\
\
Admittedly it's jumping ahead a little bit, but I will put this here as it is important.

<figure><img src="../.gitbook/assets/image (231).png" alt=""><figcaption></figcaption></figure>

**Alternatively**, you can load your assetbundle directly through an embedded resource.<br>



```csharp
using (Stream s = Assembly.GetExecutingAssembly().GetManifestResourceStream("file path in your project to your bundle with . instead of /"))
{
     yourAssetbundleReference = AssetBundle.LoadFromStream(s);
}
```

If "Stream" shows up white and has an error, add " **using System.IO;** " to the top of your class.\
\
\
Now that we have set this up, we can now actually work inside of the Unity Editor.



## Assetbundles and nearly everything about them.

**This will go over how to actually make, add to, generate, and access things from your assetbundle.** \
\
With your template, it should be quite easy as you don't have to add anything yourself.

### Making a new bundle

Simply clicking on any object in your explorer tab will put an option in the **Inspector** window to put it in an assetbundle.

<figure><img src="../.gitbook/assets/image (236).png" alt=""><figcaption></figcaption></figure>

**Note the highlighted area.** <br>

<figure><img src="../.gitbook/assets/image (187).png" alt=""><figcaption></figcaption></figure>

Click on the dropdown tab and a few options should appear \
(**as part of this demonstration I already have an assetbundle called example\_bundle**)\
\
Click on **"New..."** and create a new assetbundle with whatever name you want. This will be the name you will use when **loading** the assetbundle.

<figure><img src="../.gitbook/assets/image (259).png" alt=""><figcaption><p><mark style="color:red;"><strong>When you select "New..." the box will turn like this and you can type in a name</strong></mark></p></figcaption></figure>

\
And voila, you now have a new assetbundle. \
You **can have multiple assetbundles** if you want to keep things organized.

### Adding Objects to your Bundle.

\
Selecting None will not put the object into the assetbundle when it's generated. By default, objects will not be in any assetbundle until assigned one, **so remember to assign things to assetbundles**.

<figure><img src="../.gitbook/assets/image (190).png" alt=""><figcaption><p><mark style="color:red;background-color:blue;"><strong>Note how it says "None" for its assetbundle option.</strong></mark></p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (230).png" alt=""><figcaption><p><mark style="color:red;background-color:blue;"><strong>And now, its part of the "example_bundle" assetbundle.</strong></mark></p></figcaption></figure>

Once you did that, you've now added an object to your assetbundle. You can add as many objects and bundles as you like, **but do note it will take longer to generate** depending on how much stuff needs to be added to a bundle / bundles generated. Try do things in batches, but considering the asset sizes we will likely be using are small, it shouldn't be too bad.<br>

## Generating your Assetbundle.

Right click and select "Build Assetbundles". That's it.

![](<../.gitbook/assets/image (267).png>)

This will build all of your assetbundles, and package anything assigned to a bundle, into one.

Your generated bundles will appear in the appropriately named "**Assetbundles**" folder. \
Once they're generated, you can simply drag it out of there and into where-ever you want the file. **Note that your assetbundle will look like the file in the Green square.**

<figure><img src="../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

\
<br>

## Accessing objects from your Assetbundle.

The **other generated file** with the same name as your bundle/s is a **manifest file**, while its not needed, it is a very good reference for loading things from the assetbundle. \
It will usually have some useless garbage data at the start but under "Assets" it shows you what assets are in your bundle.\
Heres a very short list as an example.

<figure><img src="../.gitbook/assets/image (256).png" alt=""><figcaption></figcaption></figure>

Keep this in mind.\
\
To load an asset from your bundle, you simply run this line of code.

<figure><img src="../.gitbook/assets/image (227).png" alt=""><figcaption></figcaption></figure>

Using the Modular mod as an example, here it loads a **GameObject** by the name of "**ModularGunClip\_Atlas**" from the assetbundle. \
Depending on the file ending, you put different things into the green part. For example:\
Assets that end with **.prefab** are loaded as **GameObjects**.\
Assets that end with **.mat** are loaded as **Materials**.\
Assets that end with **.shader** are loaded as **Shaders**.\
And simple image files, like **.pngs** as loaded as **Texture2Ds** or just **Textures**.\
\
As for the red part, its just simply the name of your asset.



## The Tools at your disposal.

The template unity project has a few but useful tools at your disposal, with the main version being a similar version of the sprite building assets that Gungeon uses.\
The main tools are:

1. Sprite Collection and Sprite Animation tools.
2. DFGUI, mainly used for building DFAtlases for custom UIs.
3. Shader Forge, a tool used for making completely custom shaders.
4. Other pre-packaged Unity features such as Particle Systems.<br>

This guide will only go over using the Sprite Collection and Animation tools. DFGUI stuff is nearly the same as the Sprite Collection stuff and Shader Forge is its own beast you'll have to explore by yourself.\
<br>

## Creating a sprite collection.

You can create a new sprite collection from your **Project** window in the Editor (**it will have all of your folders visible**), by right clicking, then following:\
**Create > tk2d > Sprite Collection**<br>

<figure><img src="../.gitbook/assets/image (226).png" alt=""><figcaption></figcaption></figure>

This will create a new Sprite Collection asset in the folder you created it. You can rename the Collection by clicking on the name.\
\
To actually add sprites to your image, you click on your Sprite Collection asset and press the "Open Editor" button.<br>

<figure><img src="../.gitbook/assets/image (212).png" alt=""><figcaption></figcaption></figure>

This will open a new window, and to add sprites to it you can simply just drag them in, as long as you have added the sprites to the Unity project. (**Remember, for good organization, create new folders for your sprites in the Unity Editor, don't just have 700 sprites in a random folder for your own sanity**) The order doesn't really matter.\
\
**However, there are a few important steps to follow before you can commit your Collection, or it will generate not to Gungeon specifications.**&#x20;

1.  **When adding sprites, their Anchor MUST\* be set to "Lower Left".**\
    This anchor is used by just about all sprites in Gungeon so not using it where its usually used (Like items and guns) will make it look VERY offset. \
    **You can select multiple sprites by holding shift and selecting the first and last sprite in the collection to modify them in batches.**\
    \
    **\* Sprites do not necessarily need to have a Lower Left anchor point, however the vast majority of things, such as items, guns, enemies, etc use Lower Left. Experiment if you want/need to with anchor points, it can save you a lot of headache if used right.**\
    <br>

    <figure><img src="../.gitbook/assets/image (260).png" alt=""><figcaption></figcaption></figure>

    **1.5: Set "Pad method" to "Black Zero Alpha".**\
    Although very minor, in Gungeon if this is not set to "**Black Zero Alpha**", if these sprites are outlined, they will look weird / wrong. Make sure to set this for all of your sprites.\
    <br>

    <figure><img src="../.gitbook/assets/image (349).png" alt=""><figcaption></figcaption></figure>
2.  **Under Settings, Set "Pixels Per Meter" to 16.** \
    Gungeon uses the same P.P.M so if you don't set this your sprites will look VERY small ingame.<br>

    <figure><img src="../.gitbook/assets/image (242).png" alt=""><figcaption></figcaption></figure>
3.  **Tick "Disable Trimming" and set Pad amount to at least 2.**\
    If your sprites utilize empty space, Disabling the trimming will keep said empty space. The padding is to prevent weird overlapping.<br>

    <figure><img src="../.gitbook/assets/image (229).png" alt=""><figcaption></figcaption></figure>
4. **Under Texture Settings, set "Filter Mode" to "Point", and Compression to "Uncompressed".**\
   This makes your collection generate its sprite sheet with no compression, keeping your sprites crisp and clean.\
   ![](<../.gitbook/assets/image (191).png>)<br>

**You will only have to repeat point 1, as your settings will save once you Commit the Collection.**<br>





Once you have commited your collection, a new folder with the same name as your Sprite Collection will appear. This folder will have 3 things, all 3 which are important in some way. <br>

<figure><img src="../.gitbook/assets/image (188).png" alt=""><figcaption></figcaption></figure>

The item in the **Green Square** is the material of your Sprite Collection. You can rename this as you please. \
In your new generated Collection (marked below in blue), add your new material to the "Material" tab in your Collection. (Marked below in green)<br>

<figure><img src="../.gitbook/assets/image (377) (1).png" alt=""><figcaption></figcaption></figure>

\
\
The item in the **Blue Square** is your **Sprite Collection Data**. This item is **required to go into your Assetbundle.**\
\
The file in the **Red Square** is the sprite atlas. When generated, it will look slightly weird, but to get it to good condition, click on it and:

1\. Set its "**Texture Type**" to "**Sprite (2D and UI)**"\
2\. Set its **Pixels Per Unit** to **16**.\
3\. Tick the "**Alpha Is Transparency**".\
<br>

<figure><img src="../.gitbook/assets/image (246).png" alt=""><figcaption></figcaption></figure>

Once you did that, click "Apply". Once you have done this, every time you Commit your sprite collection you will not have to do this, **except for Ticking** "**Alpha Is Transparency**", though not much changes if you don't.\
\
Once you have finished up, you can build your Assetbundle and load it into the game.\
\
**To Note: You can add as many sprites to your collection as you want, though it will take longer and longer to generate. You can also go back into the Collection and add new sprites / remove sprites if you've commited a Collection, as long as you Commit it again, and follow the required steps.**\
\
\
To be able to actually use it in the game, you'll first have to run a tiny bit of code.\
Run this method to load your Sprite Collection.

```csharp
YourCollectionReference = YourBundle.LoadAsset<GameObject>("YourSpriteCollection").GetComponent<tk2dSpriteCollectionData>();

```

This will load, process and return a usable sprite collection that you can access from anywhere.\
\
It is VERY advised to create a class from where you initialise all of your sprite collection datas, for cleanliness.&#x20;

\
\
How do you actually use it?\
\
The most common use will likely be items, as they only require one sprite (**unless they use VFX**), and ItemAPI already has a method for using pre-built sprite collections.

<figure><img src="../.gitbook/assets/image (253).png" alt=""><figcaption></figcaption></figure>

Using Planetside as an example, it accesses a pre-defined sprite collection, and feeds the sprite collection and the sprite ID from the collection.&#x20;

You can get the ID of the sprite you want by using multiple ways, but running **GetSpriteIdByName** is a favourite of mine as you just need to insert the sprites name into it and nothing else. You can also use GetSpriteById(), if you know the ID of the sprite. You can find the ID of your sprite by opening your sprite collection and clicking on the sprite.

<figure><img src="../.gitbook/assets/image (268).png" alt=""><figcaption></figcaption></figure>

For uses outside ItemAPI, here is an example:<br>

<figure><img src="../.gitbook/assets/image (19).png" alt=""><figcaption></figcaption></figure>

Simply getting the sprite component in your object is more than enough to be able to use bundled sprites., as long as you set the sprite collection to the correct one and use the pre-existing **SetSprite** method to set a sprite to your one.

##

## Creating a Sprite Animation

Tired of assigning hundreds of sprite numbers in a row to create _**one goddamn animation?**_ This is the perfect thing for you then!

You can create a new sprite collection from anywhere in the Unity Editor, by right clicking, then following:\
**Create > tk2d > Sprite Animation**



<figure><img src="../.gitbook/assets/image (237).png" alt=""><figcaption></figcaption></figure>

This will create a new Sprite Animation component. You can rename this to whatever you please.

<figure><img src="../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure>

Click on it, and press the "**Open Editor**" button.\
This will open up a somewhat complicated looking UI, but once you get used to it, its very helpful.

![](<../.gitbook/assets/image (192).png>)\
Here you can choose to **create a completely new clip** with default presets, or **Copy an existing one you've made**.\
\
Lets start with the top half on the right side.<br>

<figure><img src="../.gitbook/assets/image (243).png" alt=""><figcaption></figcaption></figure>

Here is an overview of every thing in here, that I know of.

**Name**: The name of your animation clip. **VERY important.**\
**Frames**: Non-changable, shows how many frames long your animation is.\
**Frame Rate**: Self explanatory, the amount of frames per second your animation plays at.\
**Wrap Mode**: the way in which your animation plays.

* **Loop**: Loops your animation once it reaches its end. Example: idle animations.
* **Loop Section**: Plays your animation normally, but once it finishes, it loops again **starting from the frame where you set the Loop Start option**. This option only appears with **Loop Section** selected. Example: Charge animations for guns.
* **Once**: Plays your animation once. Example: Firing animations in guns.
* **Ping Pong**: Once it finishes playing your animation, plays the animation again but with the frames reversed. Repeats forever.
* **Random Frame**: Genuinely no idea. Probably just picks a random frame from your clip to set its sprite to.
* **Random Loop**: Same as **Loop**, but instead of playing from the start of the clip, starts the animation from a random point in the animation clip.

The rest I dont know about or dont really care about.\
<br>

<figure><img src="../.gitbook/assets/image (251).png" alt=""><figcaption></figcaption></figure>

The Reverse Button here reverses all the frames currently in your clip.\
\
The Trigger button allows you to add a trigger to a frame. This is only really used in code. Remind me to show it off sometime.



<figure><img src="../.gitbook/assets/image (219).png" alt=""><figcaption></figcaption></figure>

These 2 buttons are fairly self-explanatory. \
**Play** plays the current animation in the clip while active.\
**Repeat, while active,** repeats the animation regardless if its a looping animation or not. If the animation doesn't loop by default, it will pause for a second before playing it again.



<figure><img src="../.gitbook/assets/image (214).png" alt=""><figcaption></figcaption></figure>

This is your frame timeline. You can add frames by pressing the \[+] button. I will mention it a few times during the next section.

<figure><img src="../.gitbook/assets/image (248).png" alt=""><figcaption></figcaption></figure>

\
\
_**Time for the fun stuff.**_

\
**Collection** makes you select a pre-existing sprite collection in your Unity Project to use sprites from. In other words, you'll need to make a sprite collection to be able to use this tool.\
**Sprite** lets you change the current sprite of the selected frame on the timeline. This can be either from a dropdown menu or a large menu with every sprite visible. You likely won't be using this much.

<figure><img src="../.gitbook/assets/image (197).png" alt=""><figcaption></figcaption></figure>

**Frames** lets you stretch how how many frames in the animation a sprite is. For example:

<figure><img src="../.gitbook/assets/image (222).png" alt=""><figcaption></figcaption></figure>

**Autofill \[1...9]** _will automatically place all sprites into your clip in numerical order_, as long as the sprites names are identical. Very practical for making simple animations quickly.<br>

**Autofill \[9...1]** likely does the same as above but in reverse numerical order, I don't really know. \
\
**Insert >** adds a sprite in front of the selected sprite into the clip with the same sprite as the currently selected frame.

**Insert <** adds a sprite behind the selected sprite into the clip with the same sprite as the currently selected frame.\
\
**Delete** deletes the currently selected sprite.

**Delete >** removes all frames that are in front of the currently selected frame.

**Delete <** removes all frames that are behind the currently selected frame.

<mark style="color:red;">**To Note: You can have as many unique clips in the Sprite Animator as you want, as long as every animation clip has unique names.**</mark>\
\
Once you are done, press "**Commit**", and it'll save your clips into the component.<br>

To actually use it in your code, add the component to your Assetbundle, and build your bundle to put it in. As mentioned above, you can do something similar to this to create an animation library accessible anywhere.<br>

<figure><img src="../.gitbook/assets/image (263).png" alt=""><figcaption></figcaption></figure>

Then, whereever you use a SpriteAnimator component, set the Library variable to your new Tk2dSpriteAnimation, like this:

<figure><img src="../.gitbook/assets/image (223).png" alt=""><figcaption></figcaption></figure>

Then, as long as the animation is in the Library, you can play it through code.<br>

<figure><img src="../.gitbook/assets/image (258).png" alt=""><figcaption></figcaption></figure>

\
And for example: setting up an enemy that uses bundled sprites:

[https://github.com/Some-Bunny/Modular/blob/master/Code/Enemies/BigDrone.cs](https://github.com/Some-Bunny/Modular/blob/master/Code/Enemies/BigDrone.cs)<br>

## USING ATTACH POINTS

Attach points can be used to define positions on sprites that you can access through code. Their most common use is in Guns, with guns using multiple attach points to place where things like casings fall out of your gun or where at any point the player is currently holding the gun.\
\
This example will be for use in guns, but you can use attachpoints for whatever you may need.

<figure><img src="../.gitbook/assets/image (378) (1).png" alt=""><figcaption></figcaption></figure>

Inside your sprite collection editor, there is an AttachPoint button. Press it to toggle AttachPoint mode.<br>

<figure><img src="../.gitbook/assets/image (379) (1).png" alt=""><figcaption></figcaption></figure>

Use the "Add AttachPoint" button and add these 4 attachpoints with SPECIFICALLY these names:\
**- PrimaryHand**\
**- SecondaryHand**\
**- Clip**\
**- Casing**\
**(You will only need to repeat this specific step once per Sprite Collection, after that you can simply just add these Attach Points by pressing "Add AttachPoint" or by using the dropdown menu in attach points.)**\
**(If you want to assign sprites to one handed weapons, you can simply not assign a SecondaryHand AttachPoint on whatever weapon sprites you need.)**\
\
**To actually assign positions in your sprite, simply just drag the positions to where you want them to be on the sprite.** <br>

<figure><img src="../.gitbook/assets/image (380).png" alt=""><figcaption></figcaption></figure>

And that's it! Your attach points will save when you rebuild the collection and should run right out of the box for hands positions.

## ADDITIONAL TOOLS

Not everything we have is built for assetbundle usage, so heres some replacements to older things that use the new assetbundle stuff. \
\
**NOTE: If you are using the Alexandria dependancy mod (which most mods do as it's part of the template mod), you will not need to add these, as they are already a part of Alexandria.**

{% file src="../.gitbook/assets/ProjectileToolbox.cs" %}

ProjectileToolbox adds 3 new methods:\
**SetProjectileCollisionRight(),**\
**AnimateProjectileBundle(),**\
and **AddTrailToProjectileBundle().**\
The arguments required for these should be self explanatory.\
<br>

{% file src="../.gitbook/assets/BeamToolbox.cs" %}

Mainly just a re-used BeamToolbox from Alexandria with some changes, the main difference being the new method:\
**GenerateBeamPrefabBundle()**\
<br>

{% file src="../.gitbook/assets/GunInt.cs" %}

A replacement to **GunExt** used for custom guns, its slightly modified to allow for all the **GunExt** features to work with assetbundled sprites. The **SetupSprite()** is nearly the same, save for the sprite collection data you have to feed it now.\
<br>

{% file src="../.gitbook/assets/GunJsonEmbedder.cs" %}

Very important for bundled guns. This allows you to embed all of your Gun Jsons into your DLL directly, as the old method will NOT work for bundled gun sprites.

<figure><img src="../.gitbook/assets/image (225).png" alt=""><figcaption></figcaption></figure>

Using the Modular mod as an example, this uses your current Assembly, the sprite collection in which all of your gun sprites are stored, and a file path to all of your embedded gun jsons.
