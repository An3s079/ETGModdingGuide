# Rooms

We now need to make our floors rooms, make sure to download RAT with custom enemy support, available here: [https://modworkshop.net/mod/30432](https://modworkshop.net/mod/30432)

![](<../.gitbook/assets/image (94).png>)

each floor should have over a hundred rooms, around 150 is best. Once we have done that we need to add our rooms into our mod. Create a new file in your resources folder for rooms.

![](<../.gitbook/assets/image (252).png>)

For this example, I will just be using expands rooms, so of course, don't copy this code exactly. Once all the rooms are in ModRooms we will need to go back to ModRoomPrefabs.

![](<../.gitbook/assets/image (254).png>)

![](<../.gitbook/assets/image (78).png>)

we now need to put the name of all of our rooms in here. _**do not include the path, just the room.**_

Now we need to scroll down to here:&#x20;

![](<../.gitbook/assets/image (24).png>)

we are going to uncomment these lines to give us the entrance and exit of our floor.

```csharp
Mod_Entrance_Room = RoomFactory.BuildFromResource("Mod/Resources/ModRooms/floorEntrance.room"); // these to need to be set up just like how you would get an item sprite
Mod_Exit_Room = RoomFactory.BuildFromResource("Mod/Resources/ModRooms/floorExit.room");
Mod_Entrance_Room.category = PrototypeDungeonRoom.RoomCategory.ENTRANCE;
```

_**make sure to add line 3**_

now come down here:

![](<../.gitbook/assets/image (63).png>)

and appropriately change the path for your mod

.&#x20;

![](<../.gitbook/assets/image (205).png>)

change this one too. <br>

uncomment this

![](<../.gitbook/assets/image (257).png>)

change the vector2 accordingly.
