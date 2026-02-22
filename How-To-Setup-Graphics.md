# How To Setup Graphics

This page walks through everything you need to get graphics on screen — from defining pixel data to rendering a moving object with a palette.

---

## The Three Parts

Getting a sprite on screen requires three things working together:

| Part | Lives in | Purpose |
|------|----------|---------|
| Pixel data | Flash (`constexpr`) | Defines the shape using palette indices |
| Palette | Flash (`constexpr`) | Maps indices to RGB565 colors |
| Sprite component | GameObject | Connects pixel data + palette to the renderer |

---

## Step 1 — Choose a Palette

Pick one of the built-in palettes or create your own. Include the master palette header to get all five at once:

```cpp
#include "WolfEngine/Graphics/ColorPalettes/WE_Palettes.hpp"
```

Use the color enums to document what each index means in your sprite:

```cpp
// Mapping for PlayerPixels above:
// 1 = PL_GS_Shade5  (dark outline)
// 2 = PL_GS_MidGray (body)
// 3 = PL_GS_Shade25 (highlight)
```

See [[Palette]] for the full built-in palette reference.
> **note:** Every palette has all the real values and explanations in their file
> **Tip:** After you select your palette you can acutally see what colors are in the palette by writing as below.

```cpp
PL_GS_
```

---

## Step 2 — Define Pixel Data

Create a `constexpr uint8_t` array. Each value is a palette index (0–31). Index 0 is always transparent. Sprites must be square — valid sizes are 4, 8, 16, 32, 64.

```cpp
// 0 = transparent, 1 = dark, 2 = mid, 3 = light
constexpr uint8_t PlayerPixels[] = { // 8x8
    0, 0, 1, 1, 1, 1, 0, 0,
    0, 1, 2, 2, 2, 2, 1, 0,
    0, 1, 2, 3, 3, 2, 1, 0,
    1, 2, 3, 2, 2, 3, 2, 1,
    1, 2, 3, 2, 2, 3, 2, 1,
    0, 1, 2, 3, 3, 2, 1, 0,
    0, 1, 2, 2, 2, 2, 1, 0,
    0, 0, 1, 1, 1, 1, 0, 0,
};
```

> ✅ Keep pixel data in a separate header like `MyObject_Sprites.hpp` to keep your GameObject class clean.

> **Tip:** You can use palette enums or simple numbers. Althou palette enums are more readable, numbers keep the objects actual shape more visible.

> **Warning:** Dont forget to put constexpr before the array. Or you will bloat your ram.

---

## Step 3 — Attach a Sprite to a GameObject

Declare a `Sprite` as a public member. And construct it with the array you created. Look [[Sprite]] for constructor.

The sprite registers with the renderer automatically and draws at the GameObject's `transform.position` every frame.

```cpp
#include "WolfEngine/WolfEngine.hpp"
#include "WolfEngine/Graphics/ColorPalettes/WE_Palettes.hpp"
#include "PlayerSprites.hpp"

class Player : public GameObject {
public:
    Sprite sprite = Sprite(this, PlayerPixels, 8, PALETTE_GRAYSCALE, LAYER_PLAYER);

    void Start() override {
        transform.position = { 64, 64 };
        MainCamera().setTarget(this);
    }

    void Update() override {
        if (Input().getButton(Button::A)) transform.position.x += 1;
        if (Input().getButton(Button::B)) transform.position.x -= 1;
    }
};
```

---

## Layers

Layers control draw order. Lower layers are drawn first — higher layers appear on top. Assign the layer at sprite construction time:

```cpp
Sprite background = Sprite(this, BgPixels,     16, PALETTE_COOL,      LAYER_BACKGROUND);
Sprite enemy      = Sprite(this, EnemyPixels,   8, PALETTE_WARM,      LAYER_ENTITIES);
Sprite player     = Sprite(this, PlayerPixels,  8, PALETTE_GRAYSCALE, LAYER_PLAYER);
Sprite explosion  = Sprite(this, FxPixels,      8, PALETTE_SUNSET,    LAYER_FX);
```

See [[Render Layers]] to customize the layer list.

---

## Palette Swapping

Swap the palette at runtime for effects like damage flash or color variants:

```cpp
void Update() override {
    if (isHit) {
        sprite.setPalette(PALETTE_SUNSET);  // flash red/pink on hit
    } else {
        sprite.setPalette(PALETTE_GRAYSCALE);  // normal
    }
}
```

---

## Rotation

Rotate a sprite in 90° increments:

```cpp
sprite.setRotation(Rotation::R90);   // face right
sprite.setRotation(Rotation::R270);  // face left
```

---

## Full Example — Animated Coin

```cpp
constexpr uint8_t CoinA[] = { // 4x4 frame A
    0, 1, 1, 0,
    1, 2, 2, 1,
    1, 2, 2, 1,
    0, 1, 1, 0,
};

constexpr uint8_t CoinB[] = { // 4x4 frame B (narrower)
    0, 1, 1, 0,
    0, 1, 1, 0,
    0, 1, 1, 0,
    0, 1, 1, 0,
};

class Coin : public GameObject {
public:
    Sprite sprite = Sprite(this, CoinA, 4, PALETTE_WARM, LAYER_ENTITIES);

    void Update() override {
        m_timer++;
        if (m_timer % 30 < 15)
            sprite.setPixels(CoinA);
        else
            sprite.setPixels(CoinB);
    }

private:
    int m_timer = 0;
};
```
