# CollisionComponent
**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) < 
[CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html#class-canvasitem) < 
[Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node) < 
[Object](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object)

----------------------------------

This node is the primary way to add dynamic collisions to the simulation, to make it possible to have side-scrolling characters move in the world along with anything else collision would be needed for.

<br>

It accomplishes this by using a marching-squares algorithm to create contours, then uses Douglas-Peucker to simplify the contours, and finally utilizes Godot's [PhysicsServer2D](https://docs.godotengine.org/en/stable/classes/class_physicsserver2d.html)
to create static physics bodies.

<br><br>

***NOTE:** This node defines `_Notification()`, so if you are attaching a script to this node and using those functions, make sure to include `super()` in it so it still calls the parent class functions as well as whatever you put.*
<br>

----------------------------------

### Public Methods
| Return Type | Method |
| ------ | -------- |
| void | [InitSegmentsFromWorld()](#void-initsegementsfromworld) |
| void | [GenerateCollisions()](#void-generatecollisionschunk-chunk) |
| [SandInfo.Cell](sandinfo.md) | [GetCellNeighbor()](#sandinfocell-getcellneighborcell-cell-vector2i-neighbor) |
| void | [UpdateCollisionShapesInChunk()](#void-updatecollisionshapesinchunkchunk-chunk-listchain-completechains) |
| void | [CleanCollisions()](#void-cleancollisions) |
| int | [GetIntRepresentation()](#int-getintrepresentationchar-topleft-char-topright-char-bottomright-char-bottomleft) |
| Segment[] | [getIso()](#segment-getisoint-linestate-vector2-midpointtop-vector2-midpointleft) |
| double | [PerpendicularDistance()](#double-perpendiculardistancevector2-point-segment-line) |
| Vector2[] | [DouglasPeucker()](#vector2-douglaspeuckerdouble-epsilon-vector2-points) |



### Properties
| Type | Property |
| -------- | --------- |
| **Exported Properties** |
| [PowderSimulation](powdersimnode.md) | [Simulation](#powdersimulation-simulation) |
| bool | [MultithreadedGeneration](#bool-multithreadedgeneration) |
| bool | [SimplifyLines](#bool-simplifylines) |
| double | [DouglasPeuckerEpsilon](#double-douglaspeuckerepsilon) |
| bool | [autoGenerateCollisions](#bool-autogeneratecollisions) |
| **Non-Exported Properties** |
| float | [deltaCollisionGen](#float-deltacollisiongen) |
| float | [deltaPhysicsUpdate](#float-deltaphysicsupdate) |
| Dictionary<Vector2I, Rid> | [ChunkPosToBodyRID](#dictionaryvector2i-rid-chunkpostobodyrid) |

---------------------------------

### Method Descriptions

### `void` InitSegementsFromWorld()

Loops through all active chunks and re-generates their collisions.

<br>

--------------------------------------------

### `void` GenerateCollisions(`Chunk` chunk)

> - `Chunk chunk` - The chunk to generate collisions for.

Uses marching squares to get the collisions shapes inside `chunk` and creates physics shapes using PhysicsServer2D to then add those to the physics simulation.<br>
If `MultithreadedGeneration` is `true` then the contour generation will be sent to a separate thread.

<br>

--------------------------------------------

### [`SandInfo.Cell`](sandinfo.md) GetCellNeighbor(`Cell` cell, `Vector2I` neighbor)

> - `Cell cell` - The cell to get the neighbor from.
> - `Vector2I neighbor` - The transform to apply to the cell's position to find a neighbor from.

Used as an overload to `Cell.GetNeighbor()` to keep collision shapes inside their own chunks.

<br>

--------------------------------------------

### `void` UpdateCollisionShapesInChunk(`Chunk` chunk, `List<Chain>` completeChains)

> - `Chunk chunk` - The chunk to update the collisions of.
> - `List<Chain> completeChains` - The list to add the complete shapes to.

Uses PhysicsServer2D to create collision shapes. This function is called in GenerateCollisions(), so it should not need to be used.

<br>

--------------------------------------------

### `void` CleanCollisions()

Searches for and deletes collision bodies and shapes for chunks that aren't loaded in the simulation. Should not need to be used, since this happens automatically.

<br>

--------------------------------------------

### `int` GetIntRepresentation(`char` topLeft, `char` topRight, `char` bottomRight, `char` bottomLeft)

> - `char topLeft` - The binary character (0 or 1) that represents the top left in the group of cells.
> - `char topRight` - The binary character (0 or 1) that represents the top right in the group of cells.
> - `char bottomRight` - The binary character (0 or 1) that represents the bottom right in the group of cells.
> - `char bottomLeft` - The binary character (0 or 1) that represents the bottom left in the group of cells.

Returns the integer representation of the 4 bits used for the marching squares algorithm.

<br>

--------------------------------------------

### `Segment[]` getIso(`int` lineState, `Vector2` midpointTop, `Vector2` midpointLeft)

> - `int lineState` - The integer representation of the marching squares state. Generated by [GetIntRepresentation()](#int-getintrepresentationchar-topleft-char-topright-char-bottomright-char-bottomleft).
> - `Vector2 midpointTop` - The midpoint between the top two cells in the isoline group, in world space. Used to calculate the position of the points on the isoline.
> - `Vector2 midpointLeft` - The midpoint between the left two cells in the isoline group, in world space. Used to calculate the position of the points on the isoline.

Returns a C# array of Segments (custom struct, holds two end positions) with a size of 2 to represent the isoline (line generated with marching squares) with the correct world position.

<br>

--------------------------------------------

### `double` PerpendicularDistance(`Vector2` point, `Segment` line)

> - `Vector2 point` - The point to measure distance from.
> - `Segment line` - The line to measure distance from. (*Segment* is a custom struct that holds two Vector2 values for the endpoints of a line.)

Returns the distance from a given point to the closest point on a given line. See this [Wikipedia article.](https://en.wikipedia.org/wiki/Distance_from_a_point_to_a_line)

<br>

--------------------------------------------

### `Vector2[]` DouglasPeucker(`double` epsilon, `Vector2[]` points)

> - `double epsilon` - How small the distance between each point and a line between the point ahead and behind it can be before deleting the point.
> - `Vector2[] points` - The original line or shape to be simplified.

Simplifies a line defined by an array of points by recursively deleting points from the line while keeping the overall shape. See this [Wikipedia article.](https://en.wikipedia.org/wiki/Ramer–Douglas–Peucker_algorithm)

<br>

--------------------------------------------

--------------------------------------------

### Property Descriptions

### [`PowderSimulation`](powdersimnode.md) Simulation

The simulation to use when generating collisions.

---------------------------------------------

### `bool` MultithreadedGeneration

Whether to use multithreading to speed up time to generate collisions from the simulation. 
Does not speed up time to generate CollisionPolygon2D nodes, since operations on the scene tree are not thread-safe.

---------------------------------------------

### `bool` SimplifyLines

Whether to run every generated collision shape through a simplification algorithm in order to speed up physics calculations.

---------------------------------------------

### `double` DouglasPeuckerEpsilon

How small the distance between each point and a line between the point ahead and behind it can be before deleting the point. See [DouglasPeucker()](#vector2-douglaspeuckerdouble-epsilon-vector2-points).

---------------------------------------------

### `bool` autoGenerateCollisions

Whether to automatically generate collisions for any chunk that has detected changes in the last frame.

---------------------------------------------

### `float` deltaCollisionGen

The time it took the generation of collision contours to complete last frame(in milliseconds).

---------------------------------------------

### `float` deltaPhysicsUpdate

The time it took the generation of physics objects to complete last frame(in milliseconds).

---------------------------------------------

### `Dictionary<Vector2I, Rid>` ChunkPosToBodyRID

A dictionary used to organize PhysicsServer2D-generated body RIDs by the chunk they're in.

---------------------------------------------