# Sprite Component

The Sprite component makes a [[Game Objects|GameObject]] visible on screen. It holds a pointer to pixel data and a palette — both stored as `constexpr` arrays in flash — and registers itself with the [[Renderer]] automatically on creation.

---

## Creating The Sprite

First create an image as an array somewhere. This doesnt need to be in anywhere, you can even declare it in seperate sprites files. Then include it if needed.

```cpp
constexpr uint8_t PlayerPixels[] = { // 4x4
    0, 1, 1, 0,
    1, 2, 2, 1,
    1, 2, 2, 1,
    0, 1, 1, 0,
};
```

Then use that image to create the sprite with constructor below.

```cpp
Sprite(owner, pixels, size, palette, layer)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `owner` | `GameObject*` | The owning object — always pass `this` |
| `pixels` | `const uint8_t*` | Pixel index array in flash — must be `size * size` bytes |
| `size` | `int` | Sprite width and height in pixels — must be square |
| `palette` | `const uint16_t*` | 32-entry RGB565 palette array in flash |
| `layer` | `int` | Render layer — defaults to `0` if omitted |

**Valid sizes:** 4, 8, 16, 32, 64. Passing a size that does not match the actual pixel array length will result in incorrect rendering.

---

## Adding a Sprite

Declare a `Sprite` as a public member of your GameObject. Pass `this` as the owner so the sprite can read the object's position each frame.

```cpp
#include "WolfEngine/ComponentSystem/Components/WE_Comp_Sprite.hpp"
#include "WolfEngine/Graphics/ColorPalettes/WE_Palettes.hpp"

class Player : public GameObject {
public:
    Sprite sprite = Sprite(this, PlayerPixels, 4, PALETTE_WARM, LAYER_PLAYER);
};
```

The sprite registers with the renderer on construction and unregisters on destruction — you never manage this manually.

---


## Pixel Data Format

Pixel arrays are `constexpr uint8_t`, row-major, left to right, top to bottom. Each byte is a palette index (0–31). Index 0 is always transparent.

```cpp
// 0 = transparent, 1 = outline, 2 = fill, 3 = highlight
constexpr uint8_t CoinSprite[] = { // 8x8
    // 0 0 1 1 1 1 0 0
       0,0,1,1,1,1,0,0,
    // 0 1 2 3 3 2 1 0
       0,1,2,3,3,2,1,0,
    // 0 1 3 2 2 3 1 0
       0,1,3,2,2,3,1,0,
    // 0 1 2 3 3 2 1 0
       0,1,2,3,3,2,1,0,
    // 0 1 3 2 2 3 1 0
       0,1,3,2,2,3,1,0,
    // 0 1 2 3 3 2 1 0
       0,1,2,3,3,2,1,0,
    // 0 1 2 2 2 2 1 0
       0,1,2,2,2,2,1,0,
    // 0 0 1 1 1 1 0 0
       0,0,1,1,1,1,0,0,
};
```

Keeping a comment map above each row makes sprite data human readable and easy to edit.

> ✅ Define pixel arrays as `constexpr` so they live in flash, not RAM.

---

## Palette Swapping

Swap the active palette at runtime with `setPalette()`. The new palette takes effect immediately on the next frame — no copying, just a pointer swap.

```cpp
// Normal state
sprite.setPalette(PALETTE_WARM);

// Hit flash — swap for one frame
sprite.setPalette(PALETTE_SUNSET);
```

See [[Palette]] for common palette swap patterns like damage flash, color variants, and day/night cycles.

---

## Rotation

Sprites support four snap rotations. Rotation is applied per-pixel at draw time.

```cpp
sprite.setRotation(Rotation::R0);    // default — no rotation
sprite.setRotation(Rotation::R90);   // 90° clockwise
sprite.setRotation(Rotation::R180);  // 180°
sprite.setRotation(Rotation::R270);  // 270° clockwise
```

---

## Visibility

Hide a sprite without destroying the GameObject:

```cpp
sprite.setVisible(false);  // hidden — skipped by renderer each frame
sprite.setVisible(true);   // visible again
```

---

## Swapping Pixel Data

To animate a sprite or change its appearance without recreating it, use `setPixels()` to swap the pixel data pointer at runtime:
```cpp
sprite.setPixels(CoinB);  // swap to frame B
sprite.setPixels(CoinA);  // swap back to frame A
```

This is the correct way to implement frame-based animation — it is just a pointer swap with no allocation or renderer registration changes.

```cpp
void Update() override {
    m_timer++;
    if (m_timer % 30 < 15)
        sprite.setPixels(CoinA);
    else
        sprite.setPixels(CoinB);
}
```

> **Note:** Never reassign a `Sprite` member with `= Sprite(...)` at runtime — this will cause double registration with the renderer and potential dangling pointers.

---

## Multiple Sprites

A GameObject cannot have multiple sprite components but it can have multiple sprites since sprite component is only holding a pointer. You can switch the pointer when you need and its allmost free at runtime. [[Animation]] system allready uses this to animate objects.

---

## Getters

```cpp
sprite.isVisible();    // bool
sprite.getRotation();  // Rotation
sprite.getLayer();     // int
sprite.getSize();      // int
```
