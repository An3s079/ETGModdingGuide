# The Code of a Gun

### Difficulty: 4/10 <img src="../../.gitbook/assets/difficulty_4.png" alt="" data-size="original">&#x20;

Guns, as the heart of the game are quite simple to set up as your first one. However, as you become more experienced, you will eventually be able to push the boundaries as to what your gun can do.&#x20;

See below for a complete gun file that has all the basic stuff - but know that what's included in the file is far from all you can do with a gun. A more complex Template and Template Explained Gun will be provided _later_.

{% embed url="https://github.com/qaday123/BepInExExampleModItemsAndGuns/blob/main/ExampleHandgun.cs" %}
Class file for the ExampleGun in the Example Mod w/ Items and Guns example project.
{% endembed %}

This example code is included in the <mark style="color:green;">`Example Mod w/ Items and Guns`</mark>, and assumes that your project has <mark style="color:red;">**Alexandria**</mark> included, which it should do if you downloaded any of the example projects.

## Getting to Know Your Gun

The basic framework provided above contains many core aspects of your gun you should be aware of, and I'll try my best to explain what most things mean outside of the existing comments starting from the top of the code. <mark style="color:yellow;">Make sure to get familiar with very basic C# syntax as well!</mark>

### Overhead Setup

Only feel the need to read this section if you're not familiar with programming at all. if you have some programming experience - _a lot of these statements should be self explanatory_.

The code below should be what you see, after all of the `using` statements and your `namespace Mod`:&#x20;

{% code overflow="wrap" %}
```csharp
public class ExampleHandgun : GunBehaviour
{
    public static string internalName;
    public static int ID;
    public static void Add()
    {
        /* ... */

        /* yappage comments explained below */
        string FULLNAME = "Example Handgun";
        string SPRITENAME = "example_handgun";
        internalName = $"{Plugin.MODPREFIX}:{FULLNAME.ToID()}"; 

        Gun gun = ETGMod.Databases.Items.NewGun(FULLNAME, SPRITENAME);
        Game.Items.Rename($"outdated_gun_mods:{FULLNAME.ToID()}", internalName); //Renames default internal name -> internalName
        gun.gameObject.AddComponent<ExampleHandgun>();
        
        [...]
```
{% endcode %}

The very first line marks the creation of a [`Class`](https://www.w3schools.com/cs/cs_classes.php) that will be our gun. C# is an object oriented language, and classes are very important going forward, so make sure you have a basic idea of what these are!

**`SPRITENAME`** indicates what your gun sprite images will take the name of.&#x20;

**`internalName`** is what the console will use to indentify your gun. By default, it is comprised of your mod prefix (which sould be unique) and the **`FULLNAME`** of your gun, lowercased and with spaces replaced with '\_'.

<mark style="color:orange;">`NewGun()`</mark> creates your gun and gives you access to the object it creates so that we can edit its behaviour.

<mark style="color:orange;">`AddComponent<>()`</mark> is a Unity method that ensures that the gun object contains the behaviour defined in the class <mark style="color:blue;">`ExampleHandgun`</mark>.
