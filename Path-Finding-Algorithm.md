The Path Finding Algorithm is predominantly composed of the below modules.

| Module Name | Module Path | Module Description |
| ---- | ---- | ---- |
| [PathSearch.cs](PathSearch) | [/Pathfinder/PathSearch.cs](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Pathfinder/PathSearch.cs) | Contains the main pathfinding algorithm (A*), and is used by Pathfinder.cs and Move.cs. |
| [PathGraph.cs](PathGraph) | [/Pathfinder/PathGraph.cs](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Pathfinder/PathGraph.cs) | Contains the logic for developing a graph as used by the PathSearch module. |
| [PathFinder.cs](PathFinder) | [/Traits/World/PathFinder.cs](https://github.com/OpenRA/OpenRA/blob/6810469634d43a7a3e8ab2664942e162c3f4436a/OpenRA.Mods.Common/Traits/World/PathFinder.cs) | The PathFinder module is used to create a path from a completed Path search (see PathSearch module), as well as call the Path Search module in some cases.
| [Mobile.cs](Mobile) | [/Traits/Mobile.cs](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Traits/Mobile.cs) | A trait that defines a unit or object as movable. |
| [Locomotor.cs](Locomotor) | [/Traits/World/Locomotor.cs](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Traits/World/Locomotor.cs) | The  locomotor trait determines whether a given cell is traversable or not, and what cost is required for doing so. |
| [Move.cs](Locomotor) | [/Activities/Move/Move.cs](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Traits/World/Locomotor.cs) | Main module for the Move command |