# SimInteractionComponent
**Inherits:** [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) < 
[CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html#class-canvasitem) < 
[Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node) < 
[Object](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object)

----------------------------------------

This node is the primary way to detect which elements, and how many, are touching a character or object. <br>
It can be used for things like altering movement in water, or taking damage in acid.

----------------------------------------

### Public Methods
| Return Type | Method |
| ------ | -------- |
| Dictionary<Elements.AllElements, int\> | [GetElementOverlaps()](#dictionaryelementsallelements-int-getelementoverlaps) |
| Godot.Collections.Dictionary<StringName, int\> | [GetElementOverlapsGD()](#godotcollectionsdictionarystringname-int-getelementoverlapsgd) |
| List<SandInfo.Chunk\> | [GetOverlappingChunks()](#listsandinfochunk-getoverlappingchunks) |

### Properties

| Type | Property |
| ------ | -------- |
| **Exported Properties** |
| CollisionShape2D | [Shape](#collisionshape2d-shape) |
| [PowderSimulation](powdersimnode.md) | [Simulation](#powdersimulation-simulation) |

----------------------------------------

### Method Descriptions

### `Dictionary<Elements.AllElements, int>` GetElementOverlaps()

Searches every Cell in the chunks that overlap the given `Shape` and returns those that overlap the `Shape`.
<br>

> Returns a C# Dictionary that contains the Elements that overlap the given `Shape` and how many times they appear.

<br>

--------------------------------------------

### `Godot.Collections.Dictionary<StringName, int>` GetElementOverlapsGD()

Searches every Cell in the chunks that overlap the given `Shape` and returns those that overlap the `Shape`.
<br>

Equivalent to [GetElementOverlaps()](#dictionaryelementsallelements-int-getelementoverlaps), except it returns a data type usable in GDScript scripts.

<br>

> Returns a Godot Dictionary that contains the Elements (StringName instead of C# enum) that overlap the given `Shape` and how many times they appear.

<br>

--------------------------------------------

### `List<SandInfo.Chunk>` GetOverlappingChunks()

Searches all active chunks in `Simulation` and returns a list of chunks that overlap the given `Shape`.
<br>

> Returns the chunks that overlap `Shape`.

<br>

--------------------------------------------

--------------------------------------------

### Property Descriptions

### `CollisionShape2D` Shape

The CollisionShape2D used to detect the cells that are touching the object. If the CollisionShape2D is created without a CollisionObject2D parent, the warning displayed in the editor can be ignored.

---------------------------------------------

### [`PowderSimulation`](powdersimnode.md) Simulation

The PowderSimulation node used to get the cells for interaction.

---------------------------------------------