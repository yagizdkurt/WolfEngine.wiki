# NEEDS UPDATE, PLEASE WAIT FOR WIKI UPDATE OR CHECK WE_Controller.hpp





WolfEngine's input system handles button polling and analog joystick reading with built-in software debouncing. It supports buttons wired directly to GPIO pins, buttons routed through a PCF8574 I2C expander, and an analog joystick via ADC — all configured from a single settings file.

---

## Accessing Input

Input is available anywhere in game code through the global `Input()` function:

```cpp
void Update() override {
    if (Input().getButtonDown(Button::A)) {
        // do something
    }
}
```

---

## Buttons

WolfEngine supports 7 buttons:

| Button | Enum |
|--------|------|
| A | `Button::A` |
| B | `Button::B` |
| C | `Button::C` |
| D | `Button::D` |
| E | `Button::E` |
| F | `Button::F` |
| K | `Button::K` |

Each button can be wired to a direct GPIO pin, a PCF8574 expander pin, or left unassigned — all configured in [Input Settings](Input-Settings).

> **Note:** Button labels does not mean anything in the engine. Its just a convention. Your controller may have ABXY or square circle etc like ps controller. This is only for engine conventions.

---

## Button Queries

### `getButton(Button btn)`
Returns `true` every frame the button is held down.

```cpp
if (Input().getButton(Button::B)) {
    player.accelerate();
}
```

### `getButtonDown(Button btn)`
Returns `true` only on the single frame the button is first pressed. Use this for one-shot actions.

```cpp
if (Input().getButtonDown(Button::A)) {
    player.jump();
}
```

### `getButtonUp(Button btn)`
Returns `true` only on the single frame the button is released.

```cpp
if (Input().getButtonUp(Button::A)) {
    player.stopCharging();
}
```

---

## Analog Joystick

The joystick returns a normalized float value per axis in the range **-1.0 to +1.0**. Values inside the dead zone return exactly **0.0** to prevent stick drift.

```cpp
float x = Input().getAxis(JoyAxis::X);
float y = Input().getAxis(JoyAxis::Y);
```

| Value | Meaning |
|-------|---------|
| `-1.0` | Full negative (left / down) |
| `0.0` | Center or inside dead zone |
| `+1.0` | Full positive (right / up) |

Dead zone size and axis calibration are configured in [Input Settings](Input-Settings).

---

## Debouncing

All buttons are automatically debounced in software. A button state change is only committed after the signal has remained stable for the duration defined by `INPUT_DEBOUNCE_MS` in [Input Settings](Input-Settings). This prevents noise and contact bounce from registering false presses.

---

## Configuration

All input routing and calibration is done in `WE_InputSettings.hpp`. See [Input Settings](Input-Settings) for the full reference.