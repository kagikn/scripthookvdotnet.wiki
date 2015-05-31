Here you can find a collection of "How-To" guides on doing various things in C#.

**Quick Jump**

[Setting Vehicle Modifications](https://github.com/crosire/scripthookvdotnet/wiki/How-Tos#setting-vehicle-modifications)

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