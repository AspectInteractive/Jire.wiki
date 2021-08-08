The PathFinding Algorithm is predominantly composed of the below modules.

| Module Name | Module Path | Module Description |
| ---- | ---- | ---- |
| [PathSearch.cs](PathSearch) | [/Pathfinder/PathSearch.cs](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Pathfinder/PathSearch.cs) | Contains the main pathfinding algorithm (A*), and is used by Pathfinder.cs and Mobile.cs. |
| [PathGraph.cs](PathGraph) | [/Pathfinder/PathGraph.cs](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Pathfinder/PathGraph.cs) | Contains the logic for developing a graph as used by the PathSearch module. |
| [Mobile.cs](Mobile) | [/Traits/Mobile.cs](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Traits/Mobile.cs) | A trait that defines a unit or object as movable. |
| [Locomotor.cs](Locomotor) | [/Traits/World/Locomotor.cs](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Traits/World/Locomotor.cs) | The  locomotor trait determines whether a given cell is traversable or not, and what cost is required for doing so. |