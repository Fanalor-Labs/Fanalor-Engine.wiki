# 🚀 Getting Started

Ready to start coding? This guide will help you set up your development environment and build **Voltra Engine** from source.

---

## 🛠️ Prerequisites

Before cloning the repository, ensure you have the following tools installed:

1. **C++ Compiler**: Must support **C++20**.
   * *Windows*: Visual Studio 2022 (MSVC) is strictly recommended (libraries are pre-compiled for VC2022).
   * *Linux/macOS*: GCC 10+ or Clang 10+ (requires recompiling dependencies).
2. **CMake**: Version **3.15** or higher.
3. **Git**: For version control.

> **Note on Dependencies:**
> We currently vendor our dependencies (GLFW, GLM) inside the `external/` folder, so you don't need to install them globally.

---

## 📥 1. Cloning the Repository

Open your terminal or command prompt and run:
```bash
git clone https://github.com/VoltraLabs/VoltraEngine.git
cd VoltraEngine
```

---

## 🏗️ 2. Building the Project

We use CMake as our build system. You can build via command line or use an IDE.

### Option A: Using Visual Studio 2022 (Recommended)

1. Open Visual Studio.
2. Select "Open a local folder".
3. Navigate to the `VoltraEngine` folder and select it.
4. Visual Studio should detect `CMakeLists.txt` automatically.
5. Wait for the CMake generation to finish (check the Output window).
6. Select `VoltraEngine.exe` from the startup item dropdown.
7. Press F5 to Build and Run.

### Option B: Using VS Code

1. Open the `VoltraEngine` folder in VS Code.
2. Install the CMake Tools extension.
3. Press `Ctrl+Shift+P` and type `CMake: Configure`.
4. Select your kit (e.g., `Visual Studio Community 2022 Release - amd64`).
5. Click Build on the bottom status bar.

### Option C: Command Line (CLI)
```bash
# Create a build directory
mkdir build
cd build

# Generate project files (for Visual Studio 2022)
cmake ..

# Compile
cmake --build .
```

---

## ✅ 3. Running the Engine

Upon successful compilation, the executable will be located in the `build/` (or `build/Debug/`) directory.

Run it, and you should see a window titled "Voltra Engine v0.0.1" with a deep red background.

### Troubleshooting:

* If the window closes immediately, check the console output for GLFW errors.
* Ensure your GPU drivers support OpenGL 4.6.