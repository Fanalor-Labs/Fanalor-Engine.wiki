# ⚡ Welcome to the Voltra Engine Wiki

Voltra Engine is a high-performance 3D graphics engine developed from scratch in C++20. The project aims to build a modern architecture based on Data-Oriented Design, fully optimized for current hardware capabilities.

## 📚 Documentation Sections

Explore the documentation to understand how the engine works and how you can contribute:

- **[🏗️ Architecture & Core Systems](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Architecture)**  
  Deep dive into the engine's lifecycle, memory management, and the main loop.

- **[🎨 Renderer System](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Renderer-System)**  
  Complete guide to the rendering system, buffer abstractions, and OpenGL integration.

- **[⚡ Event System](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Event-System)**  
  Detailed explanation of the blocking event system.

- **[🚀 Getting Started](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Getting-Started)**  
  Step-by-step guide to setting up your development environment and building the engine.

- **[📝 Logging System](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Logging-System)**  
  Learn how to use the integrated spdlog logging system for debugging and monitoring.

- **[🧪 Testing Guide](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Testing-Guide)**  
  Guide for writing and running tests with Google Test framework.

- **[🤝 Contribution Guide](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Contribution-Guide)**  
  Learn about our coding standards, git flow, and how to submit Pull Requests.

- **[🛡️ Code of Conduct](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Code-of-Conduct)**  
  Our pledge to foster an open and welcoming community.

## 🚧 Current Status

The engine is currently in its **Initial Core** phase. We are laying the foundations for a robust rendering system.

**Implemented Systems:**
- ✅ Window Management (GLFW 3.3.8)
- ✅ OpenGL 4.6 Core Profile Context (via GLAD)
- ✅ Blocking Event System
- ✅ Mathematics Library (GLM 1.0.1)
- ✅ Logging System (spdlog v1.12.0)
- ✅ Testing Framework (Google Test v1.14.0)
- ✅ Buffer Abstractions (VertexBuffer, IndexBuffer)
- ✅ Vertex Array Objects (VAO)
- ✅ Shader System
- ✅ Texture System (Texture2D & TextureManager)

**Planned:**
- ⏳ Entity Component System (ECS)
- ⏳ Asset Management System (Expanded)

## 🛠️ Quick Requirements

To build Voltra Engine, ensure your environment meets the following requirements:

- **C++ Standard:** C++20 compliant compiler (MSVC Visual Studio 2022+ recommended).
- **Build System:** CMake 3.15 or higher.
- **Internet Connection:** Required for first build to automatically fetch dependencies.

**Dependencies (Automatically Managed):**

All dependencies are automatically downloaded and configured by CMake using FetchContent:

- **GLFW 3.3.8** - Windowing & Input
- **GLM 1.0.1** - Mathematics
- **spdlog v1.12.0** - Logging
- **Google Test v1.14.0** - Testing

> **Note:** No manual installation of dependencies is required! CMake will handle everything during the first build.

**Vendor Libraries (Included in Source):**

- **GLAD** - OpenGL function loader (located in `src/Vendor/Glad/`)

## 🔗 Useful Links

- [📂 GitHub Repository](https://github.com/Voltra-Labs/Voltra-Engine)
- [🐛 Issue Tracker](https://github.com/Voltra-Labs/Voltra-Engine/issues)
- [📋 Project Board](https://github.com/Voltra-Labs/Voltra-Engine/projects)

---

This Wiki is constantly evolving. If you find missing information, feel free to open an issue or submit a documentation PR!