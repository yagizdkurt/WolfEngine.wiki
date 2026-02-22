<html>
<body>
<!--StartFragment--><html><head></head><body><h1>WolfEngine</h1>
<p>A lightweight 2D game engine built for ESP32 with ST7735 TFT displays. Written in C++, designed for embedded hardware with limited RAM and no operating system.</p>
<hr>
<h2>Features</h2>
<ul>
<li><strong>Sprite rendering</strong> with palette-based RGB565 color system</li>
<li><strong>Layer-based draw order</strong> for game objects</li>
<li><strong>UI system</strong> with text labels, anchored positioning, and dirty-flag rendering</li>
<li><strong>Camera system</strong> with target tracking</li>
<li><strong>Input manager</strong> for button handling</li>
<li><strong>5 built-in color palettes</strong> — Grayscale, Warm, Cool, GameBoy, Sunset</li>
<li><strong>Static memory model</strong> — no heap allocation at runtime</li>
<li><strong>SPI display driver</strong> with byte-swap and partial flush optimization</li>
</ul>
<hr>
<h2>Hardware</h2>

Component | Details
-- | --
MCU | ESP32
Display | ST7735 TFT 128x160
Interface | SPI
Color depth | RGB565 (16-bit)


<hr>
<h2>License</h2>
<p>MIT License — free to use, modify, and distribute including commercially.<br>
Credit is required — keep the copyright notice in your source or documentation.</p>
<hr>
<h2>Wiki Pages</h2>
<ul>
<li><a href="https://claude.ai/chat/Getting-Started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/Renderer">Renderer</a></li>
<li><a href="https://claude.ai/chat/Sprite-System">Sprite System</a></li>
<li><a href="https://claude.ai/chat/Palette-System">Palette System</a></li>
<li><a href="https://claude.ai/chat/UI-System">UI System</a></li>
<li><a href="https://claude.ai/chat/Camera">Camera</a></li>
<li><a href="https://claude.ai/chat/Input">Input</a></li>
<li><a href="https://claude.ai/chat/Pin-Definitions">Pin Definitions</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># WolfEngine

A lightweight 2D game engine built for ESP32 with ST7735 TFT displays. Written in C++, designed for embedded hardware with limited RAM and no operating system.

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

## Hardware

| Component | Details |
|-----------|---------|
| MCU | ESP32 |
| Display | ST7735 TFT 128x160 |
| Interface | SPI |
| Color depth | RGB565 (16-bit) |

---

## Quick Start

**1. Define your GameObject:**
```cpp
#include "WolfEngine/WolfEngine.hpp"
#include "WolfEngine/Graphics/ColorPalettes/WE_Palettes.hpp"

constexpr uint8_t PlayerSprite[] = {
    0, 1, 1, 0,
    1, 2, 2, 1,
    1, 2, 2, 1,
    0, 1, 1, 0,
};

class Player : public GameObject {
public:
    Sprite playerSprite = Sprite(this, PlayerSprite, 4, PALETTE_WARM, LAYER_PLAYER);

    void Start() override {
        MainCamera().setTarget(this);
    }

    void Update() override {
        if (Input().getButtonDown(Button::A))
            transform.position.x += 1;
    }
};
```

**2. Set up UI (optional):**
```cpp
static const UITransform  hpTransform = { 4, 4, true };   // anchor=true → UI region
static UILabelState       hpState     = { "HP: 100", GS_White, PALETTE_GRAYSCALE };
static UILabel            hpLabel(&hpTransform, &hpState);
static BaseUIElement*     uiElements[] = { &hpLabel };
```

**3. Run the engine:**
```cpp
void app_main() {
    WolfEngine& engine = WolfEngine::getInstance();
    engine.ui.setElements(uiElements, 1);

    Player* player = GameObject::Create<Player>();

    engine.Run();
}
```

---

## Screen Layout

```
┌────────────────┐  ← y = 0
│                │
│   Game Region  │  128 x 128 px
│                │
├────────────────┤  ← y = 128 (RENDER_UI_START_ROW)
│   UI Region    │  128 x 32 px
└────────────────┘  ← y = 160
```

UI elements declared with `anchor = true` use Y coordinates relative to the UI region start. For example `y = 4` with anchor draws at screen pixel `132`.

---

## Palette System

Sprites and UI elements use indexed color — each pixel stores a palette index (0–31) rather than a raw color value. Index `0` is always transparent.

```cpp
// Sprite pixel data uses palette indices
constexpr uint8_t MySprite[] = {
    0,  0,  0,  0,
    0,  8,  8,  0,   // 8 = WM_PureRed from PALETTE_WARM
    0,  8,  8,  0,
    0,  0,  0,  0,
};
```

**Built-in palettes:**

| Palette | Enum Prefix | Description |
|---------|-------------|-------------|
| `PALETTE_GRAYSCALE` | `GS_` | 31 shades from black to white |
| `PALETTE_WARM` | `WM_` | Reds, oranges, yellows, earth tones |
| `PALETTE_COOL` | `CL_` | Blues, greens, teals |
| `PALETTE_GAMEBOY` | `GB_` | DMG Game Boy green shades |
| `PALETTE_SUNSET` | `SS_` | Purples, magentas, warm pinks |

---

## License

MIT License — free to use, modify, and distribute including commercially.  
Credit is required — keep the copyright notice in your source or documentation.

---

## Wiki Pages

- [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started)
- [[Renderer](https://claude.ai/chat/Renderer)](Renderer)
- [[Sprite System](https://claude.ai/chat/Sprite-System)](Sprite-System)
- [[Palette System](https://claude.ai/chat/Palette-System)](Palette-System)
- [[UI System](https://claude.ai/chat/UI-System)](UI-System)
- [[Camera](https://claude.ai/chat/Camera)](Camera)
- [[Input](https://claude.ai/chat/Input)](Input)
- [[Pin Definitions](https://claude.ai/chat/Pin-Definitions)](Pin-Definitions)