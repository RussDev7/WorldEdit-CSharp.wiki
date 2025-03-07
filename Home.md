# Commands

* [General Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#general-commands)
* [Navigation Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#navigation-commands)
* [Selection Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#selection-commands)
* [Region Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#region-commands)
* [Generation Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#generation-commands)
* [Schematic and Clipboard Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#schematic-and-clipboard-commands)
* [Brush Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#brush-commands)

***

| **Note:**                                                                                                     |
|---------------------------------------------------------------------------------------------------------------|
| Arguments enclosed in `( )` are optional, those enclosed in `[ ]` are required.                               |

| **Tip:**                                                                                                      |
|---------------------------------------------------------------------------------------------------------------|
| You can access a command listing in-game via the `/help` command.                                             |

***

# [General Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#general-commands)

| **/help**                                                                                                   | |
|-------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Display all available commands.                                              |
| **Usage**                      | `/help (page)`                                                               |
| `(page)`                       | The page to retrieve.                                                        |

| **/undo**                                                                                                   | |
|-------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Undoes the last action (from history).                                       |
| **Usage**                      | `/undo (times)`                                                              |
| `(amount)`                     | Number of undoes to perform.                                                 |

| **/redo**                                                                                                   | |
|-------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Redoes the last action (from history).                                       |
| **Usage**                      | `/redo (times)`                                                              |
| `(amount)`                     | Number of redoes to perform.                                                 |

***

# [Navigation Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#navigation-commands)

| **/up**                                                                                                     | |
|-------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Go upwards some distance.                                                    |
| **Usage**                      | `/p [amount]`                                                                |
| `[amount]`                     | Distance to go upwards.                                                      |

***

# [Selection Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#selection-commands)

| **/wand**                                                                                                   | |
|-------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Go upwards some distance.                                                    |
| **Usage**                      | `/wand [on/off]`                                                             |
| `[on/off]`                     | Toggles on or off the wands functionality.                                   |

| **/pos**                                                                                                    | |
|-------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Set positions.                                                               |
| **Usage**                      | `/pos [pos1/pos2..]`                                                         |
| `[pos1]`                       | Coordinates to set the primary position to.                                  |
| `[pos2..]`                     | Coordinates to add as secondary positions.                                   |

***

# [Region Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#region-commands)

/set
/line
/replace
/allexcept [source block(,array)] (to block(,array))
/walls
/smooth
/stack
/spell [words(@linebreak)/(/paste)] [block(,array)] (flip) (rotate)
/hollow
/fill
/wrap [replace block(,array)] (exclude surface)
/matrix [radius] [spacing] (snow) (defualt(,array))
/snow
/forest
/tree

***

# [Generation Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#generation-commands)

/floor
/cube
/sphere
/pyramid
/cone
/cylinder
/diamond
/ring
/ringarray

***

# [Schematic and Clipboard Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#schematic-and-clipboard-commands)

/schem
/copy
/cut
/paste
/rotate
/flip
/clearclipboard

***

# [Brush Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#brush-commands)

| **/brush [on/off] (block(,array)) (size)**                                                                  | |
|-------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Set positions.                                                               |
| **Usage**                      | `/brush [on/off] (block(,array)) (size)`                                     |
| `[on/off]`                     | Toggles on or off the brush functionality.                                   |
| `(block(,array))`              | The pattern of blocks to set. Ex: 1,2,3.                                     |
| `(size)`                       | The size of the brush.                                                       |

/brush [on/off] (block(,array)) (size)
/brush block [block(,array)]
/brush shape [shape]
/brush size [size]
/brush height [height]
/brush hollow [true/false]
/brush replace [true/false]