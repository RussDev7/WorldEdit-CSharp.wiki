# Quick Start

## First things first
This project is almost ready to go right out of the box! The following items within the `WorldEdit.cs` class require your attention:

### Class Definitions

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

### World Utilities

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


