
WolfEngine runs on ESP32 with a display, built with PlatformIO and the ESP-IDF framework. Althou you can code and use any display driver, ST7735 TFT 128x160 driver is the engine default.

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

Every WolfEngine project follows the same three-step structure:

1 - Define your gameobjects, systems, UI etc. -> check [[GameObject]]

2 - Initialize your engine.

3 - Register/Create your objects/systems.

4 - Start the game.

```cpp

#include "WolfEngine/WolfEngine.hpp"

extern "C" void app_main() {
    Engine().StartEngine(); // Engine creation

    // 2. Register your objects, systems, ui etc here -----
 
    Engine().StartGame(); // 3. Start the engine — this call never returns
}

```

The engine handles the game loop, rendering, input polling, and display flushing automatically once `StartGame()` is called.

---

## Next Steps

| | |
|---|---|
| ⚙️ **[Fast Tutorial](First-GameObject)** | For people who just want to rush B |
| ⏩ **[Engine Settings](Settings)** | Configure frame rate, background color, and UI region |
| 📌 **[Pin Setup](Pin-Definitions)** | Set up your GPIO and SPI wiring |
| 🛰️ **[About GameObjects](GameObject)** | Learn everything about GameObjects |
| 🎮 **[Inputs!](Input)** | How to get inputs from the controllers? |
| 🚗 **[Your First Game Object!](First-GameObject)** | Learn how to create and move objects |
| 🎨 **[How To Set Up Graphics?](How-To-Setup-Graphics)** | Get graphics on screen |
| 🔉  **[How to pew pew?](Audio)** | Make the buzzer go brr |
