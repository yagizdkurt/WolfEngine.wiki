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

## Screen Layout

```
┌────────────────┐  ← y = 0
│                │
│   Game Region  │  128 x 128 px
│                │
├────────────────┤  ← y = 128 (RENDER_UI_START_ROW)  <----- Setup by user
│   UI Region    │  128 x 32 px
└────────────────┘  ← y = 160
```

UI elements declared with `anchor = true` use Y coordinates relative to the UI region start. For example `y = 4` with anchor draws at screen pixel `132`.

---

## License

MIT License — free to use, modify, and distribute including commercially.  
Credit is required — keep the copyright notice in your source or documentation.
