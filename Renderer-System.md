# 🎨 Renderer System

The **Voltra Engine Renderer** is built on a modern, abstraction-based architecture that separates the rendering API (OpenGL, Vulkan, etc.) from the engine's core logic. This design allows for future multi-API support while maintaining clean, testable code.

## 🏗️ Architecture Overview

The renderer follows a **Platform Abstraction Pattern**:

```
┌─────────────────────────────────────┐
│     Engine/Game Code                │
│  (API-agnostic rendering calls)     │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
|   High-Level Renderer API           |
|   (BeginScene, Submit, EndScene)    |
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   RenderCommand / RendererAPI       │
│   (Clear, DrawIndexed)              │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Renderer Abstraction Layer        │
│   (VertexArray, Shader, Buffers)    │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Platform Implementation            │
│  (OpenGLVertexBuffer, etc.)         │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Graphics API (OpenGL 4.6)         │
│   via GLAD Loader                   │
└─────────────────────────────────────┘
```

This architecture ensures that:
- ✅ Engine code is **API-agnostic**
- ✅ Easy to add support for **Vulkan, DirectX, Metal** in the future
- ✅ **Testable** without requiring a graphics context
- ✅ **Clean separation** of concerns

## 🔧 Core Components

### GLAD - OpenGL Loader

**GLAD** (OpenGL Loader-Generator) is used to load OpenGL function pointers at runtime.

**Location**: `src/Vendor/Glad/`

**Why GLAD?**
- Modern OpenGL requires loading function pointers dynamically
- GLAD is lightweight and easy to integrate
- Supports OpenGL 4.6 Core Profile

**Integration**:
```cpp
// In Window.cpp - Initialization
int status = gladLoadGLLoader((GLADloadproc)glfwGetProcAddress);
if (!status) {
    VOLTRA_CORE_FATAL("Failed to initialize Glad!");
    return;
}
```

GLAD is initialized automatically when the window is created, so you don't need to worry about it in your application code.

### Buffer Abstractions

The renderer provides two main buffer types for vertex data management:

#### VertexBuffer

Stores vertex data (positions, colors, normals, etc.) on the GPU.

**Abstract Interface**:
```cpp
class VertexBuffer {
public:
    virtual ~VertexBuffer() = default;
    
    virtual void Bind() const = 0;
    virtual void Unbind() const = 0;
    
    virtual const BufferLayout& GetLayout() const = 0;
    virtual void SetLayout(const BufferLayout& layout) = 0;
    
    static std::unique_ptr<VertexBuffer> Create(float* vertices, uint32_t size);
};
```

**Usage Example**:
```cpp
// Define vertex data
float vertices[] = {
    // Positions        // Colors
    -0.5f, -0.5f, 0.0f, 1.0f, 0.0f, 0.0f,  // Bottom-left (red)
     0.5f, -0.5f, 0.0f, 0.0f, 1.0f, 0.0f,  // Bottom-right (green)
     0.0f,  0.5f, 0.0f, 0.0f, 0.0f, 1.0f   // Top (blue)
};

// Create vertex buffer
auto vertexBuffer = Voltra::VertexBuffer::Create(vertices, sizeof(vertices));

// Define layout
vertexBuffer->SetLayout({
    { Voltra::ShaderDataType::Float3, "a_Position" },
    { Voltra::ShaderDataType::Float3, "a_Color" }
});

// Use the buffer
vertexBuffer->Bind();
// ... render calls ...
vertexBuffer->Unbind();
```

#### IndexBuffer

Stores indices for indexed drawing, allowing vertex reuse and memory optimization.

**Abstract Interface**:
```cpp
class IndexBuffer {
public:
    virtual ~IndexBuffer() = default;
    
    virtual void Bind() const = 0;
    virtual void Unbind() const = 0;
    
    virtual uint32_t GetCount() const = 0;
    
    static std::unique_ptr<IndexBuffer> Create(uint32_t* indices, uint32_t count);
};
```

**Usage Example**:
```cpp
// Define vertices (square)
float vertices[] = {
    -0.5f, -0.5f, 0.0f,  // 0: Bottom-left
     0.5f, -0.5f, 0.0f,  // 1: Bottom-right
     0.5f,  0.5f, 0.0f,  // 2: Top-right
    -0.5f,  0.5f, 0.0f   // 3: Top-left
};

// Define indices (two triangles forming a quad)
uint32_t indices[] = {
    0, 1, 2,  // First triangle
    2, 3, 0   // Second triangle
};

auto vertexBuffer = Voltra::VertexBuffer::Create(vertices, sizeof(vertices));
auto indexBuffer = Voltra::IndexBuffer::Create(indices, 6);

// Render
vertexBuffer->Bind();
indexBuffer->Bind();
glDrawElements(GL_TRIANGLES, indexBuffer->GetCount(), GL_UNSIGNED_INT, nullptr);
```

### BufferLayout System

The `BufferLayout` class describes the structure of vertex data, making it easy to configure vertex attributes.

#### ShaderDataType

Enum representing supported data types:

```cpp
enum class ShaderDataType {
    None = 0,
    Float, Float2, Float3, Float4,
    Mat3, Mat4,
    Int, Int2, Int3, Int4,
    Bool
};
```

**Size Reference**:
| Type | Size (bytes) | Components |
|------|--------------|------------|
| `Float` | 4 | 1 |
| `Float2` | 8 | 2 |
| `Float3` | 12 | 3 |
| `Float4` | 16 | 4 |
| `Mat3` | 36 | 9 |
| `Mat4` | 64 | 16 |
| `Int` | 4 | 1 |
| `Bool` | 1 | 1 |

#### BufferElement

Represents a single element in the buffer layout:

```cpp
struct BufferElement {
    std::string Name;
    ShaderDataType Type;
    uint32_t Size;
    size_t Offset;
    bool Normalized;
    
    BufferElement(ShaderDataType type, const std::string& name, bool normalized = false);
    uint32_t GetComponentCount() const;
};
```

#### BufferLayout

Manages a collection of buffer elements:

```cpp
class BufferLayout {
public:
    BufferLayout() {}
    BufferLayout(const std::initializer_list<BufferElement>& elements);
    
    uint32_t GetStride() const;
    const std::vector<BufferElement>& GetElements() const;
    
    // Iterator support for range-based loops
    std::vector<BufferElement>::iterator begin();
    std::vector<BufferElement>::iterator end();
};
```

**Complete Example**:
```cpp
// Define a complex vertex layout
Voltra::BufferLayout layout = {
    { Voltra::ShaderDataType::Float3, "a_Position" },
    { Voltra::ShaderDataType::Float3, "a_Normal" },
    { Voltra::ShaderDataType::Float4, "a_Color" },
    { Voltra::ShaderDataType::Float2, "a_TexCoord" }
};

// The layout automatically calculates:
// - Element offsets: 0, 12, 24, 40
// - Element sizes: 12, 12, 16, 8
// - Total stride: 48 bytes

vertexBuffer->SetLayout(layout);

// Iterate over elements (useful for setting up vertex attributes)
for (const auto& element : layout) {
    VOLTRA_CORE_INFO("Element: {}, Size: {}, Offset: {}", 
                     element.Name, element.Size, element.Offset);
}
```


  ### VertexArray (VAO)
  
  The `VertexArray` wraps vertex buffers and index buffers into a single bindable object.
  
  ```cpp
  // Create and Configure
  auto m_VertexArray = Voltra::VertexArray::Create();
  
  // Add Vertex Buffer (Layout must be set first)
  m_VertexArray->AddVertexBuffer(m_VertexBuffer);
  
  // Set Index Buffer
  m_VertexArray->SetIndexBuffer(m_IndexBuffer);
  
  // Usage
  m_VertexArray->Bind();
  ```
  
  ### Shader System
  
  The `Shader` class manages compilation and linking of shader programs.
  
  **Features:**
  - Create from source strings (Vertex & Fragment)
  - Read from files (coming soon)
  - Uniform uploading (`UploadUniformMat4`, `UploadUniformFloat3`, etc.)
  
  ```cpp
  // Create Shader
  std::string vertexSrc = "...";
  std::string fragmentSrc = "...";
  m_Shader = std::make_shared<Voltra::Shader>(vertexSrc, fragmentSrc);
  
  // Use and Upload Uniforms
  m_Shader->Bind();
  m_Shader->UploadUniformFloat3("u_Color", {0.8f, 0.2f, 0.3f});
  ```
  
  ### RenderCommand & Renderer
  
  **RenderCommand** acts as a stateless queue for rendering commands, dispatching them to the (currently immediate) platform **RendererAPI**.
  
  **Renderer** is the high-level scene manager.
  
  ```cpp
  // 1. Begin Scene (sets view-projection)
  Voltra::Renderer::BeginScene(camera);
  
  // 2. Submit objects to be drawn
  Voltra::Renderer::Submit(vertexArray, shader, transform);
  
  // 3. End Scene
  Voltra::Renderer::EndScene();
  ```
  
  ## 💡 Usage Patterns

### Pattern 1: Simple Triangle

```cpp
  // 1. Create a Vertex Array
  auto vertexArray = Voltra::VertexArray::Create();
  
  // 2. Define Vertex Data
  float vertices[] = {
      -0.5f, -0.5f, 0.0f,
       0.5f, -0.5f, 0.0f,
       0.0f,  0.5f, 0.0f
  };
  
  auto vertexBuffer = Voltra::VertexBuffer::Create(vertices, sizeof(vertices));
  
  // 3. Set Layout (Crucial!)
  vertexBuffer->SetLayout({
      { Voltra::ShaderDataType::Float3, "a_Position" }
  });
  
  // 4. Add Buffer to VAO
  vertexArray->AddVertexBuffer(vertexBuffer);
  
  // 5. Render
  vertexArray->Bind();
  Voltra::RenderCommand::DrawIndexed(vertexArray); // Note: DrawIndexed works for non-indexed too if count is managed
  // Or for now, directly:
  // glDrawArrays(GL_TRIANGLES, 0, 3);
  ```

### Pattern 2: Indexed Quad

```cpp
// 4 vertices instead of 6 (saves memory)
float vertices[] = {
    -0.5f, -0.5f, 0.0f,  // 0
     0.5f, -0.5f, 0.0f,  // 1
     0.5f,  0.5f, 0.0f,  // 2
    -0.5f,  0.5f, 0.0f   // 3
};

uint32_t indices[] = {
    0, 1, 2,  // Triangle 1
    2, 3, 0   // Triangle 2
};

auto vb = Voltra::VertexBuffer::Create(vertices, sizeof(vertices));
vb->SetLayout({ { Voltra::ShaderDataType::Float3, "a_Position" } });

auto ib = Voltra::IndexBuffer::Create(indices, 6);

vb->Bind();
ib->Bind();
glDrawElements(GL_TRIANGLES, ib->GetCount(), GL_UNSIGNED_INT, nullptr);
```

### Pattern 3: Complex Vertex Data

```cpp
struct Vertex {
    glm::vec3 Position;
    glm::vec3 Normal;
    glm::vec2 TexCoord;
    glm::vec4 Color;
};

Vertex vertices[] = {
    { {-0.5f, -0.5f, 0.0f}, {0.0f, 0.0f, 1.0f}, {0.0f, 0.0f}, {1.0f, 0.0f, 0.0f, 1.0f} },
    { { 0.5f, -0.5f, 0.0f}, {0.0f, 0.0f, 1.0f}, {1.0f, 0.0f}, {0.0f, 1.0f, 0.0f, 1.0f} },
    { { 0.0f,  0.5f, 0.0f}, {0.0f, 0.0f, 1.0f}, {0.5f, 1.0f}, {0.0f, 0.0f, 1.0f, 1.0f} }
};

auto vb = Voltra::VertexBuffer::Create((float*)vertices, sizeof(vertices));
vb->SetLayout({
    { Voltra::ShaderDataType::Float3, "a_Position" },
    { Voltra::ShaderDataType::Float3, "a_Normal" },
    { Voltra::ShaderDataType::Float2, "a_TexCoord" },
    { Voltra::ShaderDataType::Float4, "a_Color" }
});
```

## 🧪 Testing

The renderer system includes comprehensive unit tests in `tests/BufferTest.cpp`.

**Test Coverage**:
- ✅ `ShaderDataType` size calculations
- ✅ `BufferElement` component counts
- ✅ `BufferLayout` stride and offset calculations
- ✅ Empty layout handling

**Running Tests**:
```bash
cd build
ctest --output-on-failure

# Or run specific renderer tests
./VoltraTests --gtest_filter=BufferLayout.*
```

## 🎯 Design Principles

### 1. API Abstraction

The abstract base classes (`VertexBuffer`, `IndexBuffer`) ensure that game code never directly calls OpenGL functions:

```cpp
// ✅ GOOD: API-agnostic
auto buffer = VertexBuffer::Create(data, size);
buffer->Bind();

// ❌ BAD: Direct OpenGL calls in game code
GLuint vbo;
glGenBuffers(1, &vbo);
glBindBuffer(GL_ARRAY_BUFFER, vbo);
```

### 2. Factory Pattern

Buffers are created through static factory methods that return the appropriate implementation:

```cpp
// Factory automatically selects the right implementation
std::unique_ptr<VertexBuffer> VertexBuffer::Create(float* vertices, uint32_t size) {
    return std::make_unique<OpenGLVertexBuffer>(vertices, size);
}

// In the future, this could be:
// if (RendererAPI::GetAPI() == RendererAPI::OpenGL)
//     return std::make_unique<OpenGLVertexBuffer>(vertices, size);
// else if (RendererAPI::GetAPI() == RendererAPI::Vulkan)
//     return std::make_unique<VulkanVertexBuffer>(vertices, size);
```

### 3. RAII (Resource Acquisition Is Initialization)

All resources are automatically managed:

```cpp
{
    auto vb = VertexBuffer::Create(vertices, sizeof(vertices));
    vb->Bind();
    // Use buffer...
} // Buffer is automatically destroyed and GPU memory freed
```

### 4. Modern C++20

The renderer leverages C++20 features:

```cpp
// Smart pointers for automatic memory management
std::unique_ptr<VertexBuffer> vb = VertexBuffer::Create(...);

// Range-based loops
for (const auto& element : layout) {
    // Process element
}

// Virtual destructors for proper cleanup
virtual ~VertexBuffer() = default;
```

## 🔮 Future Roadmap

The renderer system is designed to grow. Planned additions include:

- **Vertex Array Objects (VAO)**: High-level abstraction for vertex attribute configuration
- **Shader System**: Compile, link, and manage shaders
- **Texture System**: 2D/3D texture loading and management
- **Framebuffers**: Render-to-texture capabilities
- **Uniform Buffers**: Efficient uniform data management
- **Multi-API Support**: Vulkan, DirectX 12, Metal backends

## 📚 Implementation Details

### OpenGL Implementation

The current implementation uses **OpenGL 4.6 Core Profile** with DSA (Direct State Access) where possible:

**OpenGLVertexBuffer**:
```cpp
class OpenGLVertexBuffer : public VertexBuffer {
public:
    OpenGLVertexBuffer(float* vertices, uint32_t size) {
        glCreateBuffers(1, &m_RendererID);  // DSA function
        glBindBuffer(GL_ARRAY_BUFFER, m_RendererID);
        glBufferData(GL_ARRAY_BUFFER, size, vertices, GL_STATIC_DRAW);
    }
    
    virtual ~OpenGLVertexBuffer() {
        glDeleteBuffers(1, &m_RendererID);
    }
    
    // ... Bind/Unbind implementation
};
```

**OpenGLIndexBuffer**:
```cpp
class OpenGLIndexBuffer : public IndexBuffer {
public:
    OpenGLIndexBuffer(uint32_t* indices, uint32_t count) : m_Count(count) {
        glCreateBuffers(1, &m_RendererID);
        glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, m_RendererID);
        glBufferData(GL_ELEMENT_ARRAY_BUFFER, count * sizeof(uint32_t), 
                     indices, GL_STATIC_DRAW);
    }
    
    virtual ~OpenGLIndexBuffer() {
        glDeleteBuffers(1, &m_RendererID);
    }
    
    virtual uint32_t GetCount() const override { return m_Count; }
};
```

## 🛠️ Best Practices

### 1. Always Set Buffer Layout

```cpp
// ❌ BAD: No layout set
auto vb = VertexBuffer::Create(vertices, sizeof(vertices));
vb->Bind();  // Vertex attributes not configured!

// ✅ GOOD: Layout properly configured
auto vb = VertexBuffer::Create(vertices, sizeof(vertices));
vb->SetLayout({ { ShaderDataType::Float3, "a_Position" } });
vb->Bind();
```

### 2. Use Indexed Drawing When Possible

```cpp
// ❌ BAD: Duplicate vertices (wastes memory)
float vertices[] = {
    -0.5f, -0.5f, 0.0f,
     0.5f, -0.5f, 0.0f,
     0.5f,  0.5f, 0.0f,
     
     0.5f,  0.5f, 0.0f,
    -0.5f,  0.5f, 0.0f,
    -0.5f, -0.5f, 0.0f
};

// ✅ GOOD: Use indices
float vertices[] = {
    -0.5f, -0.5f, 0.0f,  // 0
     0.5f, -0.5f, 0.0f,  // 1
     0.5f,  0.5f, 0.0f,  // 2
    -0.5f,  0.5f, 0.0f   // 3
};
uint32_t indices[] = { 0, 1, 2, 2, 3, 0 };
```

### 3. Unbind After Use

```cpp
// Good practice: Unbind to prevent accidental modifications
vb->Bind();
// ... render ...
vb->Unbind();
```

### 4. Use Smart Pointers

```cpp
// ✅ GOOD: Automatic memory management
auto vb = VertexBuffer::Create(vertices, sizeof(vertices));

// ❌ BAD: Manual memory management
VertexBuffer* vb = VertexBuffer::Create(vertices, sizeof(vertices)).release();
// ... easy to forget to delete!
```


### Vertex Array Objects (VAO)

The `VertexArray` class abstracts the OpenGL Vertex Array Object, tying together Vertex Buffers and Index Buffers into a single bindable state.

**Usage Example:**
```cpp
// Create VAO
auto vertexArray = Voltra::VertexArray::Create();

// Create and set up Vertex Buffer (as seen above)
auto vertexBuffer = Voltra::VertexBuffer::Create(vertices, size);
vertexBuffer->SetLayout(layout);

// Add VBO to VAO (Layout is automatically applied)
vertexArray->AddVertexBuffer(vertexBuffer);

// Set Index Buffer
auto indexBuffer = Voltra::IndexBuffer::Create(indices, count);
vertexArray->SetIndexBuffer(indexBuffer);

// Drawing
vertexArray->Bind();
glDrawElements(GL_TRIANGLES, vertexArray->GetIndexBuffer()->GetCount(), GL_UNSIGNED_INT, nullptr);
```

### Shader System

The `Shader` class handles loading, compilation, and linking of GLSL shaders. It also provides helper methods for uploading uniforms.

**Usage Example:**
```cpp
// Create shader from source code strings
std::string vertexSrc = R"(...)";
std::string fragSrc = R"(...)";
auto shader = std::make_shared<Voltra::Shader>(vertexSrc, fragSrc);

// Bind and upload uniforms
shader->Bind();
shader->UploadUniformFloat3("u_Color", { 1.0f, 0.0f, 0.0f });
shader->UploadUniformMat4("u_ViewProjection", vpMatrix);
```

### Texture System

The engine supports 2D textures providing loading from files and manual creation.

#### Texture2D
Handles individual texture resources.

```cpp
// Load from file
auto texture = std::make_shared<Voltra::Texture2D>("assets/textures/checkerboard.png");

// Bind to slot 0
texture->Bind(0);
```

#### TextureManager
A resource manager to load and retrieve textures efficiently, preventing duplicate loads.

```cpp
// Load a texture
auto texture = Voltra::TextureManager::LoadTexture("Container", "assets/textures/container.jpg");

// Retrieve it later
auto cachedTexture = Voltra::TextureManager::GetTexture("Container");
```

---

For more information on the engine's architecture, see the [Architecture](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Architecture) page.
