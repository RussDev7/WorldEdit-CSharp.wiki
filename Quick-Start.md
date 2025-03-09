# Quick Start

## First things first
This project was designed to be as deployable as possible and to be ready to go right out of the box! That being said, it's important you pay close attention and change the following entrees within the `WorldEdit.cs` class to work around your game or project!

#### Class Definitions:

| **WorldHeights:**                                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------|
| Two integer values defining the `Y` positions of your worlds _top_ and _bottom_.                                      |
| **Example:** `new Tuple<int, int>(62, -62)` The worlds max height is _62_, while the worlds bottom is _-62_.          |

| **AirID:**                                                                                                            |
|-----------------------------------------------------------------------------------------------------------------------|
| An integer value defining the games `Air` ID.                                                                         |
| **Example:** `AirID = 0` The games ID for air or empty blocks would be _0_.                                           |

| **LogID:**                                                                                                            |
|-----------------------------------------------------------------------------------------------------------------------|
| An integer value defining the games `Log` ID.                                                                         |
| **Example:** `LogID = 17` The games ID for log blocks would be _17_.                                                  |

| **LeavesID:**                                                                                                         |
|-----------------------------------------------------------------------------------------------------------------------|
| An integer value defining the games `Leaves` ID.                                                                      |
| **Example:** `LeavesID = 18` The games ID for leave blocks would be _18_.                                             |

#### World Utilities:

| **GetUsersCursorLocation():**                                                                                         |
|-----------------------------------------------------------------------------------------------------------------------|
| A vector3 value defining the games cursor location. This is the in reach block location the player can interact with. |
| **Example:** `DNA.CastleMinerZ.UI.InGameHUD.Instance.ConstructionProbe._worldIndex` CastleMinerZ's interpretation.    |

| **GetUsersLocation():**                                                                                               |
|-----------------------------------------------------------------------------------------------------------------------|
| A vector3 value defining the players location.                                                                        |
| **Example:** `DNA.CastleMinerZ.CastleMinerZGame.Instance.LocalPlayer.LocalPosition` CastleMinerZ's interpretation.    |

| **GetBlockFromLocation():**                                                                                           |
|-----------------------------------------------------------------------------------------------------------------------|
| A returned integer value of the block ID from a specified vector3 (XYZ) location.                                     |
| **Example:** `DNA.CastleMinerZ.UI.InGameHUD.GetBlock(new DNA.IntVector3(x, y, z))` CastleMinerZ's interpretation.     |

| **PlaceBlock():**                                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------|
| A method for placing a block ID at a specified vector3 (XYZ) location.                                                |
| **Example:** `DNA.CastleMinerZ.Net.AlterBlockMessage.Send(player, location, blockID)` CastleMinerZ's interpretation.  |

***

## Making Selections

A cuboid is a 3D rectangular area. In WorldEdit, you define a selection by marking two opposite corners of the cuboid.

![cuboid](https://github.com/user-attachments/assets/cc191c91-1576-4281-ad46-8d38c9cd529e)

_([image source](https://worldedit.enginehub.org/en/latest/quickstart/#making-selections))_

You can mark the two points using different methods:

1. **Using a selection tool** – Left-click one block and right-click another while holding a selection tool. (Use `/wand` to get one.)
2. **Using Position Commands** – Stand in a spot and type `/pos 1` or `/pos 2` to set selection points.

**Try It!** Select a 15×15×15 area and move to the next step.

## Doing things with the selection

1. Set the entire thing to bedrock: `/set 14`
2. Set the entire thing to stone: `/set 6`
3. Set the selection to 50% sand, 50% glass: `/set 3,48`
4. Replace the sand with dirt: `/replace 3 1`
5. Clear the area: `/set 0`
6. Generate walls out of stone: `/walls 6`
7. Look in a cardinal direction (not diagonal) and repeat your selection: `/copy` then `/stack 4`

Let’s undo your changes!
* Undo 7 times: `/undo 7`

## Playing with brushes

1. Turn on a stone brush of radius 5: `/brush on 6 5`
2. Aim at ground not near you and right click to place large stone spheres.
3. Make it so the brush only affects clicked blocks: `/brush replace true`
4. Instead of placing stone, let’s place wall blocks: `/brush block 22,23,24,25`
5. Right click more areas.
6. Disable the brush: `/brush off`

## Continuing on…
Checkout out the rest of the [docs](https://github.com/RussDev7/WorldEdit-CSharp/wiki/).