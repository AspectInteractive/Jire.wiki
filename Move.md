# Move

The Move.cs module contains several Move functions that are chosen depending on whether a destination, destination + distance, target unit, or other parameter is provided. These functions call the PathFinder or PathSearch modules to create the search graph (PathFinder calls PathSearch), which is then converted to a path within PathFinder, for use by the calling unit(s).