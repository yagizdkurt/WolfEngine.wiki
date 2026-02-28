A lightweight 2D game engine built for ESP32 with TFT displays. Written in C++, designed for embedded hardware with limited RAM and no operating system.

---

## Features

- **Sprite rendering** with palette-based RGB565 color system
- **Layer-based draw order** for game objects
- **UI system** with text labels, anchored positioning, and dirty-flag rendering
- **Camera system** with target tracking
- **Input manager** for button handling
- **5 built-in color palettes** — Grayscale, Warm, Cool, GameBoy, Sunset
- **Static memory model** — no heap allocation at runtime
- **SPI display driver** with byte-swap and partial flush optimization

---

## Quick Tour

| | |
|---|---|
| ❓  **[How To Install](Installation-&-Setup)** | Only check if you never coded before... Which is unlikely... |
| ⚙️ **[Fast Tutorial](First-GameObject)** | For people who just want to rush B |
| ⏩ **[Engine Settings](Settings)** | Configure frame rate, background color, and UI region |
| 📌 **[Pin Setup](Pin-Definitions)** | Set up your GPIO and SPI wiring |
| 🛰️ **[About GameObjects](GameObject)** | Learn everything about GameObjects |
| 🎮 **[Inputs!](Input)** | How to get inputs from the controllers? |
| 🚗 **[Your First Game Object!](First-GameObject)** | Learn how to create and move objects |
| 🎨 **[How To Set Up Graphics?](How-To-Setup-Graphics)** | Get graphics on screen |
| 🔉  **[How to pew pew?](Audio)** | Make the buzzer go brr |

---

## Engine Structure (1.3.1)

```
WolfEngine/
    ├── WolfEngine.hpp / .cpp                  — engine core, game loop
    ├── ComponentSystem/
    │   └── Components/
    │       ├── WE_Components.hpp              — includes all components
    │       ├── WE_BaseComp.hpp                — Component base struct with virtual tick()
    │       ├── WE_Comp_Transform.hpp          — transform component, built into every GameObject
    │       ├── WE_Comp_SpriteRenderer.hpp/.cpp — registers with renderer, draws sprite each frame
    │       └── WE_Comp_Animator.hpp/.cpp      — drives SpriteRenderer by cycling Animation frames
    ├── Drivers/
    │   ├── IODrivers/
    │   │   ├── WE_ExpanderDrivers.hpp         — ExpanderType enum, ExpanderSettings struct
    │   │   ├── WE_IExpander.hpp               — IExpander virtual interface (begin, pinRead)
    │   │   ├── WE_PCF8574.hpp                 — 8-bit I2C expander driver
    │   │   ├── WE_PCF8575.hpp                 — 16-bit I2C expander driver
    │   │   └── WE_MCP23017.hpp                — 16-bit register-based I2C expander driver
    │   └── RenderDrivers/                     — custom display driver implementations go here
    ├── GameObjectSystem/
    │   ├── WE_GameObject.hpp/.cpp             — base class for all game entities
    │   └── WE_GORegistry.hpp                  — fixed array registry of all active GameObjects
    ├── Graphics/
    │   ├── ColorPalettes/
    │   │   ├── WE_Palettes.hpp                — includes all palettes
    │   │   ├── WE_Palette_Cool.hpp            — cool palette (31 colors)
    │   │   ├── WE_Palette_Gameboy.hpp         — gameboy palette (31 colors)
    │   │   ├── WE_Palette_Grayscale.hpp       — grayscale palette (31 colors)
    │   │   ├── WE_Palette_Sunset.hpp          — sunset palette (31 colors)
    │   │   └── WE_Palette_Warm.hpp            — warm palette (31 colors)
    │   ├── RenderSystem/
    │   │   ├── DisplayDrivers/
    │   │   │   ├── WE_Display_Driver.hpp      — abstract display driver interface
    │   │   │   └── WE_Display_ST7735.hpp/.cpp — built-in ST7735 128x160 TFT driver over SPI
    │   │   ├── WE_Camera.hpp/.cpp             — follow target, zoom, world<->screen conversion
    │   │   └── WE_RenderCore.hpp/.cpp         — framebuffer, draw, flush cycle
    │   └── SpriteSystem/
    │       ├── WE_Sprite.hpp                  — Sprite struct with Create() factory, odd-size validation
    │       ├── WE_SpriteData.hpp              — sprite data helpers
    │       └── WE_SpriteRotation.hpp          — rotation index arithmetic (R0/R90/R180/R270)
    ├── InputSystem/
    │   ├── WE_Controller.hpp/.cpp             — single controller, owns button state and expander
    │   └── WE_InputManager.hpp/.cpp           — owns 4 controllers and shared ADC handle
    ├── Settings/
    │   ├── WE_Settings.hpp                    — ONLY file users edit, all constexpr instances
    │   ├── WE_InputSettings.hpp               — InputSettings, ControllerSettings structs
    │   ├── WE_PINDEFS.hpp                     — flat #define pin assignments
    │   ├── WE_RenderLayers.hpp                — render layer constants
    │   └── WE_RenderSettings.hpp              — RenderSettings, Region structs
    ├── Sound/                                 — sound manager, buzzer drivers, note system
    ├── UserInterface/
    │   ├── Fonts/
    │   │   └── WE_Font.hpp                    — font data for UI text rendering
    │   └── UIElements/
    │       ├── WE_UIElements.hpp              — includes all UI elements
    │       ├── WE_BaseUIElement.hpp/.cpp      — base class for all UI elements, dirty flag system
    │       ├── WE_UILabel.hpp/.cpp            — text label UI element
    │       ├── WE_UIShape.hpp/.cpp            — shape UI element
    │       └── WE_UIManager.hpp/.cpp          — manages UI region, dirty flag, flush
    └── Utilities/
        ├── WE_Debug.h                         — debug logging helpers
        ├── WE_EEPROM24LC512.hpp               — EEPROM driver over I2C
        ├── WE_I2C.hpp/.cpp                    — I2CManager static class, fully public
        ├── WE_Time.hpp/.cpp                   — WETime static utility, pause/resume, delta time
        ├── WE_Timer.hpp/.cpp                  — Timer convenience struct wrapping WETime
        └── WE_Vector2d.hpp                    — Vector2D struct
```
