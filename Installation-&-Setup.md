
WolfEngine runs on ESP32 with a ST7735 TFT display, built with PlatformIO and the ESP-IDF framework.

---

## Requirements

| Tool | Recommended |
|------|---------|
| IDE | VS Code |
| Build system | PlatformIO |
| Framework | ESP-IDF |
| Board | ESP32 |
| Display | ST7735 TFT 128x160 |

---

## Project Structure

```
src/
├── main.cpp
└── WolfEngine/
    ├── WolfEngine.hpp
    ├── Core/
    ├── Graphics/
    └── Settings/
```

---

## Your First Project

Every WolfEngine project follows the same three-step structure in `main.cpp`:

```cpp
#include "WolfEngine/WolfEngine.hpp"

// 1. Define your game objects and UI here
class MyGame : public GameObject {
public:
    void Start() override {
        // called once when the engine starts
    }

    void Update() override {
        // called every frame
    }
};

extern "C" void app_main() {
    WolfEngine& engine = WolfEngine::getInstance();

    // 2. Register your objects and UI before starting
    GameObject::Create<MyGame>();

    // 3. Start the engine — this call never returns
    engine.Run();
}
```

The engine handles the game loop, rendering, input polling, and display flushing automatically once `Run()` is called.

---

## Next Steps

- [[Engine-Settings]] — configure pins, screen dimensions, and layers
- [[First-GameObject]] — learn how game objects work