# Input Settings

All input configuration lives in `WolfEngine/Settings/WE_InputSettings.hpp`. Edit this file to match your hardware wiring before building. See [[Input]] for how to read buttons and joystick in game code.

---

## The INPUT Struct

All button pins, joystick calibration, and timing live here. Edit the values in the `INPUT` instance at the bottom of the settings file:

```cpp
constexpr InputSettings INPUT = {
    .gpioPins        = {  27,  -1,  -1,  -1,  -1,  -1,  -1 },  // A   B    C    D    E    F    K
    .expanderPins    = {  -1,  -1,  -1,  -1,  -1,  -1,  -1 },  // A   B    C    D    E    F    K

    .joyXMin         = 0,
    .joyXMax         = 4095,
    .joyXCenter      = 2048,

    .joyYMin         = 0,
    .joyYMax         = 4095,
    .joyYCenter      = 2048,

    .joyDeadzone     = 0.1f,
    .activeLow       = true,
    .debounceMs      = 20,
    .pollIntervalMs  = 10,
};
```

---

## Direct GPIO Buttons

Assign ESP32 GPIO numbers in `gpioPins` in order `{ A, B, C, D, E, F, K }`. Set to `-1` if a button is unused or routed through the PCF8574 expander instead.

```cpp
.gpioPins = { 27, -1, -1, -1, -1, -1, -1 },  // A   B   C   D   E   F   K
```

> **Info:** WolfEngine has no predefined roles for buttons — `A` through `F` and `K` are just labels. Their meaning in your game is entirely up to you.

> **Recommended GPIO pins for buttons:** 4, 5, 13, 14, 18, 19, 21, 22, 23, 25, 26, 27 — these are input/output capable with no major caveats.

---

## Analog Joystick

Joystick axes must be connected directly to ESP32 ADC-capable pins. The PCF8574 expander is digital only and cannot read analog signals.

### Channel Assignment

The ADC channel `#define`s must stay as preprocessor macros since they are passed directly to ESP-IDF ADC functions:

```cpp
#define INPUT_JOY_X_ADC_CH  ADC1_CHANNEL_0
#define INPUT_JOY_Y_ADC_CH  ADC1_CHANNEL_1
```

**GPIO to ADC1 channel mapping:**

| GPIO | ADC1 Channel |
|------|-------------|
| 36 | `ADC1_CHANNEL_0` |
| 37 | `ADC1_CHANNEL_1` |
| 38 | `ADC1_CHANNEL_2` |
| 39 | `ADC1_CHANNEL_3` |
| 32 | `ADC1_CHANNEL_4` |
| 33 | `ADC1_CHANNEL_5` |
| 34 | `ADC1_CHANNEL_6` |
| 35 | `ADC1_CHANNEL_7` |

> **Note:** Avoid ADC2 pins (0, 2, 4, 12–15, 25–27) — ADC2 is unavailable while Wi-Fi is active.

### Calibration

Set min, max, and center to match your physical joystick. Read raw ADC values with the stick at each extreme and at rest, then paste them here:

```cpp
.joyXMin    = 0,
.joyXMax    = 4095,
.joyXCenter = 2048,

.joyYMin    = 0,
.joyYMax    = 4095,
.joyYCenter = 2048,
```

### Dead Zone

Inputs within this normalized fraction of center are returned as `0.0`. Increase if the stick drifts when untouched:

```cpp
.joyDeadzone = 0.1f,
```

---

## PCF8574 I/O Expander

The expander address `#define` must stay as a preprocessor macro since it drives conditional compilation of the expander driver:

```cpp
#define INPUT_PCF8574_ADDR  0x20  // set to -1 to disable
```

The address is determined by the A0/A1/A2 pins on the chip:

| A2 | A1 | A0 | Address |
|----|----|----|---------|
| 0 | 0 | 0 | `0x20` (default) |
| 0 | 0 | 1 | `0x21` |
| 0 | 1 | 0 | `0x22` |
| 0 | 1 | 1 | `0x23` |
| 1 | 0 | 0 | `0x24` |
| 1 | 0 | 1 | `0x25` |
| 1 | 1 | 0 | `0x26` |
| 1 | 1 | 1 | `0x27` |

**Expander pin assignments** — map each button to the PCF8574 pin it is wired to (P0–P7). Set to `-1` if not connected through the expander:

```cpp
.expanderPins = { -1, -1, -1, -1, -1, -1, -1 },  // A   B   C   D   E   F   K
```

> **Note:** If a button has both a GPIO pin and an expander pin assigned, GPIO takes priority.

---

## Electrical Settings

```cpp
.activeLow = true,
```

`true` — button connects pin to GND when pressed (most common). ESP32 internal pull-up is used for GPIO pins. PCF8574 pins are driven HIGH to enable quasi-bidirectional input mode.

`false` — button connects pin to VCC when pressed. Requires an external pull-down resistor on each pin.

---

## Polling & Debounce

```cpp
.pollIntervalMs = 10,   // Poll frequency in ms (10ms = 100Hz)
.debounceMs     = 20,   // Debounce window in ms
```

Increase `debounceMs` if phantom presses appear. Decrease it if fast inputs feel missed. Typical range is 10–50 ms.
