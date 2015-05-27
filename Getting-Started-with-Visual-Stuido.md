After downloading the ScriptHookVDotNet...

_I am using Visual C# 2010, these instructions should work for newer versions._

1. Create a new visual studio project of the "Class Library" type.
2. Right click 'References" on the right, then .NET at the top. Find "System.Drawing", press 'ok'.
3. Repeat the step to add "System.Windows.Forms".
4. Open the add reference window again, this time choose 'browse'.
5. Browse to your copy of 'ScriptHookVDotNet.dll', select the file and press 'ok'.
6. Copy the sample script from the 'getting started' page, and paste this into 'script.cs'
7. Save the 'solution'.
8. Copy the script.cs file to your '/scripts/' directory to run your code in-game.


**Compiling your code to a DLL.**

Simply press F6 (F7 in newer versions), or choose debug>build solution (from the top).
Copy your compiled DLL over to your /scripts/ folder, and run the game.