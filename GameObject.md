# Game Objects

Game Objects are the center of WolfEngine. They are the characters, enemies, managers, map controllers, basically all that can interract with game elements. GameObjects provides a transform, a lifecycle with `Start()` and `Update()`, and a factory system for safe creation and destruction. Thus most of your real objects will be inheriting GameObject class. So its important to understand how to use GameObject system.

---

## Defining a GameObject

Like we said almost all of your managers/objects/enemies etc will be inheriting the gameobject. You can override `Start()` and `Update()` to implement your own systems inside the code.

Example of a player starting at 64,64 pixels, camera following and moving:

```cpp
#include "WolfEngine/WolfEngine.hpp"

class Player : public GameObject {
public:
    void Start() override {
        transform.position = { 64, 64 };
        MainCamera().setTarget(this);
    }

    void Update() override {
        if (Input().getButton(Button::A))
            transform.position.x += 1;
        if (Input().getButton(Button::B))
            transform.position.x -= 1;
    }
};

```

---

## Constructor And Deconstructor

You SHOULD NEVER add a constructor or deconstructor to your derived class. Construction and Deconstruction is spesifically handled by the engine for registry purposes. If you add your own constructor or deconstructor you can broke these systems. So if you need a constructor use Start() and if you ever need a deconstructor create a End() or similar function which handles quit states before calling destroy.

```cpp
// ✅ Correct
void EndThisObjectOrSmth(){
// Your deconstruction here
GameObject::DestroyGameObject(enemy);
}

// ❌ Wrong — registry still holds a dangling pointer
 ~Enemy(){
//stuff
}
```

---

## Creating a GameObject

Always use `GameObject::Create<T>()` to instantiate objects. **Never use `new` directly** — doing so bypasses the engine registry and the object will not receive `Update()` calls, `Start()` won't be called, and its lifetime won't be managed.

```cpp
// ✅ Correct
Player* player = GameObject::Create<Player>();

// ❌ Wrong — bypasses the engine entirely
Player* player = new Player();
```
---

## GameObject Registry

Since WolfEngine runs on embedded systems it doesnt have storage capacities that a pc have. Thus it needs to handle object storage diffrently. 
Mostly small ram ❌ small heap ❌. Thus there is a cap for gameobjects that you can spawn in. That cap can be increased to infinite but we suggest leaving it at 64 or 128. Its defined in WE_Settings.hpp [[Settings]]

Thus registry is finite and if you try to create more gameobjects than registry has slots for you will get a nullptr.

`Create<T>()` returns `nullptr` if the registry is full — always check the return value if your game is creating many objects. <---- Important.

So if at any time if your code spawns alot of gameobjects. Make sure you check if its pointer is actually exist. This is up to you since this is an embedded game engine and we are not using c# or python 😄 

---

## Lifecycle

### `Start()`
Called once by the engine immediately after the object is created. Use this for initialization that depends on other systems being ready — setting position, assigning camera target, etc.

```cpp
void Start() override {
    transform.position = { 32, 32 };
}
```

> Use `Start()` instead of a constructor for initialization. NEVER SET A CONSTRUCTOR FOR A GAMEOBJECT!!

### `Update()`
Called every frame by the engine for all active objects. Put your game logic here — movement, input handling, collision checks.

```cpp
void Update() override {
    transform.position.x += 1;  // move right every frame
}
```
---

## Adding Components

Components define what a GameObject does and how it looks. They are declared as public members and wire themselves up automatically — no registration calls needed from your side.

Example:

```cpp
class Player : public GameObject {
public:
    SpriteRenderer spriteRenderer = SpriteRenderer(this, &SPRITE_PLAYER, PALETTE_WARM, LAYER_PLAYER);
    Animator       animator       = Animator(&spriteRenderer, WALK_FRAMES, 4);
};
```

You can check built in components in the wiki.

---

## isActive

Set `isActive = false` to pause an object without destroying it. It will stop receiving `Update()` calls until re-enabled.

```cpp
enemy->isActive = false;  // pause during cutscene
enemy->isActive = true;   // resume after cutscene
```

---

## Destroying a GameObject

Always use the provided destroy functions. **Never call `delete` directly** — it leaves a dangling pointer in the engine registry.

**From outside the object:**
```cpp
// ✅ Correct
GameObject::DestroyGameObject(enemy);

// ❌ Wrong — registry still holds a dangling pointer
delete enemy;
```

**From within the object itself:**
```cpp
void Update() override {
    if (hitWall) destroyGameObject();  // ✅ safe self-destruction
}
```

