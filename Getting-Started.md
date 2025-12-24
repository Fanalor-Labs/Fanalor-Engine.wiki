# 🚀 Getting Started

Ready to start coding? This guide will help you set up your development environment and build Voltra Engine from source.

## 🛠️ Prerequisites

Before cloning the repository, ensure you have the following tools installed:

1. **C++ Compiler**: Must support C++20.
   - **Windows**: Visual Studio 2022 (MSVC) is recommended.
   - **Linux**: GCC 10+ or Clang 10+.
   - **macOS**: Clang 10+ (via Xcode Command Line Tools).

2. **CMake**: Version 3.15 or higher.
   - Download from [cmake.org](https://cmake.org/download/)
   - Or install via package manager:
     ```bash
     # Windows (Chocolatey)
     choco install cmake
     
     # Linux (Ubuntu/Debian)
     sudo apt install cmake
     
     # macOS (Homebrew)
     brew install cmake
     ```

3. **Git**: For version control.
   - Download from [git-scm.com](https://git-scm.com/)

4. **Internet Connection**: Required for the first build to automatically download dependencies.

> **Note on Dependencies**: All dependencies (GLFW, GLM, spdlog, Google Test) are **automatically downloaded and configured** by CMake using FetchContent. You don't need to install anything manually! GLAD (OpenGL loader) is included as a vendor library in `src/Vendor/Glad/`.

## 📥 1. Cloning the Repository

Open your terminal or command prompt and run:

```bash
git clone https://github.com/Voltra-Labs/Voltra-Engine.git
cd Voltra-Engine
```

## 🏗️ 2. Building the Project

We use CMake as our build system. You can build via command line or use an IDE.

### Option A: Using Visual Studio 2022 (Recommended for Windows)

1. Open **Visual Studio 2022**.
2. Select **"Open a local folder"**.
3. Navigate to the `Voltra-Engine` folder and select it.
4. Visual Studio should detect `CMakeLists.txt` automatically.
5. Wait for the CMake generation to finish (check the **Output** window).
   - First build will download dependencies automatically.
6. Select **VoltraEngine.exe** from the startup item dropdown.
7. Press **F5** to Build and Run.

### Option B: Using VS Code

1. Open the `Voltra-Engine` folder in **VS Code**.
2. Install the **CMake Tools** extension (if not already installed).
3. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS) and type **"CMake: Configure"**.
4. Select your kit (e.g., `Visual Studio Community 2022 Release - amd64` on Windows, or `GCC` on Linux).
5. Click **Build** on the bottom status bar.
6. Once built, click **Run** to execute the engine.

### Option C: Command Line (CLI)

```bash
# Create a build directory
mkdir build
cd build

# Generate project files
cmake ..

# Compile the engine
cmake --build . --config Release

# Run the engine
# Windows
.\Release\VoltraEngine.exe

# Linux/macOS
./VoltraEngine
```

> **First Build Note**: The first build will take longer as CMake downloads and configures all dependencies (GLFW, GLM, spdlog, Google Test). Subsequent builds will be much faster.

## ✅ 3. Running the Engine

After building, you should see a window with a gray background. This confirms that:
- ✅ GLFW is working correctly
- ✅ OpenGL context is initialized
- ✅ The main loop is running

You should also see log output in the console:

```
[HH:MM:SS] VOLTRA: Voltra Engine Initialized!
[HH:MM:SS] VOLTRA: Creating window Voltra Engine (1280, 720)
[HH:MM:SS] VOLTRA: Initialized: 1280x720
```

### Closing the Engine

Simply close the window or press `Alt+F4` (Windows) / `Cmd+Q` (macOS).

## 🧪 4. Running Tests

Voltra Engine includes a test suite built with Google Test.

### Running Tests via CTest

```bash
cd build
ctest --output-on-failure
```

### Running Tests Directly

```bash
# Windows
.\Release\VoltraTests.exe

# Linux/macOS
./VoltraTests
```

You should see output like:

```
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from BasicTest
[ RUN      ] BasicTest.AssertionTrue
[       OK ] BasicTest.AssertionTrue (0 ms)
[----------] 1 test from BasicTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 1 test.
```

## 🔧 Troubleshooting

### CMake Configuration Fails

**Problem**: CMake fails to configure the project.

**Solutions**:
- Ensure CMake version is 3.15 or higher: `cmake --version`
- Delete the `build/` directory and try again
- Check that you have an internet connection (for dependency download)

### Dependency Download Fails

**Problem**: CMake fails to download GLFW, GLM, spdlog, or Google Test.

**Solutions**:
- Check your internet connection
- If behind a proxy, configure Git to use it:
  ```bash
  git config --global http.proxy http://proxy.example.com:8080
  ```
- Try building again - CMake will resume the download

### OpenGL Context Creation Fails

**Problem**: Window creation fails with an OpenGL error.

**Solutions**:
- Update your graphics drivers
- Check if your GPU supports OpenGL 4.6:
  - Download and run [OpenGL Extensions Viewer](https://www.realtech-vr.com/home/glview)
- If your GPU doesn't support OpenGL 4.6, you can modify `src/Core/Window.cpp` to request an older version (e.g., 4.1):
  ```cpp
  glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 4);
  glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 1);
  ```

### Compiler Errors

**Problem**: Build fails with C++ compiler errors.

**Solutions**:
- Ensure your compiler supports C++20
- On Windows: Use Visual Studio 2022 or newer
- On Linux: Use GCC 10+ or Clang 10+
- On macOS: Use Xcode 12+ or newer

### Tests Fail to Run

**Problem**: Test executable doesn't run or crashes.

**Solutions**:
- Ensure the build completed successfully
- Check that Google Test was downloaded correctly (check `build/_deps/googletest-src/`)
- Try rebuilding from scratch:
  ```bash
  rm -rf build
  mkdir build
  cd build
  cmake ..
  cmake --build . --config Release
  ```

## 📚 Next Steps

Now that you have Voltra Engine running, you can:

1. **Explore the Code**: Check out `src/Core/` to see how the engine is structured.
2. **Read the Architecture**: Learn about the engine's design in the [Architecture](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Architecture) page.
3. **Learn the Renderer**: Understand buffer abstractions in the [Renderer System](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Renderer-System) page.
4. **Learn Logging**: See how to use the logging system in the [Logging System](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Logging-System) page.
5. **Write Tests**: Learn how to write tests in the [Testing Guide](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Testing-Guide) page.
6. **Contribute**: Read the [Contribution Guide](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Contribution-Guide) to start contributing!

## 🆘 Need Help?

If you're stuck or have questions:

- 📖 Check the [Wiki](https://github.com/Voltra-Labs/Voltra-Engine/wiki) for more documentation
- 🐛 [Open an issue](https://github.com/Voltra-Labs/Voltra-Engine/issues) if you found a bug
- 💬 Start a [discussion](https://github.com/Voltra-Labs/Voltra-Engine/discussions) for general questions

Happy coding! 🚀