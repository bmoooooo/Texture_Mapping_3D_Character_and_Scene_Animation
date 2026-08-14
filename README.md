# Texture Mapping – 3D Character & Scene Animation

A Computer Graphics project implementing texture mapping to create and animate textured 3D characters and environments using OpenGL.

# Overview

This project demonstrates how 2D texture images can be mapped onto manually constructed 3D geometry to create textured characters and interactive 3D scenes.

The project uses BMP texture images, manually designed 3D geometry, and per-vertex texture coordinates to render Minecraft-style characters and environmental objects.

The final scene contains multiple textured characters, additional environment objects, character animation, and an interactive virtual trackball for controlling the entire scene.

# Features
- 3D Character Modeling
- Designed 3D character geometry manually using collections of cubes.
- Created full-body characters consisting of:
  - Head
  - Body
  - Arms
  - Legs
- Constructed Minecraft-style characters using basic geometric primitives.
# Texture Mapping
- Loaded BMP texture images using the provided LoadBMPFile() functionality.
- Created and configured 2D OpenGL textures.
- Assigned per-vertex texture coordinates.
- Manually determined texture coordinates based on pixel locations in the texture maps.
- Applied different textures to characters and scene objects.

# Textured 3D Scene
Created a custom 3D environment containing:

- Multiple textured characters
- Grass and terrain elements
- Stone and environmental objects
- Additional decorative objects
- Custom texture maps

The scene combines multiple textured objects to create a complete 3D environment.

# Character Animation

Implemented animation using the OpenGL/GLUT idle callback.

Characters can be animated by dynamically changing:

- Position
- Movement
- Arm and leg posture
- Body movement

This creates the appearance of characters walking and moving within the scene.

## Interactive Controls

The scene can be controlled interactively using the mouse and keyboard.

### Mouse Controls

| Input | Action |
|---|---|
| Left Mouse Button + Drag | Rotate the entire 3D scene |
| Right Mouse Button + Drag | Translate the scene |
| Mouse Wheel / Scroll | Zoom in and out |

### Keyboard Controls

| Key | Action |
|---|---|
| `Space` | Start / pause character animation |
| `R` | Reset the scene view |
| `ESC` | Exit the application |

### Character Animation

The characters are animated continuously using the GLUT `idle()` callback.

The animation changes the characters':

- Arm and leg positions
- Body posture
- Movement position
- Walking motion

The animation can be started or paused using the designated keyboard control.

### Virtual Trackball

The virtual trackball allows the user to interactively manipulate the entire 3D scene.

- **Rotate:** Drag with the left mouse button
- **Translate:** Drag with the right mouse button
- **Zoom:** Use the mouse wheel
- **Reset:** Press `R` to restore the default view

  
# Technologies
- C++
- OpenGL
- GLUT
- BMP Texture Loading
- 2D Texture Mapping
- Texture Coordinates
3D Transformations
Animation
Virtual Trackball
