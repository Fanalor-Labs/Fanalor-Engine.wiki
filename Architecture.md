# 🏗️ Architecture & Core Systems

Voltra Engine is built on a modular architecture powered by **C++20**. This document outlines the current core systems, directory structure, and the engine's lifecycle.

---

## 📂 Project Structure

The project follows a standard C++ structure to keep headers and implementation separate:

* **`src/`**: Contains the source code (`.cpp`) and the entry point (`main.cpp`).
* **`include/`**: Reserved for header files (`.hpp`).
* **`external/`**: Third-party dependencies managed locally to ensure stability.
    * **GLFW**: Handles window creation, OpenGL context, and input events.
    * **GLM**: Provides OpenGL mathematics (vectors, matrices, quaternions).

---

## 🔄 Engine Lifecycle

The engine's execution flow is linear and managed entirely within the main thread in `src/main.cpp`.

### 1. Initialization Phase
Before the main loop begins, the engine performs the following setup:
* **GLFW Initialization**: Initializes the GLFW library.
* **Context Configuration**: Sets up window hints to request a specific OpenGL context:
    * **Version**: OpenGL 4.6
    * **Profile**: Core Profile (No backward compatibility features).
* **Window Creation**: Instantiates the main display window.
    * *Current Resolution*: 1280x720
    * *Title*: Voltra Engine v0.0.1

### 2. The Main Loop (Game Loop)
Once initialized, the engine enters a `while` loop that continues until the window receives a close signal (`!glfwWindowShouldClose`).

**Per-Frame Operations:**
1.  **Clear Screen**: The framebuffer is cleared.
    * *Debug Color*: A deep red (`#CC1A1A`) is currently used to verify the context is active.
2.  **Render Pass**: (Placeholder for the future Rendering System).
3.  **Swap Buffers**: Swaps the front and back buffers to display the new frame (Double Buffering).
4.  **Poll Events**: Processes pending events (keyboard input, mouse movement, window resizing).

### 3. Shutdown Phase
When the loop exits:
* **Cleanup**: `glfwTerminate()` is called to free allocated resources and close the graphics context properly.

---

## 🛠️ Technical Decisions

### C++ Standard
We utilize **C++20** to leverage modern features such as concepts and modules (planned), ensuring the codebase remains future-proof.

### Data-Oriented Design (DOD)
*Goal:* Unlike traditional Object-Oriented engines, Voltra aims to structure data to maximize CPU cache locality. Systems will process components in contiguous memory blocks (ECS approach) rather than iterating over deep object hierarchies.