# Gun Ammo Types

### Difficulty: 1/10 <img src="../../.gitbook/assets/difficulty_1.png" alt="" data-size="original">&#x20;

if you want to set the type of ammo clip your gun uses to something different than the usual default.

<div align="left"><img src="../../.gitbook/assets/image (127).png" alt=""></div>

you can do it by setting your guns default module's ammo type to something else, like so

```
 gun.DefaultModule.ammoType = GameUIAmmoType.AmmoType.FISH;
```

for this beautiful result &#x20;

![](<../../.gitbook/assets/image (133).png>)

however the GameUIAmmoType.AmmoType enum is limit to only these 13 basic types: SMALL\_BULLET , MEDIUM\_BULLET , BEAM , GRENADE , SHOTGUN , SMALL\_BLASTER , MEDIUM\_BLASTER , NAIL , MUSKETBALL , ARROW , MAGIC , BLUE\_SHOTGUN , SKULL , FISH.

however as you may have noticed, the game has many more types of ammo clips, and so in order to get something like pitchfork's fire clip you need to do this;

```
gun.DefaultModule.ammoType = GameUIAmmoType.AmmoType.CUSTOM;
gun.DefaultModule.customAmmoType = "burning hand";
```

to get this result.

![](<../../.gitbook/assets/image (85).png>)

a full list of all the different ammo types is in the "various lists of ids, sounds, etc" section.

[https://mtgmodders.gitbook.io/etg-modding-guide/various-lists-of-ids-sounds-etc./all-custom-ammo-types](https://mtgmodders.gitbook.io/etg-modding-guide/various-lists-of-ids-sounds-etc./all-custom-ammo-types)

it is also worth noting that if you're making a gun with a "final projectile" (like hammer or gunslingers gun) these lines also exist

`Gun.DefaultModule.finalAmmoType;`

`Gun.DefaultModule.finalCustomAmmoType;`

