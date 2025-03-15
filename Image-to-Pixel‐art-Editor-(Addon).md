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

The conversion tool is designed to use the image name to dynamically gather the required **name** and **id**. Please name your images in the following format:
* `blockname,id.*`


<img src="https://github.com/user-attachments/assets/2ae9d7cc-657a-42cf-aee7-26e47e7e5557" width="800" height="463">