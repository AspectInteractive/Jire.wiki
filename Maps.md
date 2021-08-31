# Maps

Maps are defined using Templates. A template is a collection of tiles, and varies depending on the tileset being used. A tileset is a theme or biome, such as SNOW or DESERT, and represents a different setting for the map. This tileset is stored within world.Map.Rules.TerrainInfo, and can be accessed via the GetTerrainTileInfo() function of the ITerrainInfo interface. This relies on the map.bin file that exists with every map. Map.bin contains a type and index for each tile, which are read through as 16 bit and 8 bit unsigned integers respectively. The index increments by (X mod 4 + (Y mod 4)) * 4 whenever it reaches a max value.

When a map is created via the map editor, a map.bin file is generated. This 