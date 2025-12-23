# 📝 Logging System

Voltra Engine includes a professional logging system powered by [spdlog](https://github.com/gabime/spdlog), providing color-coded console output, multiple log levels, and thread-safe logging.

## 🎯 Overview

The logging system is designed to help you debug and monitor the engine and your game/application code. It provides:

- **Separate Loggers**: Distinct loggers for engine core and client code
- **Color-Coded Output**: Different colors for different log levels
- **Multiple Log Levels**: TRACE, INFO, WARN, ERROR, FATAL
- **Thread-Safe**: Safe to use from multiple threads
- **High Performance**: Minimal overhead thanks to spdlog's efficient design

## 🚀 Quick Start

### Initialization

The logging system is automatically initialized when the engine starts:

```cpp
// In main.cpp
Voltra::Log::Init();
```

This sets up both the core logger (for engine code) and the client logger (for game/app code).

### Basic Usage

```cpp
// Engine-side logging (use in engine code)
VOLTRA_CORE_INFO("Engine initialized successfully!");
VOLTRA_CORE_WARN("This is a warning from the engine");

// Client-side logging (use in game/app code)
VOLTRA_INFO("Game started");
VOLTRA_ERROR("Failed to load asset: {}", assetName);
```

## 📋 Available Macros

### Engine Core Macros

Use these macros in **engine code** (files in `src/Core/`):

| Macro | Level | Color | Use Case |
|-------|-------|-------|----------|
| `VOLTRA_CORE_TRACE(...)` | TRACE | Gray | Detailed trace information for debugging |
| `VOLTRA_CORE_INFO(...)` | INFO | Green | General informational messages |
| `VOLTRA_CORE_WARN(...)` | WARN | Yellow | Warning messages that don't stop execution |
| `VOLTRA_CORE_ERROR(...)` | ERROR | Red | Error messages for recoverable errors |
| `VOLTRA_CORE_FATAL(...)` | FATAL | Red (Bold) | Critical errors that may crash the engine |

### Client Macros

Use these macros in **game/application code**:

| Macro | Level | Color | Use Case |
|-------|-------|-------|----------|
| `VOLTRA_TRACE(...)` | TRACE | Gray | Detailed trace information for debugging |
| `VOLTRA_INFO(...)` | INFO | Green | General informational messages |
| `VOLTRA_WARN(...)` | WARN | Yellow | Warning messages that don't stop execution |
| `VOLTRA_ERROR(...)` | ERROR | Red | Error messages for recoverable errors |
| `VOLTRA_FATAL(...)` | FATAL | Red (Bold) | Critical errors that may crash the game |

## 💡 Usage Examples

### Simple Messages

```cpp
VOLTRA_CORE_INFO("Window created successfully");
VOLTRA_INFO("Player spawned");
```

### Formatted Messages

The logging macros support [fmt](https://fmt.dev/latest/index.html) style formatting:

```cpp
// Basic formatting
VOLTRA_CORE_INFO("Window size: {}x{}", width, height);

// Multiple arguments
VOLTRA_INFO("Player {} scored {} points", playerName, score);

// Floating point precision
VOLTRA_CORE_TRACE("Delta time: {:.3f}ms", deltaTime);

// Hexadecimal
VOLTRA_CORE_INFO("Memory address: 0x{:X}", address);
```

### Conditional Logging

```cpp
if (result != SUCCESS) {
    VOLTRA_CORE_ERROR("Operation failed with code: {}", result);
}

// Or use early return pattern
if (!texture->Load(path)) {
    VOLTRA_ERROR("Failed to load texture: {}", path);
    return false;
}
```

### Logging in Loops (Use Sparingly)

```cpp
// ❌ BAD: Logging every frame
void Update(float dt) {
    VOLTRA_TRACE("Update called with dt: {}", dt);  // Too verbose!
}

// ✅ GOOD: Logging important events
void Update(float dt) {
    if (player->IsDead()) {
        VOLTRA_INFO("Player died at position ({}, {})", player->x, player->y);
    }
}
```

## 🎨 Log Levels Explained

### TRACE

**When to use**: Extremely detailed information for debugging specific issues.

```cpp
VOLTRA_CORE_TRACE("Entering function: ProcessInput()");
VOLTRA_CORE_TRACE("Mouse position: ({}, {})", mouseX, mouseY);
```

**Note**: TRACE logs can be very verbose. Consider disabling them in release builds.

### INFO

**When to use**: General informational messages about the application's state.

```cpp
VOLTRA_CORE_INFO("OpenGL Version: {}", glGetString(GL_VERSION));
VOLTRA_INFO("Level loaded: {}", levelName);
```

### WARN

**When to use**: Potentially harmful situations that don't prevent execution.

```cpp
VOLTRA_CORE_WARN("Texture size is not power of 2: {}x{}", width, height);
VOLTRA_WARN("Player health is low: {}", health);
```

### ERROR

**When to use**: Error events that might still allow the application to continue.

```cpp
VOLTRA_CORE_ERROR("Failed to load shader: {}", shaderPath);
VOLTRA_ERROR("Audio file not found: {}", audioPath);
```

### FATAL

**When to use**: Very severe errors that will likely lead to application termination.

```cpp
VOLTRA_CORE_FATAL("Failed to initialize OpenGL context!");
VOLTRA_FATAL("Out of memory!");
```

## ⚙️ Configuration

### Changing Log Level

By default, all log levels are enabled (set to TRACE). You can change this in `src/Core/Log.cpp`:

```cpp
void Log::Init() {
    spdlog::set_pattern("%^[%T] %n: %v%$");
    
    s_CoreLogger = spdlog::stdout_color_mt("VOLTRA");
    s_CoreLogger->set_level(spdlog::level::info);  // Only INFO and above
    
    s_ClientLogger = spdlog::stdout_color_mt("APP");
    s_ClientLogger->set_level(spdlog::level::warn);  // Only WARN and above
}
```

### Custom Log Pattern

The default pattern is `[%T] %n: %v` which produces:

```
[14:30:45] VOLTRA: Window created successfully
```

You can customize this in `Log::Init()`:

```cpp
// Add date
spdlog::set_pattern("%^[%Y-%m-%d %T] %n: %v%$");
// Output: [2024-12-23 14:30:45] VOLTRA: Window created successfully

// Add log level
spdlog::set_pattern("%^[%T] [%l] %n: %v%$");
// Output: [14:30:45] [info] VOLTRA: Window created successfully

// Add source location (requires spdlog 1.4+)
spdlog::set_pattern("%^[%T] %n [%s:%#]: %v%$");
// Output: [14:30:45] VOLTRA [Window.cpp:42]: Window created successfully
```

See [spdlog pattern flags](https://github.com/gabime/spdlog/wiki/3.-Custom-formatting#pattern-flags) for more options.

## 🎯 Best Practices

### 1. Use the Correct Logger

```cpp
// ✅ GOOD: Use CORE macros in engine code
// In src/Core/Window.cpp
VOLTRA_CORE_INFO("Window created");

// ✅ GOOD: Use client macros in game code
// In your game code
VOLTRA_INFO("Game started");

// ❌ BAD: Using client macros in engine code
// In src/Core/Window.cpp
VOLTRA_INFO("Window created");  // Wrong logger!
```

### 2. Provide Context

```cpp
// ❌ BAD: Vague message
VOLTRA_ERROR("Failed");

// ✅ GOOD: Specific message with context
VOLTRA_ERROR("Failed to load texture from path: {}", texturePath);
```

### 3. Don't Log in Hot Paths

```cpp
// ❌ BAD: Logging every frame
void Render() {
    VOLTRA_TRACE("Rendering frame");  // Called 60+ times per second!
    // ... render code ...
}

// ✅ GOOD: Log important events only
void Render() {
    if (frameCount % 1000 == 0) {
        VOLTRA_INFO("Rendered {} frames", frameCount);
    }
    // ... render code ...
}
```

### 4. Use Appropriate Log Levels

```cpp
// ❌ BAD: Using ERROR for non-errors
VOLTRA_ERROR("Player moved to position ({}, {})", x, y);

// ✅ GOOD: Use INFO for informational messages
VOLTRA_INFO("Player moved to position ({}, {})", x, y);

// ✅ GOOD: Use ERROR for actual errors
if (!file.Open()) {
    VOLTRA_ERROR("Failed to open file: {}", filename);
}
```

### 5. Format Efficiently

```cpp
// ❌ BAD: String concatenation
VOLTRA_INFO(std::string("Player: ") + playerName + " scored");

// ✅ GOOD: Use formatting
VOLTRA_INFO("Player: {} scored", playerName);
```

## 🔧 Advanced Usage

### Accessing Loggers Directly

If you need more control, you can access the loggers directly:

```cpp
auto& logger = Voltra::Log::GetCoreLogger();
logger->info("Direct logger access");
logger->flush();  // Force flush to console
```

### Conditional Compilation

For release builds, you might want to disable TRACE logs:

```cpp
#ifdef NDEBUG
    #define VOLTRA_CORE_TRACE(...) ((void)0)
    #define VOLTRA_TRACE(...) ((void)0)
#else
    #define VOLTRA_CORE_TRACE(...) ::Voltra::Log::GetCoreLogger()->trace(__VA_ARGS__)
    #define VOLTRA_TRACE(...) ::Voltra::Log::GetClientLogger()->trace(__VA_ARGS__)
#endif
```

## 📚 Further Reading

- [spdlog GitHub Repository](https://github.com/gabime/spdlog)
- [spdlog Documentation](https://github.com/gabime/spdlog/wiki)
- [fmt Formatting Documentation](https://fmt.dev/latest/syntax.html)

---

For more information on the engine's architecture, see the [Architecture](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Architecture) page.
