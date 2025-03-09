# First things first
This project was designed to be as deployable as possible and to be ready to go right out of the box! That being said, it's important you pay close attention and change the following entrees within the `WorldEdit.cs` class to work around your game or project!

For the purpose of this test environment, editing these variables is not needed.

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

# Why CastlMinerZ ?
<a href="https://store.steampowered.com/app/253430/CastleMiner_Z/" title="Click to visit CastlMinerZ on Steam.">
    <img src="https://github.com/user-attachments/assets/71db3935-80a8-4a45-8a4b-ea43c5e34b60" width="460" height="215">
</a>
<br>
<br>

The reason CastleMinerZ was used for this test environment was due a couple of key reasons.
1. The first most and also simple reason being the game is extremely lightweight, being only the size of many modern dlls.
2. Secondly, the game is built 100% in XNA .NET Framework. This means the entire games code is un-obfuscated and can be edited entirely in a CSharp decompiler such as [DnSpy](https://github.com/dnSpyEx/dnSpy/).

## Disclaimer!
By by no means is this post aimed at promoting "modding" or "hacking" to where the online player experiences are effected. Rather providing information aimed at giving mod developers, contributors, and enthusiasts of WorldEditCSharp an easy environment to experiment with the project.

# How To Import The Code?

![DnSpyMethodEditing](https://github.com/user-attachments/assets/ea0761fc-e78d-4dc3-ad57-4e618ae5eaf4)

# Made Edits? Quickly Revert!

![DnSpyMethodRestoring](https://github.com/user-attachments/assets/6b52f474-3a79-4c8c-921c-59894f3d59dd)

# Quality of Life Tweaks

Bellow are some Tweaks that are aimed at making testing and developing much easier.

// Increase placement range.
// Change value from 5 -> 420:
// Location: DNA.CastleMinerZ.UI.InGameHUD.DoConstructionModeUpdate().
this.ConstructionProbe.Init(translation, Vector3.Add(translation, Vector3.Multiply(localToWorld.Forward, 420f)), this.PlayerInventory.ActiveInventoryItem.ItemClass.IsMeleeWeapon);

// Display the targeted block name and id.
// Replace the existing text within the if statement "if (this.ConstructionProbe.AbleToBuild && this.PlayerInventory.ActiveInventoryItem != null)":
// Location: DNA.CastleMinerZ.UI.InGameHUD.OnDraw()
DNA.CastleMinerZ.Terrain.BlockType blockType = DNA.CastleMinerZ.Terrain.BlockType.GetType(InGameHUD.GetBlock(this.ConstructionProbe._worldIndex));
spriteBatch.DrawString(this._game._medFont, blockType.Name + " (" + ((int)blockType._type).ToString() + ")", new Vector2((float)rectangle.Right - (this._game._medFont.MeasureString(blockType.Name).X + 45f) * Screen.Adjuster.ScaleFactor.Y, (float)(this._game._medFont.LineSpacing * 4) * Screen.Adjuster.ScaleFactor.Y), CMZColors.MenuAqua * 0.75f, 0f, Vector2.Zero, Screen.Adjuster.ScaleFactor.Y, SpriteEffects.None, 0f);

// Enable the chat in offline games.
// Remove the text "this._game.IsOnlineGame &&" within the if statement "else if (this._game.IsOnlineGame && !this.IsChatting && controllerMapping.TextChat.Released)":
// Location: DNA.CastleMinerZ.UI.InGameHUD.OnPlayerInput()