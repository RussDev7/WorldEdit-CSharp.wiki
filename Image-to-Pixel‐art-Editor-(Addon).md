## 🖼️ Image ➔ 🎨 Pixel Art Editor ➔ 🏗️ Schematic

#### Create pixel arts with ease using this all in one editor! Upload them right into your project via a schematic file!

![ImageToPixelartEditor](https://github.com/user-attachments/assets/680d4a0f-9fe8-4f6e-9422-a6532ad8fbe3)

***

## Main Features
- **Resizable**: The whole window can be resized with the grip.
- **Scaling**: The entire GUI is able to scale with users' monitors.
- **Tooltips**: All buttons and most controls have tooltips for guidance.

### Image Display
- **Background Images**:
  - Two tiled background image backdrops for visual reference.
- **Image Editing Area**:
  - `Image Input`: Displays the primary image for editing.
    - Allows for drag and dropping of image files.
  - `Image Output`: Shows the rendered results.

### Basic Configurations
- **Spacing**: Control for spacing between pixel elements.
- **New Ratio % Level**: Adjust the image zoom ratio.
- **Actions**:
  - **Copy to Clipboard**: Copy the generated pixel art.
  - **Save Image**: Save the generated pixel art as an image.
  - **Set New Ratio**: Adjust the zoom ratio.
  - **Custom Color Picker**: Pick a source color and add it to the filter.
  - **Open New Image**: Load a new image for conversion.
  - **Convert to Pixel Art**: Convert the current image to pixel art.
  - **Save Schematic to File**: Save the schematic file.

### Schematic Rotation
- **Rotation Options**:
  - No Rotation
  - 90 Degrees
  - 180 Degrees
  - 270 Degrees
- **Schematic Mode**:
  - Standing
  - Flat
- **World Axis**:
  - X-Axis
  - Y-Axis

### Color Filter Tools
- **Delete Null Colors**: Remove colors from the filter not used in the render.
- **Delete Color**: Remove a specified render color from the filter.

### Grid Options
- **Show Grid**: Toggle grid visibility over the pixel art.
- **Backdrop**: Add a backdrop to transparent pixels.
- **Grid Color**: Change grid color.
- **Grid Offsets**:
  - Y Offset: Adjust vertical grid offset.
  - X Offset: Adjust horizontal grid offset.

### Scaling Mode
- **Scaling Options**:
  - Bilinear
  - Nearest Neighbor
  - Bicubic
  - Lanczos
  - Hermite
  - Spline
  - Gaussian
- **Scaling Parameters**:
  - A= value
  - Sigma= value

### Color Filter Settings
- **Unique Colors**: Filter for unique colors only.

### Color Filter Data
- **Total Colors**: Displays the total number of colors used.
- **Filtered Colors**: Displays the number of colors after filtering.

### Color Filter Manager
- **Load Color Filter**: Load an existing color filter from a file.
- **Save Color Filter**: Save the existing color filter to a file.
- **Reset Colors**: Reset the color filter from the default file.

### Pixel Art Statistics
- **Total Height**: Height of the pixel art.
- **Total Width**: Width of the pixel art.
- **Total Blocks**: Number of blocks in the pixel art.

# Gathering The Average Image Color (XML Color Filter Builder)

Also included in this projects source, is a very lightweight and simple program for mass gathering the average color for images, and automatically porting the data to an XML file. This is a quick method to build the color filter for your game or project. Simply follow these directions bellow:

1. Take screenshots of your blocks.
2. Rename your screenshots using the formatting explained bellow.
3. Select your screenshot(s) and drop and drop them onto the executable.
   * An .XML file named `BlockColors.xml` will be created.

The conversion tool is designed to use the image name to dynamically gather the required **name** and **id**. Use the naming format below for your images:
* `blockname,id.*`
  * Allowed Image Formats: `(.jpg, .png, .bpm)`

<img src="https://github.com/user-attachments/assets/70adae80-7da8-42f3-bec9-ed9ac6b7d073" width="700" height="406">

## Increase The Luminosity (optional)

Another feature of this program is the ability to simply drop your `BlockColors.xml` file back into the executable and have it automatically increase the luminosity of your color data. Simply follow these directions bellow:

1. Select your `BlockColors.xml` file and drop and drop it onto the executable.
2. Enter the luminosity percentage increase (e.g., 10 for 10% increase).
   * An .XML file named `AdjustedBlockColors.xml` will be created.

### Want to see your color changes?

Bellow is a simple python script to display a screenshot of *Name*, *Visualized Color*, & *ID* from within either `BlockColors.xml` or `AdjustedBlockColors.xml`.

<details>
  <summary>Python Script</summary>

  ```py
  import xml.etree.ElementTree as ET
  import matplotlib.pyplot as plt
  
  # Load and parse the XML file.
  tree = ET.parse("BlockColors.xml")
  root = tree.getroot()
  
  # Extract color values, names, and IDs from the XML.
  colors = []
  names = []
  ids = []

  for block in root.find("Blocks").findall("Block"):
      color = block.get("Color")            # Get the color attribute.
      name = block.get("Name", "Unknown")   # Get the block name.
      block_id = block.get("Id", "??")      # Get the block ID.
  
      if color.startswith("#FF"):           # Remove alpha (FF).
          color = "#" + color[3:]
  
      colors.append(color)
      names.append(name)
      ids.append(block_id)
  
  # Plot the colors as horizontal bars.
  fig, ax = plt.subplots(figsize=(8, len(colors) * 0.4))
  ax.set_ylim(0, len(colors))
  ax.set_xlim(-0.5, 1.5)
  ax.axis("off")
  
  # Display each color as a horizontal bar.
  for i, (color, name, block_id) in enumerate(zip(colors, names, ids)):
      ax.add_patch(plt.Rectangle((0, i), 1, 1, color=color))                                  # Draw horizontal color bar.
      ax.text(-0.1, i + 0.5, name, ha="right", va="center", fontsize=10)                      # Name on the left.
      ax.text(1.1, i + 0.5, block_id, ha="left", va="center", fontsize=10, fontweight="bold") # ID on the right.
  
  # Invert the y-axis so that the first element is at the top.
  ax.invert_yaxis()
  
  plt.show()
  ```

</details>

<img src="https://github.com/user-attachments/assets/32aee727-df1a-433c-ad4b-6a96f5285bcd" width="450" height="500">

# Gallery

<img src="https://github.com/user-attachments/assets/1eb6c954-33f8-4212-846f-cab1f3a57523" width="420" height="420"><img src="https://github.com/user-attachments/assets/b4359872-0a28-4138-971d-2e3f98595d4b" width="420" height="420">