This is a collection of some useful code-snippets made by users. Please feel free to add more!

**Quick Jump**

* [Tick-System by Nacorpio](https://github.com/crosire/scripthookvdotnet/wiki/Code-Snippets#tick-system-by-nacorpio)
* [Logger Helper](https://github.com/crosire/scripthookvdotnet/wiki/Code-Snippets#logger-helper)

***

## Tick-System by Nacorpio

For those of you who find it very frustrating to work with ticks, I have come up with a solution.
I don't know how many of you who would find this useful, but I do at least.

You just implement this abstract class, and you'll be ready to go.

An example on how you could use IsActive, is when wrapping around peds.
This can also be found in my mod, which you can see on my Github page.
You could make it tick only when the ped is alive, and so on. 
``IsActive = Ped != null && Ped.IsAlive;``

Basically, it organizes the ticks, and makes the whole thing a lot easier.
You can also give any instance a lifespan.

If you still don't understand why you should use an updater, check my mod out:

https://github.com/Nacorpio/GTA-Z/blob/master/GTAZ/Controllable/ControllableEntity.cs  
https://github.com/Nacorpio/GTA-Z/blob/master/GTAZ/Controllable/ControllablePed.cs  
https://github.com/Nacorpio/GTA-Z/blob/master/GTAZ/Controllable/ControllableVehicle.cs  
https://github.com/Nacorpio/GTA-Z/blob/master/GTAZ/Peds/ZombiePed.cs

```c#
public abstract class Updater
{
    private bool _active = false;

    private int _activeTick;
    private int _inactiveTick;

    private readonly int _startTick;
    private int _tick;

    private Dictionary<int, Action> _actionQueue = new Dictionary<int, Action>(); 

    protected Updater(int startTick = 0)
    {
        _tick = startTick;
        _startTick = startTick;
    }

    public void Tick()
    {
        OnUpdate(_tick);

        if (_actionQueue.ContainsKey(_tick))
        {
            _actionQueue[_tick].Invoke();
        }

        if (_tick == 0 || _tick == _startTick)
        {
            OnFirstUpdate();
        }

        if (_active)
        {
            _inactiveTick = 0;

            OnActiveUpdate(_activeTick, _tick);

            if (_activeTick == 0) {
                OnFirstActiveUpdate(_tick);
            }

            _activeTick++;
        }
        else
        {
            _activeTick = 0;

            OnInactiveUpdate(_inactiveTick, _tick);

            if (_inactiveTick == 0)
            {
                OnFirstInactiveUpdate(_tick);
            }

            _inactiveTick++;
        }

        _tick++;
    }

    /// <summary>
    /// Fired everytime a tick has been made.
    /// </summary>
    /// <param name="tick">The total amount of ticks.</param>
    protected abstract void OnUpdate(int tick);

    /// <summary>
    /// Fired on the absolute first update.
    /// </summary>
    protected abstract void OnFirstUpdate();

    /// <summary>
    /// Fired everytime a tick has been made while active.
    /// </summary>
    /// <param name="activeTick">The current tick on this activity state.</param>
    /// <param name="tick">The total amount of ticks.</param>
    protected abstract void OnActiveUpdate(int activeTick, int tick);

    /// <summary>
    /// Fired everytime a tick has been made while inactive.
    /// </summary>
    /// <param name="inactiveTick">The current tick on this activity state.</param>
    /// <param name="tick">The total amount of ticks.</param>
    protected abstract void OnInactiveUpdate(int inactiveTick, int tick);

    /// <summary>
    /// Fired the first time an active update has been made.
    /// </summary>
    /// <param name="tick">The total amount of ticks.</param>
    protected abstract void OnFirstActiveUpdate(int tick);

    /// <summary>
    /// Fired the first time an inactive update has been made.
    /// </summary>
    /// <param name="tick">The total amount of ticks.</param>
    protected abstract void OnFirstInactiveUpdate(int tick);

    public Dictionary<int, Action> ActionQueue { get { return _actionQueue; } set { _actionQueue = value; }} 

    /// <summary>
    /// Returns the tick of which the ticking started.
    /// This isn't always 0, as the StartTick can be set.
    /// </summary>
    public int StartTick { get { return _startTick; }}

    /// <summary>
    /// Returns how many times this Updating instance has ticked.
    /// </summary>
    public int Tick { get { return _tick; } }

    /// <summary>
    /// If active, returns how many times it has been ticked during its session.
    /// </summary>
    public int ActiveTicks { get { return _activeTick; }}

    /// <summary>
    /// If inactive, returns how many times it has been ticked during its session.
    /// </summary>
    public int InactiveTicks { get { return _inactiveTick; }}

    /// <summary>
    /// Returns whether this Updating instance is active.
    /// </summary>
    public bool IsActive
    {
        get { return _active; }
        protected set { _active = value; }
    }
}
```

***

## Logger Helper

As you cannot currently log items to the main ScriptHookVDotNet.log file, you can use this helper class to log events to a file of your choosing.

```cs
using System;
using System.IO;

/// <summary>
/// Static logger class that allows direct logging of anything to a text file
/// </summary>
public static class Logger
{
    public static void Log(object message)
    {
        File.AppendAllText("MyModLogFile.log", DateTime.Now + " : " + message + Environment.NewLine);
    }
}
```

Usage:

`Logger.Log("This will get written to the log!");`

Result:

`31/05/2015 15:06:23 : This will get written to the log!`