# Render Layers

Render layers control the draw order of sprites. Layers are drawn in ascending order — layer 0 is drawn first (bottom), the highest layer is drawn last (top). See [[Renderer]] for how layers fit into the rendering pipeline.

---

## Default Layers

```cpp
enum RenderLayer {
    LAYER_BACKGROUND = 0,  // static backdrop, sky, floor tiles
    LAYER_WORLD      = 1,  // platforms, terrain, world objects
    LAYER_ENTITIES   = 2,  // enemies, NPCs, items
    LAYER_PLAYER     = 3,  // player sprite — always above enemies
    LAYER_FX         = 4,  // particles, explosions, effects
    LAYER_UI         = 5,  // in-game overlays, menus
    RENDER_POOL_LAYERS     // always last — do not remove
};
```

---

## Usage

Pass a layer when creating a sprite:

```cpp
SpriteRenderer sr = SpriteRenderer(this, &playerSprite, PALETTE_WARM, LAYER_PLAYER);
```

See [[Sprite Renderer]] for more details.

---

## Customizing Layers

You can rename, add, or remove layers freely to match your game. The only rule is `RENDER_POOL_LAYERS` must always be the last entry — it is used internally by the renderer to know how many layers to manage and will automatically equal the layer count.

```cpp
enum RenderLayer {
    LAYER_BACKGROUND = 0,
    LAYER_PLAYER     = 1,
    RENDER_POOL_LAYERS  // always last
};
```

---

## Memory

Each layer costs `MAX_GAME_OBJECTS * 4` bytes of RAM. With 6 layers and 64 max objects that is `6 * 64 * 4 = 1536 bytes`. Remove unused layers if RAM is tight.
