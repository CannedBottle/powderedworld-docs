# Character Interaction

Character interaction with the world, in this tutorial, covers anything that can be solved by detecting what elements the character is in.
These are ideas like water movement or taking damage in acid.
<br><br>

To do these things with Powdered World Engine, you can use the [SimInteractionComponent](../siminteractioncomponent.md) node.

---------------------------------

## Sections


- [Setting up a SimInteractionComponent](#setting-up-a-siminteractioncomponent)

- [Getting Overlap Data](#getting-overlap-data)

---------------------------------

## Setting up a SimInteractionComponent

- Create the [SimInteractionComponent](../siminteractioncomponent.md), preferably as a child of the character you want to interact with the simulation

- Set the `Simulation` property to the [PowderSimulation](../powdersimnode.md) you want it to interact with

- Set the `Shape` property to a CollisionShape2D that represents the shape of the character 
> If this is a child of a CharacterBody2D or has a CollisionShape2D sibling with the right shape, just use the shape associated with that as it removes the editor warning on the CollisionShape2D.

---------------------------------

## Getting Overlap Data

Once a [SimInteractionComponent](../siminteractioncomponent.md) is set up, you can use its helper functions to get data on which elements are overlapping the given shape, and how many of each.
<br>With this information, you can create percentages of each element, or just use the flat amounts, and create threshold values that, when crossed, activate certain effects.
<br><br>
For example, you can make it so when a character is overlapping at least 30 cells of ACID, they take damage.

| Helper Function | Description |
| ------------- | ------------- |
| GetElementOverlaps() | Returns a C# Dictionary (IMPORTANT: a C# dictionary cannot be accessed by a GDScript script.) with the keys as the element that overlaps, and the values being how many cells of that element overlap. |
| GetElementOverlapsGD() | Equivalent to GetElementOverlaps(), but returns a Godot dictionary, which CAN be accessed by a GDScript script. The C# Element enum is replaced by a StringName of the same name for the keys, and the values are the same. |

![An image of a character standing in some water and acid cells, and the SimInteractionComponent returning the number of each cell type overlapping.](img/simInteractionShowcase.png)

> Here, the character is the white box and its CollisionShape2D is the same size of the box.

> On the bottom-left, the SimInteractionComponent is returning how many of each element cell overlap the character.

> The output reads:

> ACID - 77 overlapping cells

> WATER - 18 overlapping cells