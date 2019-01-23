Welcome to the ArmaScriptProfiler wiki!


stuff.
1. disable battleye (extension not whitelisted)
2. load the mod like any other mod.
3. You can set some Arma start parameters
`-profilerEnableInstruction` Profiles EVERY SINGLE script instruction, generates LOTS of data.
`-profilerEnableEngine` Only works in prof build (steam branch or Dwardens dropbox) please don't set this if you don't have prof. This add's all the Arma Engine Profiling to the output, only works with Tracy.

4. Start the Tracy GUI application
5. Either first go ingame and connect the GUI to the game, or do it before you start the game.
If you do it before, it will wait till the game starts and immediately connect, allowing you to profile the game start like preStart stuff.
6. Have fun.