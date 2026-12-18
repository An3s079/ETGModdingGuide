---
description: Finally, we get to the fun stuff.
---

# Gun Stats and Projectile Modules

Now we get to a more intricate Gungeon system: If you are unaware of how projectiles and projectile modules function, it is recommended that you read up on that here before continuing.

Just a heads up, this section and probably other sections going forward won't be going through the template code in chronological order, and will only be focusing on the topic content. You'll have to find where the blocks of code are located yourself - which shouldn't be too bad with some light scrolling.

## Projectiles vs ProjectileModules

**A projectile is NOT the same as a&#x20;**<mark style="color:blue;">**ProjectileModule**</mark>. They are different classes that control different things, and understanding their roles can help you search for different aspects to change should there be any lacking documentation.

You can think of the <mark style="color:blue;">**ProjectileModule**</mark> as the component of _the gun_ that links the projectiles being fired to your gun, while the <mark style="color:green;">**Projectile**</mark> itself is the object cloned and sent off to travel towards an enemy. The Module handles things like ammo cost of a projectile, fire rate, and spread etc. as will be explained below.&#x20;

The <mark style="color:green;">**Projectile**</mark> itself contains it's own relevant information - how much damage it does, how fast it travels, what happens when it collides with an enemy, etc. These can be independent of the gun. We will go over projectiles more [later](setting-up-projectiles/). One module only fires one projectile at a time, but multiple types of projectiles can be contained in a single <mark style="color:blue;">**ProjectileModule**</mark> if you plan to fire different types of projectiles.

<figure><img src="../../.gitbook/assets/projmoddiagram.png" alt=""><figcaption><p>professionally made diagram to illustrate the difference</p></figcaption></figure>

## ProjectileModules

### Adding a Module

Todo

### Editing the Module

Todo
