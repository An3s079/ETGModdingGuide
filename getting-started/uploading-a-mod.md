---
description: Short guide for uploading a mod to thunderstore
---

# Uploading a Mod

Thunderstore requires 4 different things to upload a mod, but there are also a few best practices.

(these are all links lol, you can click them to scroll to one)

1. [#required-files](uploading-a-mod.md#required-files "mention")
2. [#override-folders](uploading-a-mod.md#override-folders "mention") (important if you want your file structure to stay the same)
3. [#making-modpacks](uploading-a-mod.md#making-modpacks "mention")

## Required Files <a href="#required-files" id="required-files"></a>

The three things _**required**_ are&#x20;

* manifest.json
* README.md
* icon.png&#x20;

everything else is optional, even your mod.&#x20;

### manifest.json

manifest should be set up like so,&#x20;

![](<../.gitbook/assets/image (296).png>)

and can be validated by using this page.&#x20;

[https://enter-the-gungeon.thunderstore.io/tools/manifest-v1-validator/](https://enter-the-gungeon.thunderstore.io/tools/manifest-v1-validator/)\
\
dependencies can be found on the mods page, for example, if you were to depend on BepInEx you would grab the dependency string from its page

![](../.gitbook/assets/dependsString.png)

### README.md

The README.md is basically your mods' description. Use this page to view how it will look on thunderstore.

[https://enter-the-gungeon.thunderstore.io/tools/markdown-preview/](https://enter-the-gungeon.thunderstore.io/tools/markdown-preview/)\
\
this runs off of markdown so you can have some text or embed things like gifs if you want.

### Icon.png

this icon is what is going to show up as your mod, ie. it's the picture shown here&#x20;

![](<../.gitbook/assets/image (295).png>)

and here when browsing&#x20;

![](<../.gitbook/assets/image (299).png>)

The icon _**must**_ be 256 pixels by 256 pixels

## Override folders

* plugins
* monomod (`.mm.dll` will implicitly install to a subdirectory within this folder)
* patchers
* core
* config

these folders in your mod will put them in the files from your mod into the corresponding bepInEx folder when installed via the mod manager, and will also keep the file structure.&#x20;

If you dont use the override folders, and your mod looks like this

![](<../.gitbook/assets/image (277).png>)

And its installed by the mod manager, it will look like this in the plugins folder

![](<../.gitbook/assets/image (303).png>)

However, if the mod went plugins/all the files then all the stuff like sprites etc. would have come out the same.&#x20;



## Making Modpacks

Making a modpack is pretty simple in thunderstore, you don't need to put the files from every mod you want when you upload, but rather, in your manifest.json, just add the dependency string of all the mods you want and they will automatically be downloaded when a user downloads with dependencies.
