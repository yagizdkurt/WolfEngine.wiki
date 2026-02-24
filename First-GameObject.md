# Your First Game Object

This page walks you through creating your first moving, visible game object from scratch.

---

## The Basics

Every game entity in WolfEngine is a `GameObject`. You create one by inheriting from it and overriding `Start()` and `Update()`:

```cpp
#include "WolfEngine/WolfEngine.hpp"

class MyObject : public GameObject {
public:
    void Start() override {
        // called once when the object is created
        transform.position = { 64, 64 };
    }

    void Update() override {
        // called every frame
    }
};
```

Then create it in `app_main()` before `StartGame()`:

```cpp
Engine().StartEngine();
GameObject::Create<MyObject>();
Engine().StartGame();
```

That's it — the engine handles the rest.

> **Tip:** Refer to [[GameObject]] to better understand how Game Objects works.

> **Tip:** Refer to [[Engine]] to better understand Engine initalization.

---

## Adding Movement

Read input in `Update()` and move the transform:

```cpp
void Update() override {
    if (Input().getButton(Button::A)) transform.position.x += 1;
    if (Input().getButton(Button::B)) transform.position.x -= 1;
    if (Input().getButton(Button::C)) transform.position.y -= 1;
    if (Input().getButton(Button::D)) transform.position.y += 1;
}
```

Or use the joystick for analog movement:

```cpp
void Update() override {
    transform.position.x += Input().getAxis(JoyAxis::X) * 2.0f;
    transform.position.y += Input().getAxis(JoyAxis::Y) * 2.0f;
}
```

> **Tip:** Refer to [[Input]] to better understand how input handling works.

---

## Adding a Sprite

First define pixel data and create a `Sprite` asset in flash, then attach a `SpriteRenderer` component:

```cpp
#include "WolfEngine/WolfEngine.hpp"

constexpr uint8_t myPixels[4 * 4] = {
    0, 1, 1, 0,
    1, 2, 2, 1,
    1, 2, 2, 1,
    0, 1, 1, 0,
};
constexpr Sprite MY_SPRITE = Sprite::Create(myPixels);

class MyObject : public GameObject {
public:
    SpriteRenderer spriteRenderer = SpriteRenderer(this, &MY_SPRITE, PALETTE_WARM, LAYER_PLAYER);

    void Start() override {
        transform.position = { 64, 64 };
    }

    void Update() override {
        if (Input().getButton(Button::A)) transform.position.x += 1;
        if (Input().getButton(Button::B)) transform.position.x -= 1;
    }
};
```

The sprite draws at `transform.position` every frame automatically.

> **Tip:** Refer to [[Sprite Renderer]] to better understand how sprites work.

---

## Following with the Camera

Call `setTarget()` in `Start()` to make the camera follow your object:

```cpp
void Start() override {
    transform.position = { 64, 64 };
    MainCamera().setTarget(this);
}
```

> **Tip:** Refer to [[Camera]] to better understand how the camera works.

---

## Full Example — A Moving Player

```cpp
#include "WolfEngine/WolfEngine.hpp"

constexpr uint8_t playerPixels[8 * 8] = {
    0, 0, 1, 1, 1, 1, 0, 0,
    0, 1, 2, 2, 2, 2, 1, 0,
    0, 1, 2, 3, 3, 2, 1, 0,
    1, 2, 3, 2, 2, 3, 2, 1,
    1, 2, 3, 2, 2, 3, 2, 1,
    0, 1, 2, 3, 3, 2, 1, 0,
    0, 1, 2, 2, 2, 2, 1, 0,
    0, 0, 1, 1, 1, 1, 0, 0,
};
constexpr Sprite SPRITE_PLAYER = Sprite::Create(playerPixels);

class Player : public GameObject {
public:
    SpriteRenderer spriteRenderer = SpriteRenderer(this, &SPRITE_PLAYER, PALETTE_GRAYSCALE, LAYER_PLAYER);

    void Start() override {
        transform.position = { 64, 64 };
    }

    void Update() override {
        float speed = 2.0f;
        transform.position.x += Input().getAxis(JoyAxis::X) * speed;
        transform.position.y += Input().getAxis(JoyAxis::Y) * speed;
    }
};

extern "C" void app_main() {
    Engine().StartEngine();
    GameObject::Create<Player>();
    Engine().StartGame();
}
```

---

## What's Next

| | |
|---|---|
| ⏩ **[Engine Settings](Settings)** | Configure frame rate, background color, and UI region |
| 📌 **[Pin Setup](Pin-Definitions)** | Set up your GPIO and SPI wiring |
| 🛰️ **[About GameObjects](GameObject)** | Learn everything about GameObjects |
| 🎮 **[Inputs!](Input)** | How to get inputs from the controllers? |
| 🚗 **[Your First Game Object!](First-GameObject)** | Learn how to create and move objects |
| 🎨 **[How To Set Up Graphics?](How-To-Setup-Graphics)** | Get graphics on screen |
| 🔉  **[How to pew pew?](Audio)** | Make the buzzer go brr |

