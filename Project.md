# OpenGL Scene Project Documentation

This wiki page documents the OpenGL Scene Project, with the goal of recreating a scene in OpenGL. It uses **GLFW** for window creation and input, **GLEW** for OpenGL extension loading, **GLM** for math, and a custom library of primitive meshes. The project also provides a clean separation of concerns via managers for shaders, view/camera, and scene management. This document extracts and organizes the functionality of the code base, summarizing each class and method. Where applicable, references are provided to official documentation.

## Table of Contents

1. [Project Overview](#project-overview)
2. [High‑level Architecture](#high-level-architecture)
3. [Main Application](#main-application)
4. [Managers](#managers)
5. [ShaderManager](#shadermanager)
6. [ViewManager](#viewmanager)
7. [SceneManager](#scenemanager)
8. [Core Utilities](#core-utilities)
9. [Camera](#camera)
10. [ShapeMeshes](#shapemeshes)
11. [Scene Objects](#scene-objects)
12. [Keyboard and Mouse Controls](#keyboard-and-mouse-controls)
13. [Third‑party Libraries](#third-party-libraries)
14. [Building and Running](#building-and-running)
15. [Credits and References](#credits-and-references)

## Project Overview

The project’s **README** describes the assignment: our task was recreating a scene in OpenGL. This involved designing geometric primitives, applying textures and materials, configuring lights, and implementing interactive controls. With features including keyboard movement (W/A/S/D for forward, left, backward, right), extra vertical movement (Q/E), orthographic and perspective modes, mouse‑wheel speed adjustment, and toggles for zoom and a flashlight. The code is structured into reusable classes and managers, separating rendering, view, input, and resource management. Throughout the following sections, those components are documented in detail.

## High‑level Architecture

The project is composed of three main managers that interact with each other:

1. **ShaderManager** – Compiles and links GLSL shaders, exposes uniform setters for various types and activates the shader program.
2. **ViewManager** – Creates the OpenGL window, manages the **Camera**, processes keyboard/mouse events, and prepares the view and projection matrices each frame.
3. **SceneManager** – Loads textures, defines materials and lights, instantiates and draws 3D objects using a library of primitive meshes.

A static **Camera** class encapsulates the view‑space calculations, while **ShapeMeshes** provides reusable VAO/VBOs for basic primitives (boxes, cylinders, spheres, toruses, etc.). The main function manages initialization, enters the render loop, and cleans up resources on exit.

## Main Application

The entry point resides in main.cpp. Initialization proceeds in three steps:

1. **GLFW setup** – InitializeGLFW configures the window hints and creates the main window. GLFW must be polled every frame to deliver input and system events; the official input guide notes that polling is necessary even with no windows to ensure the application doesn’t appear frozen[\[1\]](https://www.glfw.org/docs/3.3/input_guide.html#:~:text=Event%20processing).
2. **GLEW setup** – InitializeGLEW loads the OpenGL function pointers and prints the active version. If initialization fails, the program logs the error and exits.
3. **Managers** – The ShaderManager loads vertex and fragment shaders from files and is passed into both the ViewManager and SceneManager. The ViewManager creates a window and registers GLFW callbacks for mouse movement, button presses, scrolling, and window resize. It also instantiates a Camera with default position, orientation, and movement parameters. The SceneManager prepares the 3D scene by loading textures, defining materials/lights, and initializing primitive meshes.

The core render loop repeatedly:

- Enables depth testing and clears the color and depth buffers.
- Calls ViewManager::PrepareSceneView to update the view/projection matrices and camera position in the shader uniform block.
- Delegates to SceneManager::RenderScene to draw the walls, soda can, lamp, chair and arcade machine.
- Swaps buffers and polls GLFW events.

The loop continues until glfwWindowShouldClose returns true. Upon exit, dynamically allocated managers are deleted and the program terminates.

## Managers

### ShaderManager

The **ShaderManager** encapsulates GLSL shader program management. Its primary responsibilities are:

- **LoadShaders(vertexFile, fragmentFile)** – Reads, compiles and links vertex and fragment shader files into a program. If compilation fails, it logs the GLSL error log. On success, it stores the resulting program ID.
- **use()** – Activates the shader program via glUseProgram.
- **Uniform setters** – Inline methods provide convenient ways to set common uniform types:

| Method | Purpose | Notes |
| --- | --- | --- |
| setBoolValue(name, bool) | Set a Boolean uniform as an integer. | Booleans are stored as int for GLSL. |
| setIntValue(name, int) | Set an integer uniform. | Useful for sampler units. |
| setFloatValue(name, float) | Set a single float uniform. |     |
| setVec2Value(name, glm::vec2 or x,y) | Set a 2‑D vector uniform. | Overloaded for vector or individual components. |
| setVec3Value(name, glm::vec3 or x,y,z) | Set a 3‑D vector uniform. | Often used for colors and positions. |
| setVec4Value(name, glm::vec4 or x,y,z,w) | Set a 4‑D vector uniform. | Useful for RGBA colors. |
| setMat2Value(name, glm::mat2) | Set a 2×2 matrix uniform. |     |
| setMat3Value(name, glm::mat3) | Set a 3×3 matrix uniform. |     |
| setMat4Value(name, glm::mat4) | Set a 4×4 matrix uniform. | Used for model, view and projection matrices. |
| setSampler2DValue(name, int) | Bind a texture unit to a sampler2D uniform. |     |

These methods wrap calls to glUniform\* functions, abstracting away lookup of uniform locations and conversion of GLM types to contiguous data pointers. The manager does not store state beyond the program ID; it is the caller’s responsibility to bind textures and set uniforms before drawing objects.

### ViewManager

**ViewManager** orchestrates the camera and projection setup, creates the window, and handles user input. Key functions include:

- **CreateDisplayWindow(title)** – Creates the GLFW window with a default size of 1000×800 pixels. It registers several GLFW callbacks:
- Mouse_Position_Callback captures mouse motion and feeds deltas to the camera.
- Mouse_Button_Callback toggles the flashlight on left‑click and zooms in/out on right‑click by adjusting the camera zoom.
- Mouse_Scroll_Wheel_Callback modifies the camera movement speed based on scroll input.
- Window_Resize_Callback updates the viewport on window size changes. It also enables alpha blending (glEnable(GL_BLEND)) and disables the hardware cursor via glfwSetInputMode(window, GLFW_CURSOR, GLFW_CURSOR_DISABLED). Disabling the cursor hides and locks it to the window, letting GLFW handle re‑centering and virtual cursor position[\[2\]](https://www.glfw.org/docs/3.3/input_guide.html#:~:text=If%20you%20wish%20to%20implement,GLFW_CURSOR_DISABLED).
- **ProcessKeyboardEvents()** – Polls key states each frame and moves the camera accordingly. Movement is defined by enumerations (FORWARD, BACKWARD, LEFT, RIGHT, UP, DOWN) and processed by the camera. Keys also switch between orthographic and perspective projections (O/I/U for front/side/top orthographic views and P for perspective) by toggling an internal flag and repositioning the camera.
- **PrepareSceneView()** – Calculates deltaTime for smooth motion, calls ProcessKeyboardEvents, obtains the view matrix from the camera and computes either a perspective or orthographic projection matrix. The perspective matrix uses glm::perspective with a vertical field of view and aspect ratio; the GLM docs state that the aspect ratio is the width‑to‑height ratio and near/far specify the distances to the clipping planes[\[3\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,T%C2%A0%20near%2C%20T%C2%A0%20far). Orthographic projection uses glm::ortho which creates a parallel viewing volume[\[4\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,T%C2%A0%20zNear%2C%20T%C2%A0%20zFar). Both matrices and the camera position are set into the shader via the ShaderManager. The function also updates uniforms for a spotlight attached to the camera.

Overall, **ViewManager** acts as the glue between user input and the Camera object, applying movements and generating view/projection matrices for the shaders each frame.

### SceneManager

The **SceneManager** handles the scene‑specific resources and draws individual objects. Its responsibilities include:

- **Texture management** – LoadSceneTextures loads texture images from disk, converts them to OpenGL textures, and records metadata (tag and ID). DestroyGLTextures frees them when done. BindGLTextures binds each loaded texture to its assigned unit.
- **Material definitions** – DefineObjectMaterials populates a list of OBJECT_MATERIAL structures containing diffuse and specular colors and shininess values. Materials are stored by tag and later looked up when drawing objects.
- **Lighting setup** – SetupSceneLights defines directional, point and spotlight sources. It sets uniform values for ambient, diffuse and specular intensities, attenuation factors for point lights, and spotlight cut‑off angles. The view manager updates spotlight position/direction each frame via the camera.
- **Transformation helpers** – SetTransformations computes a model matrix from scaling, rotation and translation parameters and writes it to the shader. SetShaderColor, SetShaderTexture, SetTextureUVScale, and SetShaderMaterial update uniforms for colors, textures, UV scaling and materials respectively.
- **Loading primitive meshes** – PrepareScene loads a single instance of each mesh needed in the scene: plane, tapered cylinder, cylinder, sphere, box, prism and torus. Loading occurs once because the same mesh can be drawn multiple times with different transformations.
- **Rendering functions** – For clarity the scene is broken into separate draw functions:
- **RenderWalls** – Draws the floor, ceiling and walls by scaling plane meshes and applying appropriate textures and materials. For example, the floor is a plane scaled to (20, 1, 16) and translated to (0, 0, 6) before being textured.
- **RenderSoda** – Builds a soda can out of a tapered cylinder, cylinder, half sphere, flat cylinder and torus. The base uses a tapered cylinder scaled to resemble the can’s bottom; the body is a cylinder with a wrapped texture; the top uses a half sphere and a thin cylinder with a tab texture; and the lid rim is a thin torus.
- **RenderLamp** – Constructs a desk lamp using stacked cylinders (base, pole, socket), a bulb (bright cylinder), toruses for decorative hoops and a tapered cylinder for the shade. Materials such as leather, metal and linen textures are applied to different parts. A sphere at the top acts as an emblem.
- **RenderChair** – Assembles a stool with a seat (plane), legs (scaled cylinders), supports (half torus), and foot rest. Different materials simulate wood and leather.
- **RenderArcade** – Builds an arcade machine comprised of a box for the body, additional boxes for the control panel and screen housing, cylinders for controls and bezels, spheres and toruses for decorative elements, and textures for the display and cabinet art.


## Core Utilities

### Camera

The **Camera** class encapsulates position, orientation and movement. It maintains Euler angles (yaw and pitch) and computes direction vectors (Front, Right, Up) from them. The camera uses GLM to generate the **view matrix** via glm::lookAt, which constructs a matrix that transforms world coordinates into view space based on the camera position (eye), the point it looks at (center) and its up vector[\[5\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,const%20%26%C2%A0%20up). Important members and methods:

| Member/Method | Description |
| --- | --- |
| Position | 3‑D coordinate of the camera in world space. |
| Front | Direction the camera is facing. Initialized to (0,0,-1). |
| Up / Right / WorldUp | Orthonormal basis vectors derived from yaw and pitch. WorldUp represents the global upward direction. |
| Yaw, Pitch | Euler angles in degrees. Default yaw of −90° points along the negative Z‑axis, while pitch starts at 0°. |
| MovementSpeed | Translation speed scalar; modified by scroll wheel and by pressing W/A/S/D/Q/E. |
| MouseSensitivity | Scales mouse movement into yaw/pitch changes. |
| Zoom | Field of view for perspective projection; toggled between 45° and 80° with the right mouse button. |
| GetViewMatrix() | Returns glm::lookAt(Position, Position + Front, Up). GLM’s documentation explains that lookAt builds a view matrix from an eye position, target position and up vector[\[5\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,const%20%26%C2%A0%20up). |
| ProcessKeyboard(direction, deltaTime) | Moves the camera along its Front, Right or Up vectors depending on the Camera_Movement enumeration. The displacement is MovementSpeed \* deltaTime so motion is frame‑rate independent. |
| ProcessMouseMovement(xOffset, yOffset) | Adjusts yaw/pitch by scaled mouse deltas and clamps the pitch between −89° and 89° to avoid gimbal lock. Afterwards it recomputes the direction vectors. |
| ProcessMouseScroll(yOffset) | Adjusts MovementSpeed within a safe range (1–45) based on scroll input. |
| ProcessMousePress(leftButton, rightButton) | Reserves a place for button‑specific logic. In this project, zoom toggling is handled in ViewManager instead of here. |

The camera class is flexible enough for both first‑person (FPS) and free‑fly controls. It uses GLM’s matrix functions for projection; the perspective projection matrix is generated by glm::perspective which constructs a symmetric frustum using a field of view, aspect ratio and near/far planes[\[3\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,T%C2%A0%20near%2C%20T%C2%A0%20far). The orthographic matrix is generated by glm::ortho and creates a parallel viewing volume[\[4\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,T%C2%A0%20zNear%2C%20T%C2%A0%20zFar).

### ShapeMeshes

**ShapeMeshes** provides a suite of basic 3‑D primitives and manages their vertex array and buffer objects. A private GLMesh structure holds the VAO, two VBOs (for vertex positions/normals and texture coordinates/indices), the number of vertices and indices, and a slice count for parameterized shapes like cones. When an instance of ShapeMeshes is created, no GPU buffers are allocated; loading occurs on demand.

Available loading methods include:

| Method | Purpose |
| --- | --- |
| LoadBoxMesh() | Generates a cube’s vertices, normals and indices. |
| LoadConeMesh(radius, height, numSlices) | Generates a circular cone. The number of slices controls tessellation. |
| LoadCylinderMesh(radius, height, numSlices) | Generates a capped cylinder. |
| LoadPlaneMesh(width, height) | Creates a rectangular plane lying in the X‑Z plane. Useful for floors, walls and tabletops. |
| LoadPrismMesh() | Generates a triangular prism. |
| LoadPyramid3Mesh() | Generates a three‑sided pyramid. |
| LoadPyramid4Mesh(baseSize, height) | Generates a four‑sided pyramid (a square‑based pyramid). |
| LoadSphereMesh(latitudeSegments, longitudeSegments, radius) | Generates a UV‑mapped sphere using latitude/longitude subdivisions. |
| LoadTaperedCylinderMesh() | Creates a frustum shape where the top radius differs from the base. |
| LoadTorusMesh(mainRadius, tubeRadius, mainSegments, tubeSegments) | Generates a torus. The project also exposes LoadExtraTorusMesh1 and LoadExtraTorusMesh2 for tori with thicker tubes. |

Corresponding draw methods exist to render the meshes filled (e.g. DrawCylinderMesh) or as wire‑frame outlines (e.g. DrawCylinderMeshLines). Additional variants like DrawHalfSphereMesh draw only half of the primitive. For boxes, an enumeration BoxSide allows drawing individual faces.

Each draw call binds the VAO and issues a glDrawElements call for the appropriate primitive type. Because shape data is loaded once and reused many times, the library improves performance when rendering scenes with many instances of the same shape.

## Scene Objects

The project utilizes a scene I built resembling an arcade room. A few highlights:

- **Walls, Floor and Ceiling** – Constructed from scaled planes with wallpaper and trim textures. The ceiling is placed above the camera’s default eye height, and the center, left and right walls are rotated planes to form the enclosure.
- **Soda Can** – Built from a tapered cylinder for the base, a cylinder for the body, a half‑sphere for the top, a thin cylinder for the lid with a tab texture, and a torus for the rim. UV scaling flips the body texture so the label faces the camera.
- **Lamp** – Uses a variety of scaled cylinders for the base and pole, a tapered cylinder for the shade, a bright cylinder for the glowing bulb, and toruses and spheres for decorative hoops. Materials simulate leather, brushed metal and linen.
- **Chair (Stool)** – Composed of a plane seat, cylindrical legs angled outward, cross bars and foot rest made from half toruses. Materials and textures differentiate the cushioned seat and wooden frame.
- **Arcade Machine** – Built from stacked boxes for the cabinet body and screen housing, cylinders and spheres for controls and lights, and planes for the screen and marquee. Various textures are applied to mimic woodgrain, metal trim and screen artwork.

These objects demonstrate how complex models can be assembled from simple primitives combined with carefully chosen transformations, textures and materials.

## Keyboard and Mouse Controls

The application provides an intuitive control scheme for navigating the scene:

| Key/Control | Action |
| --- | --- |
| **W/S** | Move camera forward/backward along the view direction. |
| **A/D** | Strafe camera left/right. |
| **Q/E** | Move camera down/up (vertical translation). |
| **O** | Switch to a front orthographic view. |
| **I** | Switch to a side orthographic view. |
| **U** | Switch to a top orthographic view. |
| **P** | Switch back to the perspective camera. |
| **Right mouse button** | Toggle zoom between a wide (80°) and narrow (45°) field of view. |
| **Left mouse button** | Toggle the flashlight (spotlight). |
| **Middle mouse scroll** | Increase/decrease camera movement speed. |

The cursor is disabled to provide unrestricted mouse motion; GLFW hides and locks the cursor when GLFW_CURSOR_DISABLED is set and re‑centers it automatically[\[2\]](https://www.glfw.org/docs/3.3/input_guide.html#:~:text=If%20you%20wish%20to%20implement,GLFW_CURSOR_DISABLED). Event polling happens every frame via glfwPollEvents, as recommended by the GLFW input guide[\[1\]](https://www.glfw.org/docs/3.3/input_guide.html#:~:text=Event%20processing).

## Third‑party Libraries

- **GLFW** – Handles window creation and input. The input guide explains that event processing must be performed each frame and that disabling the cursor hides and locks it to the window[\[1\]](https://www.glfw.org/docs/3.3/input_guide.html#:~:text=Event%20processing)[\[2\]](https://www.glfw.org/docs/3.3/input_guide.html#:~:text=If%20you%20wish%20to%20implement,GLFW_CURSOR_DISABLED).
- **GLEW** – Loads OpenGL function pointers on platforms where they aren’t available by default. It must be initialized after creating an OpenGL context.
- **GLM** – Provides vector, matrix and quaternion types and transformation functions. The glm::lookAt function constructs a view matrix from the camera’s eye, target and up vector[\[5\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,const%20%26%C2%A0%20up). glm::perspective builds a symmetric perspective projection matrix given a vertical field of view, aspect ratio and near/far planes[\[3\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,T%C2%A0%20near%2C%20T%C2%A0%20far). glm::ortho creates an orthographic projection matrix[\[4\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,T%C2%A0%20zNear%2C%20T%C2%A0%20zFar).
- **GLEW/GLAD** – The glad directory in Includes/Libraries contains headers required by OpenGL for context creation. The project uses GLEW as the extension loader but includes glad as a fallback.

## Building and Running

This project was developed with Microsoft Visual Studio on Windows, but the source files are portable across platforms. To build:

1. Ensure the development environment has OpenGL headers and libraries, GLFW, GLEW and GLM installed. The Includes/Libraries folder supplies these dependencies locally.
2. Compile the project. Run the executable. Use the keyboard and mouse controls described above to explore the scene. The console prints a summary of controls at startup.

## Credits and References

- **LearnOpenGL** – Provides an accessible introduction to OpenGL. It has an in-depth tutorial that goes further than this project. [\[6\]](https://learnopengl.com/).
- **GLM documentation** – The GLM_GTC_matrix_transform module defines functions such as glm::lookAt, glm::perspective and glm::ortho, specifying the parameters (field of view, aspect ratio, near/far planes) and explaining that lookAt builds a view matrix from eye, center and up vectors[\[7\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,const%20%26%C2%A0%20up)[\[3\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,T%C2%A0%20near%2C%20T%C2%A0%20far).
- **GLFW input guide** – Outlines the need for polling events each frame and describes cursor modes. The guide notes that disabling the cursor hides and locks it to the window and that event processing is required every frame[\[1\]](https://www.glfw.org/docs/3.3/input_guide.html#:~:text=Event%20processing)[\[2\]](https://www.glfw.org/docs/3.3/input_guide.html#:~:text=If%20you%20wish%20to%20implement,GLFW_CURSOR_DISABLED).

This documentation reflects the source code at the time of writing and aims to provide a clear overview of each component.

[\[1\]](https://www.glfw.org/docs/3.3/input_guide.html#:~:text=Event%20processing) [\[2\]](https://www.glfw.org/docs/3.3/input_guide.html#:~:text=If%20you%20wish%20to%20implement,GLFW_CURSOR_DISABLED) GLFW: Input guide

<https://www.glfw.org/docs/3.3/input_guide.html>

[\[3\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,T%C2%A0%20near%2C%20T%C2%A0%20far) [\[4\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,T%C2%A0%20zNear%2C%20T%C2%A0%20zFar) [\[5\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,const%20%26%C2%A0%20up) [\[7\]](https://glm.g-truc.net/0.9.7/api/a00174.html#:~:text=GLM_FUNC_DECL%20tmat4x4,const%20%26%C2%A0%20up) 0.9.7: GLM_GTC_matrix_transform

<https://glm.g-truc.net/0.9.7/api/a00174.html>

[\[6\]](https://learnopengl.com) LearnOpenGL

<https://learnopengl.com/>