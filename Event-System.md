# ⚡ Event System

The **Voltra Engine** uses a robust, blocking event system to handle application lifecycle events, user input (keyboard/mouse), and window management. This system allows different parts of the engine to communicate efficiently without tight coupling.

## 🏗️ Architecture

The Event System is built around a few core components defined in `Voltra::Event`:

*   **`Event` Class**: The abstract base class for all events. It carries dynamic type information (`GetEventType`, `GetName`) and category flags.
*   **`EventDispatcher`**: A utility class used to safely dispatch events to specific handling functions based on their type.
*   **Categories**: Events are grouped into categories (e.g., `EventCategoryApplication`, `EventCategoryInput`) allowing for bitwise filtering.

### Blocking Implementation
Currently, events are handled immediately when they occur (blocking). When an event occurs (e.g., GLFW callback), it is created and dispatched efficiently through the application layers.

## 📝 Event Types

Events are classified into several types and categories.

### Application Events
*   **`WindowResizeEvent`**: Triggered when the window size changes. Contains new width and height.
*   **`WindowCloseEvent`**: Triggered when the window close request is received.
*   **`AppTickEvent`**, **`AppUpdateEvent`**, **`AppRenderEvent`**: Lifecycle events for the application loop.

### Input Events
All input events fall under `EventCategoryInput` and are further specialized:

#### Keyboard (`EventCategoryKeyboard`)
*   **`KeyPressedEvent`**: Key is pressed. Contains `KeyCode` and `RepeatCount`.
*   **`KeyReleasedEvent`**: Key is released.
*   **`KeyTypedEvent`**: Character input (useful for text fields).

#### Mouse (`EventCategoryMouse`)
*   **`MouseButtonPressedEvent`**: Mouse button clicked.
*   **`MouseButtonReleasedEvent`**: Mouse button released.
*   **`MouseMovedEvent`**: Cursor movement. Contains X/Y coordinates.
*   **`MouseScrolledEvent`**: Scroll wheel action. Contains X/Y offsets.

## 🎮 Input Polling
  
  For real-time input checks (e.g., character movement, continuous actions), it is often better to poll the input state rather than waiting for events.
  
  The `Input` class provides a static API for this:
  
  ```cpp
  #include "Voltra/Core/Input.hpp"
  
  void OnUpdate(Timestep ts) {
      if (Voltra::Input::IsKeyPressed(VOLTRA_KEY_W)) {
          // Move forward
      }
  
      if (Voltra::Input::IsMouseButtonPressed(VOLTRA_MOUSE_BUTTON_LEFT)) {
          // Fire weapon
      }
      
      auto [x, y] = Voltra::Input::GetMousePosition();
  }
  ```
  
  ## 💻 Usage Example

Here is how to handle events using the `EventDispatcher` in your application layer or layers.

```cpp
#include "Voltra/Events/Event.hpp"
#include "Voltra/Events/ApplicationEvent.hpp"
#include "Voltra/Events/KeyEvent.hpp"

class ExampleLayer {
public:
    void OnEvent(Voltra::Event& e) {
        Voltra::EventDispatcher dispatcher(e);

        // Dispatch specific events to handler functions
        dispatcher.Dispatch<Voltra::WindowResizeEvent>(BIND_EVENT_FN(OnWindowResize));
        dispatcher.Dispatch<Voltra::KeyPressedEvent>(BIND_EVENT_FN(OnKeyPressed));
        
        // You can also check categories directly
        if (e.IsInCategory(Voltra::EventCategoryInput)) {
            VOLTRA_TRACE("Input event received: {0}", e.ToString());
        }
    }

private:
    bool OnWindowResize(Voltra::WindowResizeEvent& e) {
        VOLTRA_INFO("Window resized: {0}, {1}", e.GetWidth(), e.GetHeight());
        return true; // Mark event as handled
    }

    bool OnKeyPressed(Voltra::KeyPressedEvent& e) {
        if (e.GetKeyCode() == VOLTRA_KEY_ESCAPE) {
            VOLTRA_INFO("Escape key pressed!");
        }
        return false; // Let other layers handle it too if needed
    }
};
```

## 🔍 Internal API

### Event Categories (Bitfield)
```cpp
enum EventCategory {
    None = 0,
    EventCategoryApplication    = BIT(0),
    EventCategoryInput          = BIT(1),
    EventCategoryKeyboard       = BIT(2),
    EventCategoryMouse          = BIT(3),
    EventCategoryMouseButton    = BIT(4)
};
```

### Event Dispatcher Details
The dispatcher checks if the event matches the template type `T` and calls the provided function `F` if it does.

```cpp
template<typename T, typename F>
bool Dispatch(const F& func) {
    if (m_Event.GetEventType() == T::GetStaticType()) {
        m_Event.Handled |= func(static_cast<T&>(m_Event));
        return true;
    }
    return false;
}
```
