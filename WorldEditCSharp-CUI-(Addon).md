The WorldEdit CUI is a graphical user interface for [WorldEditCSharp](https://github.com/RussDev7/WorldEdit-CSharp) that visualizes the selections. While this addon was taken in inspiration from the original [WorldEditCUI](https://modrinth.com/mod/worldedit-cui), it's main functionality stays the same; designed to assist in using WorldEdit, as well as preventing accidental errors.

Please note, this is an addon, and requires [WorldEditCSharp](https://github.com/RussDev7/WorldEdit-CSharp) to already be installed in your project.

***

# Installation

1. You need to first already have [WorldEditCSharp](https://github.com/RussDev7/WorldEdit-CSharp) installed into your project.
2. Download the addons [Source Code](https://github.com/RussDev7/WorldEdit-CSharp/tree/main/scr/WorldEditCUI%20(Addon)).
    * Make sure to choose either the `XNA` or `Unity` version depending on your environment.
3. Download [DnSpy](https://github.com/dnSpyEx/dnSpy/).
4. Launch DnSpy and open the games executable. (`File > Open`)
    * Games Default Location:_ `C:\Program Files (x86)\Steam\steamapps\common\CastleMiner Z`
5. Navigate to `CastleMinerZ > DNA.CastleMinerZ > GameScreen > gameScreen_AfterDraw`
6. Right click the code and click Edit Method.
7. Paste in the following two snippets within the code.
- _**Namespaces:**_
```csharp
// These namespaces are required for the 'WorldEditCUI' class.
using static XNA_WorldEditCUI;
using static WorldEdit;
```
- _**Main Function:**_
    * Refer to the commented text to understand the lines to paste within;
    * _Between:_ `this.spriteBatch.Begin();`
    * _And:_ `for (int i = 0; i < this._game.CurrentNetworkSession.AllGamers.Count; i++)`
```csharp
// this.spriteBatch.Begin();
//
/// <summary>
/// This function is for 'WorldEditCUI' and it's purpose is to draw the visual selection outline box between two points within the 'WorldEdit' class.
/// </summary>
OutlineSelectionWithGrid(e.Device, view, projection, _pointToLocation1, _pointToLocation2);
//
// for (int i = 0; i < this._game.CurrentNetworkSession.AllGamers.Count; i++)
```
8. Click the green `C#` _(Add Source Code)_ button from the bottom and upload `XNA_WorldEditCUI.cs` or `Unity_WorldEditCUI.cs`.
9. Finally click the save all icon from the top (or `File > Save All`) and click 'ok'.

# Gallery

<img src="https://github.com/user-attachments/assets/ae29383c-18e8-4ff3-afd0-e5548398d1c3" width="840" height="509">
<img src="https://github.com/user-attachments/assets/6a484c1d-f8be-4d64-bd24-e58c50a5848d" width="420" height="309"><img src="https://github.com/user-attachments/assets/2cf2c2f9-9b92-4fe9-b89c-57a666ef7143" width="420" height="309">