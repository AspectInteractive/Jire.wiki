# Path Graph

PathGraph.cs is primarily used for its GetConnections() function, which obtains a list of all directed neighbours from that cell. The neighbours are directed since they are chosen based on the direction the cell is moving toward. This movement is defined by "position - previousPos", which chooses one of the 8 possible neighbour sets below (see yellow and orange cells for the neighbours) based on the direction (defined in dx,dy) the cell is moving toward. From this chosen neighbour set, each connection and its calculated cost (using information from the [Locomotor](Locomotor) trait) is added to a list of valid neighbours, to be returned to the PathSearch module.

![Neighbours from PathGraph GetConnections()](https://i.postimg.cc/mrv6vnm8/pathgraph-cellschecked.png)