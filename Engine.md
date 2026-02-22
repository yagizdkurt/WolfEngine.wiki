# WolfEngine

WolfEngine is the core class of the engine. It owns every major subsystem, drives the game loop, and exposes global accessor functions so you can reach any system from anywhere in game code without passing pointers around.

It is a singleton — there is always exactly one instance.

---

## Starting the Engine

Every WolfEngine project follows the same structure:

```cpp
#include "WolfEngine/WolfEngine.hpp"

extern "C" void app_main() {
    Engine().StartEngine();   // initializes all subsystems

    // Register UI elements here — after StartEngine, before StartGame
    UI().setElements(uiElements);

    // Create game objects here
    GameObject::Create<Player>();

    Engine().StartGame();     // starts the game loop — never returns
}
```

**`StartEngine()`** — initializes the display driver, renderer, camera, and input system. Must be called first before anything else.

**`StartGame()`** — starts the game loop. Calls `Update()` on all active GameObjects every frame, ticks the input system, and drives the renderer. This call never returns.

> **Note:** UI elements must be registered between `StartEngine()` and `StartGame()`. See [[UI Manager]] for details.

---

## Game Loop

Every frame WolfEngine:

1. Polls input via [[Input]]
2. Calls `Update()` on all active GameObjects via [[GameObject]]
3. Renders all sprite layers via the [[Renderer]]
4. Renders dirty UI elements via [[UI Manager]]
5. Flushes the framebuffer to the display over SPI
6. Sleeps for any remaining time to hit the target frame time

Frame timing is controlled by `TARGET_FRAME_TIME_US` in [[Settings]].

---

## Subsystems

| Member | Type | Access via |
|--------|------|-----------|
| `renderer` | `Renderer` | Internal — managed by engine |
| `m_Camera` | `Camera` | `MainCamera()` |
| `m_InputManager` | `Input Manager` | `Input()` |
| `m_UIManager` | `UI Manager` | `UI()` |

---

## Global Accessors

WolfEngine provides free functions so you can reach any subsystem from anywhere — inside GameObjects, UI callbacks, or helper classes — without needing a reference to the engine instance.

```cpp
Engine();       // WolfEngine instance
MainCamera();   // Camera
Input();        // InputManager
UI();           // UIManager
```

These are the recommended way to access engine systems in game code:

```cpp
void Update() override {
    if (Input().getButtonDown(Button::A))
        transform.position.x += 1;

    MainCamera().setTarget(this);

    UI();  // access UIManager
}
```
---

For other systems refer the wiki pages.