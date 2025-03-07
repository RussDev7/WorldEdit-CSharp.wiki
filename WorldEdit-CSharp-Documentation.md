# Commands

* [General Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#general-commands)
* [Navigation Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#navigation-commands)
* [Selection Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#selection-commands)
* [Region Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#region-commands)
* [Generation Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#generation-commands)
* [Schematic and Clipboard Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#schematic-and-clipboard-commands)
* [Brush Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#brush-commands)

***

| **Note:**                                                                                                             |
|-----------------------------------------------------------------------------------------------------------------------|
| Arguments enclosed in `( )` are optional, those enclosed in `[ ]` are required.                                       |

| **Tip:**                                                                                                              |
|-----------------------------------------------------------------------------------------------------------------------|
| You can access a command listing in-game via the `/help` command.                                                     |

***

# [General Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#general-commands)

| **/help**                                                                                                           | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Display all available commands.                                                      |
| **Usage**                      | `/help (page)`                                                                       |
| `(page)`                       | The page to retrieve.                                                                |

| **/undo**                                                                                                           | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Undoes the last action (from history).                                               |
| **Usage**                      | `/undo (times)`                                                                      |
| `(amount)`                     | Number of undoes to perform.                                                         |

| **/redo**                                                                                                           | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Redoes the last action (from history).                                               |
| **Usage**                      | `/redo (times)`                                                                      |
| `(amount)`                     | Number of redoes to perform.                                                         |

***

# [Navigation Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#navigation-commands)

| **/up**                                                                                                             | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Go upwards some distance.                                                            |
| **Usage**                      | `/p [amount]`                                                                        |
| `[amount]`                     | Distance to go upwards.                                                              |

***

# [Selection Commands](https://github.com/RussDev7/WorldEdit-CSharp/wiki#selection-commands)

| **/wand**                                                                                                           | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Get the wand item.                                                                   |
| **Usage**                      | `/wand [on/off]`                                                                     |
| `[on/off]`                     | Toggles on or off the wands functionality.                                           |

| **/pos**                                                                                                            | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Set positions.                                                                       |
| **Usage**                      | `/pos [pos1/pos2..]`                                                                 |
| `[pos1]`                       | Coordinates to set the primary position to.                                          |
| `[pos2..]`                     | Coordinates to add as secondary positions.                                           |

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

| **/brush [on/off] (block(,array)) (size)**                                                                          | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Brushing commands.                                                                   |
| **Usage**                      | `/brush [on/off] (block(,array)) (size)`                                             |
| `[on/off]`                     | Toggles on or off the brush functionality.                                           |
| `(block(,array))`              | The pattern of blocks to set. Ex: 1,2,3.                                             |
| `(size)`                       | The size of the brush.                                                               |

| **/brush block [block(,array)]**                                                                                    | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Brushing commands.                                                                   |
| **Usage**                      | `/brush block [block(,array)]`                                                       |
| `[block(,array)]`              | The pattern of blocks to set. Ex: 1,2,3.                                             |

| **/brush shape [shape]**                                                                                            | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Brushing commands.                                                                   |
| **Usage**                      | `/brush shape [shape]`                                                               |
| `[shape]`                      | Set the shape of the brush.                                                          |
| `Valid Shapes:`                | ``[floor\|cube\|sphere\|ring\|pyramid\|cone\|cylinder\|diamond\|tree\|snow\|schem]`` |

| **/size [size]**                                                                                                    | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Brushing commands.                                                                   |
| **Usage**                      | `/brush size [size]`                                                                 |
| `[size]`                       | The size of the brush.                                                               |

| **/brush height [height]**                                                                                          | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Brushing commands.                                                                   |
| **Usage**                      | `/brush height [height]`                                                             |
| `[height]`                     | The height of the brush.                                                             |

| **/brush hollow [true/false]**                                                                                      | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Brushing commands.                                                                   |
| **Usage**                      | `/brush hollow [true/false]`                                                         |
| `[true/false]`                 | Create hollow shapes instead.                                                        |

| **/brush replace [true/false]**                                                                                     | |
|---------------------------------------------------------------------------------------------------------------------|-|
| **Description**                | Brushing commands.                                                                   |
| **Usage**                      | `/brush replace [true/false]`                                                        |
| `[true/false]`                 | Replaces only the block id the brush was used on.                                    |