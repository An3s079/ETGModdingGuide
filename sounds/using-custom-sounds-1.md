---
hidden: true
---

# (OUTDATED) Using Custom Sounds

### Difficulty: 5/10 <img src="../.gitbook/assets/difficulty_5.png" alt="" data-size="original">&#x20;

INFORMATION ON THIS PAGE IS OUTDATED, AS THERE ARE NOW BETTER TOOLS AND APIS IN PLACE FOR SOUND MANAGEMENT. PLEASE REFER TO THE [**Using Custom Sounds**](using-custom-sounds.md) AND [**Customizing Gun Sounds**](customising-gun-sounds.md) PAGES IN THE SIDEBAR FOR AN UP TO DATE GUIDE&#x20;

## Preparing Your Mod

You will need to prepare your mod to be able to see and load 'sound banks', bundled collections of audio files created by Wwise/other more convenient tools.

1. Add this static variable to your main module class, outside of any method.

```csharp
public static <your modules class> instance;
```

&#x20;2\. Add the following code in the Start() method of your main module to set the variables you just created.

```csharp
instance = this;
```

Now we can move on to the code part: You want to drop these classes into your project.

{% file src="../.gitbook/assets/AudioResourceLoader (1).cs" %}

{% file src="../.gitbook/assets/resourceLoaderSoundbanks (2).cs" %}

Make sure to replace namespaces and class names appropriately.

When you create a soundbank in wwise it will have a name, so to load it you will want to do this in your module:

do this version if you want to load from a folder:

<mark style="color:purple;">`AudioResourceLoader.loadFromFolder("mod name");`</mark>

and do this if you want to load it from your dll as an embedded resource (this is better):\
<mark style="color:purple;">`AudioResourceLoader.loadFromAssembly("<bank name>.bnk", "mod name");`</mark>

{% tabs %}
{% tab title="Python Audio Bank Generator" %}
{% embed url="https://github.com/pcrain/gungeon-modding-tools/blob/master/gen-gungeon-audio-bank.py" %}

three dots in top right -> download

Make sure you have python installed on your device.

\[Rest of the tutorial/Documentation]
{% endtab %}

{% tab title="Wwise Editor..." %}
### Difficulty: 5/10&#x20;

## Installing Wwise

Custom sounds can pose a significant challenge at first, but become progressively easier with practice.&#x20;

1. Download the Wwise launcher from the link below. This will require making an Audiokinetic account.

{% embed url="https://www.audiokinetic.com/download/" %}

2\. Inside of the Wwise launcher, install Wwise version 2017.2.10. This is the necessary version, as it is the only one compatible with Enter the Gungeon.

![](../.gitbook/assets/wwise_launcher.JPG)

## Using Wwise

First things first make sure you have wwise v. 2017.2.10. open up wwise and select new <br>

![](<../.gitbook/assets/New Button.png>)

Name it whatever you want

you should now see something like this

![](<../.gitbook/assets/image (61).png>)

at Default Work Unit right-click and select > Import Audio Files

![](<../.gitbook/assets/image (56).png>)

Make sure import mode and import as is the same as this&#x20;

![](<../.gitbook/assets/image (121).png>)

now just drag in any sound files you have into that window, (must be a .wav file), then select import&#x20;

![](<../.gitbook/assets/image (72).png>)

now if you expand Default Work unit you should see your sound files.

![](<../.gitbook/assets/image (115).png>)

Now, we want to make our audio affected by the in-game audio settings, so first, you want to select Game Sync in the top left.

![](<../.gitbook/assets/image (71).png>)

Then Right-Click Default Work Unit under the GameParameters folder, select new child, then Game Parameter ![](<../.gitbook/assets/image (304).png>)

![](<../.gitbook/assets/image (319).png>)

name it VOL\_SFX

![](<../.gitbook/assets/image (34).png>)

then do it another time but name it VOL\_MUS&#x20;

and then do it one more time but name it VOL\_UI

now you select your audio file back in the Audio tab, and this should show up&#x20;

![](<../.gitbook/assets/image (84).png>)

select RTPC at the top

![](<../.gitbook/assets/image (60).png>)

then, at the bottom select the little 3 arrows

![](<../.gitbook/assets/image (286).png>)

![](<../.gitbook/assets/image (174).png>)

and press voice volume at the bottom&#x20;

![](<../.gitbook/assets/image (139).png>)

then, select the second arrows&#x20;

![](<../.gitbook/assets/image (170).png>)

select VOL\_SFX if you want it to get affected by sound volume,

select VOL\_MUS if you want it to get affected by music volume,

or select VOL\_UI if you want it to get affected by ui volume.

![](<../.gitbook/assets/image (184).png>)

do this for any audio files you have.

now back in the audio tab we right-click our sound and select New Event > Play

![](<../.gitbook/assets/image (180).png>)

In the bottom Left event viewer, you should now see Play\_YourFileName

![](<../.gitbook/assets/image (160).png>)

do this for all of your audio files.

now at the top, we need to go to Layouts and select SoundBank

![](<../.gitbook/assets/image (150).png>)

you should now see this

![](<../.gitbook/assets/image (124).png>)

Press New

![](<../.gitbook/assets/image (167).png>)

And name it whatever you want&#x20;

![](<../.gitbook/assets/image (141).png>)

click ok.

if you expand Default Work Unit you should see your Soundbank.

![](<../.gitbook/assets/image (326).png>)

now select your soundbank and look at the SoundBank editor at the bottom.

![](<../.gitbook/assets/image (129).png>)

now drag in all the event from your event viewer into the soundbank editor, they should show up&#x20;

![](<../.gitbook/assets/image (45).png>)

now check these buttons in the soundbank manager

![](<../.gitbook/assets/image (76).png>)

enable your soundbank&#x20;

![](<../.gitbook/assets/image (89).png>)

now select generate and drag your soundbank into your mod folder&#x20;

![](<../.gitbook/assets/image (265).png>)

it should now work.

if you don't know where it generated you can check/change it in user settings

![](<../.gitbook/assets/image (48).png>)

Check Override sound banks if you want to change it&#x20;

![](<../.gitbook/assets/image (92).png>)

to play your sound effect simply in code type

```csharp
AkSoundEngine.PostEvent("The_Event_For_The_sound", whateverGamobjectShouldPlayIt);
```

the event in my example was Play\_Bonk.


{% endtab %}
{% endtabs %}
