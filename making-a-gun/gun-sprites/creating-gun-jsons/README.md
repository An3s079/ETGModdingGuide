# Creating Gun Jsons/Jtk2ds

Gun Jsons/Jtk2ds are files that accompany your sprites to indicate hand positions, or clip and casing ejection positions. Jtk2d files are formatted the same as JSON files, but have the benefit of not appearing in **r2modman's config editor**, and so are generally more used. Click [here ](./#converting-jsons-to-jtk2ds)to learn more about converting between Jsons and Jtk2ds in this tutorial.&#x20;

{% hint style="info" %}
<mark style="color:blue;">**Everything in this tutorial that applies to Json files also applies to Jtk2d files.**</mark>
{% endhint %}

* Each animation of a gun requires at least 1 Json for the first frame containing at least hand positions to function
* Jsons must be located in the same location as your gun's sprites
* For every frame that has a different position, that frame will need its own Json
* A Json tied to a specific frame must match that frame's sprite name
* If you have a series of frames that have the exact same position, you only need a Json for the first frame it occurs for

There are two main ways to create gun Jsons: using tools we have created, or manually (nowadays, we NEVER do it manually - the tools are MUCH better), however, both options will be available for guidance.

## CREATING JSONs

{% tabs %}
{% tab title="Using Tools" %}
### Difficulty (Gun Animation Editor): 1/10 <img src="../../../.gitbook/assets/difficulty_1.png" alt="" data-size="original">

The tools we have for creating jsons are great and are much easier than writing them manually. There are 3 available tools to use:

* Gun Animation Editor (adequately named <mark style="color:purple;">GAE</mark>)
* Gun Animation Editor 2 (<mark style="color:orange;">GAE2</mark>)
* Gun Animation Editor Reloaded (<mark style="color:yellow;">GAER</mark>)

Each of these is a more improved version of the one that came before - so the best one to use currently is <mark style="color:yellow;">**GAER**</mark> which this tutorial will cover how to use, if need be. Links to the other two will be available at the bottom.

**LINK TO&#x20;**<mark style="color:yellow;">**GAER**</mark>: [**https://github.com/pcrain/gungeon-modding-tools/releases**](https://github.com/pcrain/gungeon-modding-tools/releases)

Simply go to the most up-to-date version, and click on the _.exe_ file to download it. Nothing other than the .exe should be needed to run.

***

### USING GAER

BASICS

Open up the .exe, and then you should see a basic UI with buttons on the top left.

Click "Open Gun For Editing" (shortcut **Ctrl+O**) and navigate/type in the file path to your gun sprites, and choose one of your sprites to open.

You should be met with this:

<figure><img src="../../../.gitbook/assets/image (367).png" alt=""><figcaption></figcaption></figure>

From here you can enable/disable which parts of the json you wish to write and follow the binds to move each part to the location you want.

{% hint style="info" %}
<mark style="color:green;">Casing</mark> and <mark style="color:blue;">Clip</mark> positions can be freely enabled/disabled on a frame-frame basis,

But whether your gun uses <mark style="color:yellow;">1</mark> or <mark style="color:purple;">2</mark> hands must be consistent for **every frame** of **every animation** of your gun.
{% endhint %}

Ensure that you save each frame before moving on to the next - unless you have the _"Autosave on switch/exit"_ option enabled.

#### Advanced View

Advanced view looks like this:

<figure><img src="../../../.gitbook/assets/image (368).png" alt=""><figcaption></figcaption></figure>

This contains more options and additional information regarding hotkeys and each part of the json. Use either view depending on how much information you want on the screen at once!

The only hotkey of note would be **Ctrl + T - "Translate Gun Data"** which takes an entire animation and translates all of the offsets by a desired amount. This is mainly useful if your sprite size has changed or if only minor adjustments are made:

<figure><img src="../../../.gitbook/assets/image (369).png" alt=""><figcaption></figcaption></figure>

The "_Paste?_" checkboxes at the left of each option indicate whether you want to copy/paste specific parts of each json, useful if you like doing each part of the json one at a time or if you don't want a frame you're copying into to have a <mark style="color:green;">Casing</mark> position, etc.

<figure><img src="../../../.gitbook/assets/image (364).png" alt=""><figcaption></figcaption></figure>

#### Options

Clicking "_Show Options_" brings up a drop-down menu that looks like this:

<figure><img src="../../../.gitbook/assets/image (366).png" alt=""><figcaption></figcaption></figure>

Most of these options are self-explanatory, but a few that aren't are described below:

* _Autosave on switch/exit_ - autosaves changes made to each frame as a json file in your directory upon switching frames/exiting the program
* _Show hand sprite overlay_ - with this disabled, hands will appear as a small circle instead of how they would look in game. Toggle at your preference
* _Make backups when batch translating_ - when using the "Batch Translate" tool (shown in advanced view) you can choose to make a _backup_ of your previous jsons _juuust in case something goes horribly wrong._ The backups will appear in a seperate folder in your directory:

<figure><img src="../../../.gitbook/assets/image (372).png" alt=""><figcaption></figcaption></figure>

* _Export as .jtk2d instead of .json_ - highly reccommended, as explained previously, exports all jsons as jtk2ds, which makes no functional difference but prevents them from showing up where they shouldn't
* _High DPI Display_ _(WIP)_ - makes the screen resolution BIG if you like it that way (WIP so if it sucks don't hate it)

### Demo Video

{% file src="../../../.gitbook/assets/GAER Demo.mp4" %}
Demo video for the basics of GAER
{% endfile %}

***

### Older versions of GAE

Access the original GAE and GAE 2 using this link:

{% embed url="https://thunderstore.io/c/enter-the-gungeon/p/TeamGAE/Gun_Animation_Editor/" %}

Click "Manual Download" and extract the files normally.
{% endtab %}

{% tab title="Manual" %}
### Difficulty (Manual): 2/10 <img src="../../../.gitbook/assets/difficulty_2.png" alt="" data-size="original">&#x20;

Now, if you want to make a json the old-fashioned way (Why?!) or your sprite is too large to fit in the editor you will have to manually create a json for each frame.&#x20;

Here is an example of a one-handed json:

{% file src="../../../.gitbook/assets/ancient_katana_idle_001.json" %}
One-handed Json
{% endfile %}

```
"name": "PrimaryHand",
"position": {
   "x": 0.0001,
   "y":0.0001,
   "z": 0.0
},
```

Here, the values of "x", and "y" have to be replaced with wherever you want the hand -where each pixel is 0.0625. These start from the bottom left of your sprite. Check out Pixel Measurement Conversions for some conversions.\
\
Two-handed json example:

{% file src="../../../.gitbook/assets/electric_sword_idle_001.json" %}
Two-handed Json
{% endfile %}
{% endtab %}
{% endtabs %}

## CONVERTING JSONS TO JTK2Ds

Since Jsons and Jtk2ds are completely the same format, the only thing you need to do to convert from the two is to rename the file extension. In Windows 11 by default, file extensions are _hidden_, and you you need to enable them to rename the extension:

<figure><img src="../../../.gitbook/assets/image (373).png" alt=""><figcaption><p>Go to View > Show > File name extensions</p></figcaption></figure>

This can be quite tedious to do en masse, however, so one of us made a tool to convert a folder full of jsons into jtk2d:

{% embed url="https://github.com/SpecialAPI/JsonToJtk2d/releases" %}

Just drag the folder with your jsons onto the .exe and you should be good to go! Don't worry if your sprites are in there - etc. the program should automatically ignore those files.
