## Getting started with ScriptHookVDotNet

Before you can start playing with ScriptHookVDotNet you need some prerequisites:
* GTA V
* [ScriptHookV](http://www.dev-c.com/gtav/scripthookv/)
* [ScriptHookVDotNet SDK](https://github.com/crosire/scripthookvdotnet)

## How to install ScriptHookVDotNet

1. Download the latest GitHub revision and compile it using Microsoft Visual Studio.
2. Copy `ScriptHookVDotNet.asi` to your GTA V directory.
3. Create a `scripts` folder in your GTA V directory (if not already happened).

**Hint**: _ScriptHookVDotNet supports compiled assemblies as well as C# or VB source files which all have to be placed into the `scripts` folder in your GTA V directory._

## Basic Knowledge

Every mod/script you write must inherit from the `Script` class. This class provides 3 events:
* `Tick`
* `KeyUp`
* `KeyDown`

Those 3 events provides the basic work area you can perfectly work with.

## Code example

Below you can find a basic sample mod that creates a vehicle in front of the own character perfectly heading 90° to the character to get on the car like a sir when pressing **Numpad0**.

```cs
using System;
using System.Drawing;
using System.Windows.Forms;
using GTA;
using GTA.Native;

class CreateVehicle : Script
{

    public CreateVehicle()
    {
        Tick += onTick;
        KeyUp += onKeyUp;
        KeyDown += onKeyDown;
    }

    private void onTick(object sender, EventArgs e)
    {
       
    }

    private void onKeyDown(object sender, KeyEventArgs e)
    {
        
    }

    private void onKeyUp(object sender, KeyEventArgs e)
    {
        if (e.KeyCode == Keys.NumPad0)
        {
            Vehicle vehicle = World.CreateVehicle(VehicleHash.Adder, Game.Player.Character.Position + Game.Player.Character.ForwardVector * 3.0f, Game.Player.Character.Heading + 90);
            vehicle.CanTiresBurst = false;
            vehicle.CustomPrimaryColor = Color.FromArgb(38, 38, 38);
            vehicle.CustomSecondaryColor = Color.DarkOrange;
            vehicle.PlaceOnGround();
            vehicle.NumberPlate = "SHVDN";
        }
    }
}
```

## Code-Snippets
This is a collection of some useful code-snippets made by users. Feeld free to add more!

* [Tick-System by Nacorpio](https://github.com/crosire/scripthookvdotnet/wiki/Tick-System-by-Nacorpio)

***

Now feel free to try out new things. There is already so much powerful stuff to play with.