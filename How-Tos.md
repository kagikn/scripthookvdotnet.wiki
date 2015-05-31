Here you can find a collection of "How-To" guides on doing various things in C#.

**Quick Jump**

* [Setting Vehicle Modifications](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#setting-vehicle-modifications)
* [Spawn Props](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#spawn-props)
* [Spawn Pickups](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#spawn-pickups)
* [Spawn Peds](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#spawn-peds)
* [Change Player Skin](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#change-player-skin)
* [Set Ped Props](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#set-ped-props)
* [Set Ped Relationships](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#set-ped-relationships)

***

## Setting Vehicle Modifications

Quite a common thing to want to do is change the modifications _(bumpers, spoilers, engine upgrades, etc)_ on a vehicle.

This can be achieved easily with the `vehicle.SetMod()` method, however there are a few things you need to do before you can use it.

#### 1. Call the native hash function "SET_VEHICLE_MOD_KIT" like so:

```cs
Function.Call(Hash.SET_VEHICLE_MOD_KIT, vehicle.Handle, 0);
```

If you do not do this, calling `SetMod()` on a vehicle will do nothing.

#### 2. Find out the modIndex of the mod you want to apply

To do this, you'll need to go to an LS Customs in game, open the menu section for the mod you want to apply (eg. Bumpers) and count down the list to the mod you want **starting at zero**.

ie. The second mod on the list will be number `1` when you call it in your code.

#### 3. Apply the mods you want

```cs
vehicle.SetMod(VehicleMod.FrontBumper, 3, true);
vehicle.SetMod(VehicleMod.RearBumper, 1, true);
```

#### Full code example:

```cs
// 5 meters in front of the player
var position = Game.Player.Character.GetOffsetInWorldCoords(new Vector3(0, 5, 0));

// At 90 degrees to the players heading
var heading = Game.Player.Character.Heading - 90;

var vehicle = World.CreateVehicle(VehicleHash.Dubsta, position, heading);

vehicle.DirtLevel = 15f;
vehicle.CustomPrimaryColor = Color.White;
vehicle.CustomSecondaryColor = Color.Black;
vehicle.NumberPlate = "GTA V";

vehicle.PlaceOnGround();

// Set the vehicle mods
Function.Call(Hash.SET_VEHICLE_MOD_KIT, vehicle.Handle, 0);
vehicle.SetMod(VehicleMod.FrontBumper, 3, true);
vehicle.SetMod(VehicleMod.RearBumper, 1, true);
vehicle.SetMod(VehicleMod.Hood, 2, true);
```

***

## Spawn Props

**Getting Started**

Before you can spawn a prop, you will first need to know the entity hash code for the prop you wish to spawn.

[props.txt](http://ecb2.biz/releases/GTAV/lists/props.txt) lists most props in the game, while [objects.txt](http://ecb2.biz/releases/GTAV/lists/objects.txt) lists most objects in the game.

You can search these lists by pressing `Ctrl + F` in your browser and typing something, like "fire" to find the Fire Extingisher.

**Spawning the prop**

To spawn the prop, you will need to first load its model. Then you can call `World.CreateProp` to create the required prop at a specified location and heading.

```cs
// Create a campfire model
var model = new Model("prop_beach_fire");
model.Request(250);

// Check the model is valid
if (model.IsInCdImage && model.IsValid)
{
	// Ensure the model is loaded before we try to create it in the world
    while (!model.IsLoaded) Script.Wait(50);

    // Create the prop in the world
    World.CreateProp(model, Game.Player.Character.GetOffsetInWorldCoords(new Vector3(0, 5, 0)), true, true);
}

// Mark the model as no longer needed to remove it from memory.
model.MarkAsNoLongerNeeded();
```

***

## Spawn Pickups

Spawning pickups is slightly different to spawning props.

_todo_

***

## Spawn Peds

To spawn a ped you'll use the `World.CreatePed()` method like so:

```cs
// Create a hooker 5 meters in front of the player
World.CreatePed(PedHash.Hooker02SFY, Game.Player.Character.GetOffsetInWorldCoords(new Vector3(0, 5, 0)));
```

To change the properties of the ped, create a variable and set this method to it:

```cs
var ped = World.CreatePed(PedHash.Hooker02SFY, Game.Player.Character.GetOffsetInWorldCoords(new Vector3(0, 5, 0)));

// Set some properties
ped.CanBeDraggedOutOfVehicle = false;
ped.Armor = 75;
ped.Weapons.Give(WeaponHash.APPistol, 500, true, true);
```

To make the ped do things, you'll need to use the `Task` property:

```cs
// Make the ped aim at the player for 5 seconds
ped.Task.AimAt(Game.Player.Character, 5000);

// Make the ped fight against the player
ped.Task.FightAgainst(Game.Player.Character)
```

There are many Tasks that peds can perform. Use intellisense to explore the list of `ped.Task.` items.

***

## Change Player Skin

To change the skin of the player, you first need to load the skin model into memory, then assign it to the player.

```cs
// Request Devin Weston's character model
var characterModel = new Model(PedHash.Devin);
characterModel.Request(500);

// Check the model is valid
if (characterModel.IsInCdImage && characterModel.IsValid)
{
	// If the model isn't loaded, wait until it is
    while (!characterModel.IsLoaded) Script.Wait(100);

    // Set the player's model
    Function.Call(Hash.SET_PLAYER_MODEL, Game.Player, characterModel.Hash);
    Function.Call(Hash.SET_PED_DEFAULT_COMPONENT_VARIATION, Game.Player);
}

// Delete the model from memory after we've assigned it
characterModel.MarkAsNoLongerNeeded();
```

**Note:** `ped.Model` does not have a setter so you cannot directly set it with `ped.Model = characterModel`

***

## Set Ped Props

_Todo_

***

## Set Ped Relationships

_Todo_