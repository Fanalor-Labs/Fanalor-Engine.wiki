# ⚡ Welcome to the Voltra Engine Wiki

**Voltra Engine** is a high-performance 3D graphics engine developed from scratch in **C++20**. The project aims to build a modern architecture based on **Data-Oriented Design**, fully optimized for current hardware capabilities.

---

## 📚 Documentation Sections

Explore the documentation to understand how the engine works and how you can contribute:

* **[🏗️ Architecture & Core Systems](Architecture)**
    * Deep dive into the engine's lifecycle, memory management, and the main loop.
* **[🚀 Getting Started](Getting-Started)**
    * Step-by-step guide to setting up your development environment and building the engine.
* **[🤝 Contribution Guide](Contributing)**
    * Learn about our coding standards, git flow, and how to submit Pull Requests.
* **[🛡️ Code of Conduct](Code-of-Conduct)**
    * Our pledge to foster an open and welcoming community.

---

## 🚧 Current Status

The engine is currently in its **Initial Core** phase. We are laying the foundations for a robust rendering system.

| Feature | Status | Details |
| :--- | :---: | :--- |
| **Window Abstraction** | ✅ | Cross-platform window management via [GLFW](https://www.glfw.org/). |
| **Graphics Context** | ✅ | OpenGL 4.6 Core Profile initialization. |
| **Math Library** | ✅ | Integrated vector mathematics using [GLM](https://github.com/g-truc/glm). |
| **Build System** | ✅ | Modern CMake (3.15+) configuration. |
| **Rendering System** | 🚧 | *Work in Progress* |
| **ECS Architecture** | ⏳ | *Planned* |

---

## 🛠️ Quick Requirements

To build **Voltra Engine**, ensure your environment meets the following requirements:

* **C++ Standard:** C++20 compliant compiler (MSVC Visual Studio 2022+ recommended).
* **Build System:** CMake 3.15 or higher.
* **Dependencies:**
    * **GLFW** (Windowing & Input)
    * **GLM** (Mathematics)
    * *(Dependencies are currently included in `external/`)*

---

## 🔗 Useful Links

* [📂 GitHub Repository](https://github.com/VoltraLabs/VoltraEngine)
* [🐛 Issue Tracker](https://github.com/VoltraLabs/VoltraEngine/issues)

> *This Wiki is constantly evolving. If you find missing information, feel free to open an issue or submit a documentation PR!*