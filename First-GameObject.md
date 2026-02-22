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

> **Tips:** Refer [[Input]] to better understand how input handling works.

---

## Adding a Sprite

Define pixel data and attach a `Sprite` component:

```cpp
#include "WolfEngine/WolfEngine.hpp"

constexpr uint8_t MySprite[] = { // 4x4
    0, 1, 1, 0,
    1, 2, 2, 1,
    1, 2, 2, 1,
    0, 1, 1, 0,
};

class MyObject : public GameObject {
public:
    Sprite sprite = Sprite(this, MySprite, 4, PALETTE_WARM, LAYER_PLAYER);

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

> **Tips:** Refer [[Sprite]] to better understand how does sprites work.

---

## Following with the Camera

Call `setTarget()` in `Start()` to make the camera follow your object:

```cpp
void Start() override {
    transform.position = { 64, 64 };
    MainCamera().setTarget(this);
}
```

> **Tips:** Refer [[Camera]] to better understand how camera works.

---

## Destroying an Object

From inside the object:

```cpp
void Update() override {
    if (transform.position.y < 0)
        destroyGameObject();
}
```

From outside:

```cpp
GameObject::DestroyGameObject(myObject);
```

> ❌ Never use `delete` directly — always use the destroy functions.

---

## Full Example — A Moving Player

```cpp
#include "WolfEngine/WolfEngine.hpp"

constexpr uint8_t PlayerSprite[] = { // 8x8
    0, 0, 1, 1, 1, 1, 0, 0,
    0, 1, 2, 2, 2, 2, 1, 0,
    0, 1, 2, 3, 3, 2, 1, 0,
    1, 2, 3, 2, 2, 3, 2, 1,
    1, 2, 3, 2, 2, 3, 2, 1,
    0, 1, 2, 3, 3, 2, 1, 0,
    0, 1, 2, 2, 2, 2, 1, 0,
    0, 0, 1, 1, 1, 1, 0, 0,
};

class Player : public GameObject {
public:
    Sprite sprite = Sprite(this, PlayerSprite, 8, PALETTE_GRAYSCALE, LAYER_PLAYER);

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

- [[Sprite]] — pixel data, palettes, rotation, multiple sprites
- [[GameObject]] — full lifecycle and destroy reference
- [[Camera]] — zoom, smooth follow, coordinate conversion
- [[Input]] — all button and joystick methods
- [[UI Manager]] — Fix that white noise below your screen