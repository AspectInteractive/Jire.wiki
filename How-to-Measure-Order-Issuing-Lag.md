This is a simple guide to measuring order issuing lag, aka input lag when issuing orders. This is useful for determining whether an improvement to a pathfinding algorithm has reduced or increased the time between when the order was issued, to when the unit begins moving. This is critical to both the 'feel' of the game, and the player's ability to respond to changes in the game. We know that human reaction time varies from [100ms to 325ms](https://humanbenchmark.com/tests/reactiontime) before any game lag is introduced at all, so having as brief of an issuing lag as possible is critical for any competitive RTS game.

The process is quite simple and can be done in a variety of ways. For our approach, only two lines of code need to be added, as shown below:

1. The below line should be placed within the **Order()** function in OpenRA.Game\Orders\UnitOrderGenerator.cs, before all the existing lines of code (though it can be at the end as well, as the difference is too small to be measurable).

* `System.Console.WriteLine("Order issued at " + (System.DateTime.Now.Ticks / System.TimeSpan.TicksPerMillisecond));`

2. The below line should be placed within the **EvalPath()** function in OpenRA.Mods.Common\Activities\Move\Move.cs, *after* the getPath function call line, but before the return statement.

* `System.Console.WriteLine("Path created at " + (System.DateTime.Now.Ticks / System.TimeSpan.TicksPerMillisecond));`

3. Build the solution with the above changes, then run the game normally and enter the map editor via the "Extras" section. Find a two player map, delete the second player's spawn location (so there is only one player), and save the map with a slightly different name (e.g. append '_1player' to the end). This will now be a 1-player map, in order to prevent the Computer player from clogging up our console with orders being issued.

4. You are now ready to start saving timestamps from the game. First download and open [this Excel template](https://www.dropbox.com/s/upi4xpbfvmzvloz/PathCreation_TimeDeltaCalculator.xlsx?dl=0) that I prepared for calculating the time delta between an order being issued and a path being created (i.e. the order issue lag). Delete the existing data in column B from cell B3 onwards in sheets Test1 and Test2.

3. Next run the game via command line or an IDE such as Visual Studio, with the **Launch.Map=\<map-path-or-uid\>** parameter, using the map path or UID of the 1-player map you just created.

4. Once in the game, you must carefully issue orders to your unit, making sure it is fully stopped before issuing the next order (to speed up the process you can stop the unit prematurely by pressing S after issuing the move command). This is important, since while your unit is moving orders can still be issued, but path creation will be delayed until the unit is stationary again, due to units not being able to change direction mid-way between cells. 

> * _TIP: You can enter the command /terrain-geometry to see the terrain grid, as well as which cell your mouse is over, to ensure the orders you issue are of similar distance apart for example_

5. Close the game but do not close the console. First copy the entire text block from the last "Path created at .." to the first "Order issued at.." within the console to your clipboard, then paste it into either sheet "Test1" or "Test2" at cell B3 in the aforementioned Excel template. The formulas in columns A and C will update, and your average order issue lag will appear in cell C1.

6. (Optional) If you want to compare the issue lag from two different versions of the game, you can repeat the above process, only paste your resulting data in the opposite sheet to the one you initially pasted the data in (e.g. Test2 if you initially used Test1). Then the "comparison" sheet will provide the delta between the two averages, showing which version is faster.

> * _NOTE: Issue lag will be dependant on not just the pathfinder, but your current computer specs, other programs open, and the specifics of the orders you  are issuing to the unit (e.g. whether you are asking it to move around many obstacles vs. straight forward in an open field). Therefore if you require high accuracy repeatable results, it is important to ensure all variables are controlled._