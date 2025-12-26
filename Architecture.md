# 🏗️ Architecture & Core Systems

Voltra Engine is built on a modular architecture powered by C++20. This document outlines the current core systems, directory structure, and the engine's lifecycle.

## 📂 Project Structure

The project follows a streamlined C++ structure with integrated headers and implementation:

```
Voltra-Engine/
├── src/
│   ├── Core/
│   │   ├── Application.hpp    # Main application class (header)
│   │   ├── Application.cpp    # Main application class (implementation)
│   │   ├── Window.hpp         # Window abstraction (header)
│   │   ├── Window.cpp         # Window abstraction (implementation)
│   │   ├── Log.hpp            # Logging system (header)
│   │   └── Log.cpp            # Logging system (implementation)
│   ├── Events/
│   │   ├── Event.hpp          # Base event class
│   │   ├── ApplicationEvent.hpp
│   │   ├── KeyEvent.hpp
│   │   └── MouseEvent.hpp
│   ├── Renderer/
│   │   ├── Buffer.hpp         # Buffer abstractions (header)
│   │   └── Buffer.cpp         # Buffer implementations (OpenGL)
│   ├── Vendor/
│   │   └── Glad/              # OpenGL function loader
│   │       ├── include/
│   │       │   └── glad/glad.h
│   │       └── src/glad.c
│   └── main.cpp               # Entry point
├── tests/
│   ├── main_test.cpp          # Basic tests
│   ├── EventTest.cpp          # Event system tests
│   └── BufferTest.cpp         # Renderer buffer tests
├── build/                     # Generated build files (git-ignored)
│   └── _deps/                 # Auto-downloaded dependencies (CMake FetchContent)
├── CMakeLists.txt             # Build configuration
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── LICENSE
```

### Dependency Management

Dependencies are **automatically managed** by CMake using the `FetchContent` module:

- **GLFW 3.3.8**: Handles window creation, OpenGL context, and input events.
- **GLM 1.0.1**: Provides OpenGL mathematics (vectors, matrices, quaternions).
- **spdlog v1.12.0**: Professional logging library with color-coded output.
- **Google Test v1.14.0**: Unit testing framework.

During the first build, CMake will download and configure all dependencies into `build/_deps/`. No manual installation is required!

**Vendor Libraries** (included in source):

- **GLAD**: OpenGL function loader, located in `src/Vendor/Glad/`. GLAD is necessary because modern OpenGL requires loading function pointers at runtime. It's included as source code rather than fetched via CMake to ensure compatibility and simplify the build process.

## 🔄 Engine Lifecycle

The engine's execution flow is linear and managed entirely within the main thread in `src/main.cpp`.

### 1. Initialization Phase

Before the main loop begins, the engine performs the following setup:

#### Logging Initialization
- **spdlog Setup**: Initializes both core and client loggers with color-coded output.
- **Log Levels**: Configured to TRACE level for maximum verbosity during development.

#### Window & Context Setup
- **GLFW Initialization**: Initializes the GLFW library.
- **Context Configuration**: Sets up window hints to request a specific OpenGL context:
  - **Version**: OpenGL 4.6
  - **Profile**: Core Profile (No backward compatibility features)
- **Window Creation**: Instantiates the main display window.
  - **Default Resolution**: 1280x720
  - **Title**: "Voltra Engine"

```cpp
// Initialization sequence (simplified)
Voltra::Log::Init();
VOLTRA_CORE_INFO("Voltra Engine Initialized!");

auto app = std::make_unique<Voltra::Application>();
app->Run();
```

### 2. The Main Loop (Game Loop)
  
  The engine runs a continuous loop until the window is closed. This loop manages time steps and layer updates.
  
  **Per-Frame Operations:**
  
  1.  **Calculate Timestep**: Computes the delta time (`ts`) between frames.
  2.  **Update Layers**: Iterates through the `LayerStack`, calling `OnUpdate(ts)` on each layer (from bottom to top).
  3.  **Render**: (Handled within layers). Layers submit draw commands.
  4.  **Poll Events**: Processes input and window events.
  5.  **Swap Buffers**: Swaps front and back buffers.
  
  ```cpp
  // Main loop (simplified)
  while (m_Running) {
      // Calculate delta time
      float time = (float)glfwGetTime();
      Timestep timestep = time - m_LastFrameTime;
      m_LastFrameTime = time;
  
      // Update all layers
      for (Layer* layer : m_LayerStack)
          layer->OnUpdate(timestep);
  
      m_Window->OnUpdate();
  }
  ```

### 3. Shutdown Phase

When the loop exits:

- **Cleanup**: `glfwTerminate()` is called to free allocated resources and close the graphics context properly.
- **Logger Shutdown**: spdlog automatically flushes and closes all loggers.

## 🧩 Core Components

### Application Class

The `Application` class is the heart of the engine. It manages:

- **Window Lifecycle**: Creates and manages the main window.
- **Main Loop**: Controls the game loop execution.
- **Running State**: Tracks whether the engine should continue running.

**Location**: `src/Core/Application.hpp` and `src/Core/Application.cpp`

### Window Class

The `Window` class provides a clean abstraction over GLFW:

**Key Features:**
- Window creation with customizable properties (title, width, height)
- OpenGL context management
- Event polling
- Window state queries

**Public Interface:**
```cpp
class Window {
public:
    struct Properties {
        std::string Title;
        uint32_t Width;
        uint32_t Height;
    };
    
    Window(const Properties& props = Properties());
    ~Window();
    
    void OnUpdate();
    
    [[nodiscard]] uint32_t GetWidth() const;
    [[nodiscard]] uint32_t GetHeight() const;
    [[nodiscard]] GLFWwindow* GetNativeWindow() const;
    [[nodiscard]] bool ShouldClose() const;
};
```

**Location**: `src/Core/Window.hpp` and `src/Core/Window.cpp`

### Event System

The Event System facilitates communication between the engine and the application layer.

**Key Features:**
- **Blocking Dispatch**: Events are handled immediately when dispatched.
- **Categorization**: Events are filtered by type (Input, Application, Mouse, Keyboard).
- **Flexibility**: Easy subscription model for handling specific events.

**Location**: `src/Events/`

For detailed information, visit the [Event System](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Event-System) page.
  
  ### Layer System
  
  The **Layer System** organizes the application's logic and rendering into a stack of layers.
  
  **Key Features:**
  - **Stack Structure**: Layers are pushed onto a stack. Updates propagate from bottom to top; Events propagate from top to bottom.
  - **Overlays**: Special layers that always sit on top (e.g., Debug UI).
  - **Modular Logic**: Each layer can handle its own state, rendering, and events.
  
  **Usage:**
  ```cpp
  class GameLayer : public Voltra::Layer {
      void OnUpdate(Timestep ts) override { ... }
      void OnEvent(Event& e) override { ... }
  };
  app->PushLayer(new GameLayer());
  ```
  
  ### Input System
  
  The `Input` class provides a static interface for real-time polling of input state.
  
  **Key Features:**
  - **Polling**: `Input::IsKeyPressed(keycode)` or `Input::IsMouseButtonPressed(button)`.
  - **Mouse State**: Get global mouse position (`GetMouseX`, `GetMouseY`).
  - **Implementation**: Platform-specific implementation (currently handling GLFW).

### Log System

The `Log` class provides a professional logging system powered by spdlog:

**Key Features:**
- Separate loggers for engine core and client code
- Color-coded console output
- Multiple log levels (TRACE, INFO, WARN, ERROR, FATAL)
- Thread-safe logging

**Public Interface:**
```cpp
class Log {
public:
    static void Init();
    static std::shared_ptr<spdlog::logger>& GetCoreLogger();
    static std::shared_ptr<spdlog::logger>& GetClientLogger();
};
```

**Macros:**
```cpp
// Engine-side logging
VOLTRA_CORE_TRACE(...)
VOLTRA_CORE_INFO(...)
VOLTRA_CORE_WARN(...)
VOLTRA_CORE_ERROR(...)
VOLTRA_CORE_FATAL(...)

// Client-side logging
VOLTRA_TRACE(...)
VOLTRA_INFO(...)
VOLTRA_WARN(...)
VOLTRA_ERROR(...)
VOLTRA_FATAL(...)
```

**Location**: `src/Core/Log.hpp` and `src/Core/Log.cpp`

For detailed logging usage, see the [Logging System](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Logging-System) page.

### Renderer System

The Renderer System provides platform-agnostic abstractions for graphics rendering, currently implemented with OpenGL 4.6.

**Key Components:**
- **Renderer**: High-level static API for scene submission (`BeginScene`, `Submit`, `EndScene`).
- **RenderCommand**: Interface for executing low-level commands (e.g., Clear, SetClearColor, DrawIndexed).
- **VertexArray**: Encapsulates VertexBuffers and their Layouts.
- **Shader**: Management of compiled shader programs.
- **OrthographicCamera**: 2D camera implementation.

**Design Pattern:**
The renderer uses abstract base classes with platform-specific implementations:
```cpp
// Abstract interface
class VertexBuffer {
    virtual void Bind() const = 0;
    virtual void Unbind() const = 0;
    static std::unique_ptr<VertexBuffer> Create(float* vertices, uint32_t size);
};

// OpenGL implementation (internal)
class OpenGLVertexBuffer : public VertexBuffer {
    // OpenGL-specific implementation
};
```

**Usage Example:**
```cpp
// Create vertex buffer
float vertices[] = { -0.5f, -0.5f, 0.0f, 0.5f, -0.5f, 0.0f, 0.0f, 0.5f, 0.0f };
auto vb = Voltra::VertexBuffer::Create(vertices, sizeof(vertices));

// Set layout
vb->SetLayout({
    { Voltra::ShaderDataType::Float3, "a_Position" }
});

// Use buffer
vb->Bind();
// ... render calls ...
vb->Unbind();
```

**Location**: `src/Renderer/Buffer.hpp` and `src/Renderer/Buffer.cpp`

For detailed renderer documentation, see the [Renderer System](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Renderer-System) page.

## 🛠️ Technical Decisions

### C++ Standard

We utilize **C++20** to leverage modern features such as:
- Concepts (planned for future use)
- Modules (planned for future use)
- `[[nodiscard]]` attributes for safer APIs
- Three-way comparison operator (planned for future use)
- Ranges (planned for future use)

This ensures the codebase remains future-proof and takes advantage of the latest language improvements.

### Data-Oriented Design (DOD)

**Goal**: Unlike traditional Object-Oriented engines, Voltra aims to structure data to maximize CPU cache locality. 

**Future Implementation**: Systems will process components in contiguous memory blocks (ECS approach) rather than iterating over deep object hierarchies.

**Current Status**: The foundation is being laid with clean, modular components that will integrate seamlessly with the planned ECS architecture.

### Memory Management

- **Smart Pointers**: Extensive use of `std::unique_ptr` and `std::shared_ptr` for automatic memory management.
- **RAII**: Resource Acquisition Is Initialization pattern for all resource management.
- **Stack Safety**: Large objects (like `Application`) are heap-allocated to prevent stack overflow.

### Build System

**CMake with FetchContent**:
- Automatic dependency management
- Cross-platform compatibility
- Easy integration with IDEs (Visual Studio, VS Code, CLion)
- Separate test executable for unit testing

## 🔮 Future Architecture

### Planned Systems

1. **Renderer**: Modern rendering pipeline with Vulkan/OpenGL abstraction
   - ✅ Buffer abstractions (VertexBuffer, IndexBuffer) - **Implemented**
   - ✅ Vertex Array Objects (VAO) - **Implemented**
   - ✅ Shader system - **Implemented**
   - ✅ Texture system (Texture2D, TextureManager) - **Implemented**
   - ⏳ Framebuffers
2. **ECS**: Entity Component System for game object management
3. **Asset Manager**: Efficient loading and caching of game assets
4. **Input System**: Abstracted input handling for keyboard, mouse, and gamepad
5. **Scene Graph**: Hierarchical scene management

### Design Principles

- **Modularity**: Each system should be independent and testable
- **Performance**: Data-oriented design for cache-friendly access patterns
- **Flexibility**: Easy to extend and customize for different use cases
- **Simplicity**: Clean APIs that are easy to understand and use

---

For implementation details and code examples, explore the other wiki pages or dive into the source code!