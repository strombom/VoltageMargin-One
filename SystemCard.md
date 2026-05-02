# VoltMargin One — System Card

## Product purpose

**VoltMargin One** is a USB-C powered battery-margin and small-cell characterization tool for IoT products.

It applies programmable current loads to a real battery, measures battery voltage sag and recovery, logs temperature, estimates usable capacity and energy, and validates whether a battery is suitable for an embedded-device load profile.

```text
Advertised load range:     1 µA to 1 A
Engineering headroom:      ~0.8 µA to ~1.2 A
Normal firmware limit:     1 A
Battery voltage range:     0–5.5 V
Instrument power:          USB-C 5 V
Battery role:              battery supplies load current only
```

---

# Core architecture

```text
USB-C 5 V
   │
   ├── input protection / current limit
   ├── XTPS7A2033-XC 3.3 V LDO
   ├── STM32G0B1RCT6 native-USB MCU
   ├── STM32 internal 12-bit DAC, scaled to 0–150 mV
   ├── MCP33151-10-E/MN external 14-bit SAR ADC
   ├── TMUX1204DQAR 4:1 analog mux
   ├── MCP1502T-33E/CHY 3.3 V ADC reference
   ├── OPA2333M/TR-class zero-drift op-amps
   ├── INA181A1IDBVR current-sense amplifiers
   ├── precision shunts
   ├── programmable current sinks
   ├── switched battery-voltage sense divider
   └── temperature inputs
```

Preferred measurement path:

```text
STM32 SPI/DMA → MCP33151-10-E/MN
ADC input     ← TMUX1204DQAR
mux inputs    ← R1 current, R2 current, R3 current, battery voltage
```

The STM32 internal ADC is used only for:

```text
temperature
board rails
MOSFET temperature
diagnostics
non-critical readings
```

Precision current and battery-voltage measurements use the external ADC.

---

# MCU

Use:

```text
MCU:        STM32G0B1RCT6
Package:    LQFP64
Core:       Cortex-M0+
Clock:      up to 64 MHz
Flash:      256 kB
RAM:        144 kB
USB:        native USB full-speed
DAC:        internal 12-bit DAC
ADC:        internal diagnostic ADC
```

The STM32G0B1RCT6 handles:

```text
USB binary protocol
DAC setpoint updates
range selection and interlocks
timer-scheduled pulse edges
mux control
ADC conversion scheduling
SPI DMA capture
ring buffering
calibration
temperature logging
fault handling
watchdog-controlled load disable
```

The MCU does **not** need precision ADC performance. Measurement credibility comes from:

```text
MCP33151 external ADC
MCP1502 reference
precision shunts
external gain stages
calibration
layout
```

---

# Power rails

## 5V_SYS

```text
Source:      USB-C VBUS after protection
Used by:     LDO inputs, MCP1502 reference input, optional fan/accessories
```

Required front-end parts:

```text
USB-C connector
CC sink configuration
VBUS TVS
USB D+/D− ESD protection
fuse or current-limited power switch
bulk input capacitance
```

The battery under test does **not** power this rail.

## 3V3_MAIN

Use the selected low-cost 3.3 V LDO:

```text
Regulator:   XTPS7A2033-XC
Rail:        3V3_MAIN
Source:      5V_SYS
Used by:     STM32 VDD, ADC DVIO, digital logic, pullups, LEDs, SPI logic
```

Requirements:

```text
Voltage:     3.3 V
Current:     300 mA class
Noise:       moderate; not used as ADC reference
Accuracy:    not critical, ±1–2% class acceptable
```

Verify before PCB release:

```text
pinout
enable polarity
dropout voltage
required input/output capacitor values
ceramic capacitor stability
maximum output current
thermal behavior
```

## 3V3_A

Use either a second **XTPS7A2033-XC** or a filtered branch from `3V3_MAIN`.

Recommended Rev A layout:

```text
Option A:
  5V_SYS → XTPS7A2033-XC → 3V3_A

Option B:
  3V3_MAIN → ferrite bead / 10 Ω resistor → 3V3_A
```

Use `3V3_A` for:

```text
OPA2333M/TR-class op-amps
INA181A1IDBVR current-sense amplifiers
TMUX1204DQAR analog supply
STM32 VDDA
NTC dividers
DAC analog domain
```

Requirements:

```text
Voltage:     3.3 V
Current:     typically <50 mA
Noise:       quiet analog rail
Layout:      separated from USB/SPI/LED current paths
```

Do not directly short `3V3_A` and `3V3_MAIN` unless using the explicit ferrite, resistor, or 0 Ω population option.

## 1V8_ADC

The MCP33151 requires a separate 1.8 V analog supply.

```text
Rail:        1V8_ADC
Source:      5V_SYS or 3V3_MAIN through a 1.8 V LDO
Used by:     MCP33151 AVDD only
```

Recommended low-cost part class:

```text
AP7333-18SAG-7
or equivalent 1.8 V, 100–300 mA low-noise LDO
```

Requirements:

```text
Voltage:     1.8 V
Current:     low, but use common 100–300 mA LDO class
Noise:       low
Placement:   close to MCP33151
```

Important:

```text
Do not connect MCP33151 AVDD to 3.3 V.
```

## 3V3_REF

Use the selected precision reference:

```text
Reference:   MCP1502T-33E/CHY
Output:      3.3 V precision reference
Rail name:   3V3_REF
Source:      filtered 5V_SYS
Used by:     MCP33151 VREF only
```

Recommended connection:

```text
5V_SYS
  ↓
10–22 Ω or ferrite filter
  ↓
MCP1502T-33E/CHY
  ↓
3V3_REF
  ↓
MCP33151 VREF
```

Do **not** power these from `3V3_REF`:

```text
STM32
op-amps
mux
INA181
LEDs
pullups
fan
logic
```

`3V3_REF` is a precision reference node, not a general power rail.

## Rail tree

```text
USB-C VBUS
  │
  ├── USB-C CC sink configuration
  ├── VBUS TVS / ESD / fuse or current switch
  │
  └── 5V_SYS
       │
       ├── XTPS7A2033-XC ── 3V3_MAIN ── STM32 VDD, ADC DVIO, logic
       │
       ├── XTPS7A2033-XC ── 3V3_A ───── op-amps, INA181, TMUX1204, STM32 VDDA
       │        or
       │    3V3_MAIN → ferrite / 10 Ω → 3V3_A
       │
       ├── 1.8 V LDO ────── 1V8_ADC ─── MCP33151 AVDD
       │
       └── MCP1502-33 ───── 3V3_REF ─── MCP33151 VREF
```

---

# External ADC and reference

Use:

```text
Primary ADC:       MCP33151-10-E/MN
Resolution:        14 bit
Throughput:        1 MS/s
Package:           TDFN-10 with exposed pad
Input mode:        single-ended / pseudo-differential
Reference:         external 3.3 V from MCP1502T-33E/CHY
Analog supply:     1V8_ADC
Digital I/O:       3V3_MAIN
```

Cost-down option:

```text
MCP33151-05-E/MN
14 bit
500 kS/s
acceptable if 500 kS/s is enough
```

The current measurement budget is:

```text
required valid paired data:       20 kS/s
recommended aggregate ADC budget: 50–100 kS/s
```

So the 500 kS/s version is sufficient for the defined sampling modes. The 1 MS/s version gives more bring-up margin, easier timing, and more settling flexibility.

## ADC pin policy

```text
VREF   → 3V3_REF from MCP1502T-33E/CHY
AVDD   → 1V8_ADC
DVIO   → 3V3_MAIN
AIN+   → TMUX1204 output through ADC input RC network
AIN−   → quiet AGND / ADC low reference node
GND    → AGND
EP     → AGND, low-impedance thermal/electrical connection
CNVST  → STM32 timer-capable GPIO
SCLK   → STM32 SPI SCK
SDI    → STM32 SPI MOSI or fixed logic per ADC mode
SDO    → STM32 SPI MISO
```

---

# Analog mux

Use:

```text
Mux:        TMUX1204DQAR
Type:       4:1 analog mux
Supply:     3V3_A
Logic:      STM32 GPIO direct
Inputs:     R1 current, R2 current, R3 current, VBAT buffer
Output:     MCP33151 AIN+ through RC network
```

Measurement chain:

```text
R1 amplified output ─┐
R2 INA181 output ────┤
R3 INA181 output ────┼── TMUX1204DQAR ── 100 Ω ── MCP33151 AIN+
VBAT buffer output ──┘                    │
                                         470 pF
                                          │
                                         AGND
```

Firmware requirements:

```text
programmable mux-settling delay
optional first-sample discard after mux switch
timer-driven sample sequence
SPI DMA into ring buffer
```

---

# Battery connection

Use a **4-wire battery connection**.

```text
Force+  → load current path
Force−  → load current path
Sense+  → battery voltage measurement
Sense−  → battery voltage measurement reference
```

The battery under test does not power the instrument. It only supplies the programmed load current.

Optional connector expansion:

```text
Battery NTC+
Battery NTC− or shared analog return
```

Recommended connector minimum:

```text
4 pins: force/sense only
6 pins: force/sense + battery NTC
```

---

# Load ranges

Only one current range is active at a time.

| Range | Shunt | Preferred range | Extended range | Main purpose                                |
| ----: | ----: | --------------: | -------------: | ------------------------------------------- |
|    R1 |  1 kΩ |        1–100 µA |    ~0.8–150 µA | sleep, standby, leakage-like states         |
|    R2 |  10 Ω |     50 µA–10 mA |   ~20 µA–15 mA | MCU active, sensors, BLE, small loads       |
|    R3 | 0.1 Ω |        5 mA–1 A |    ~2 mA–1.2 A | radio bursts, GNSS, LoRa, cellular, heaters |

Range preference:

```text
1–80 µA:       prefer R1
80 µA–8 mA:    prefer R2
8 mA–1 A:      prefer R3
```

Range overlaps:

```text
R1/R2 overlap: 50–100 µA
R2/R3 overlap: 5–10 mA
```

---

# Current-control architecture

Each range uses a low-side current sink:

```text
DAC setpoint → analog current loop → MOSFET → shunt → ground
```

Current is set by:

```text
Iload = Vset / Rshunt
```

The DAC does **not** run the fast current loop. The analog loop regulates current continuously. The MCU updates setpoints and range states.

## Op-amp selection and channel count

Use **OPA2333M/TR-class zero-drift op-amps** for precision low-speed analog functions.

The current schematic includes one dual op-amp package:

```text
U7 = OPA2333M/TR
```

One dual package is not enough for the full design. Plan for at least:

```text
3 × dual OPA2333M/TR-class packages
= 6 op-amp channels
```

Recommended allocation:

| Function                              | Op-amp channel |
| ------------------------------------- | -------------- |
| R1 measurement gain stage             | 1              |
| VBAT divider buffer                   | 1              |
| R1 current-loop amplifier             | 1              |
| R2 current-loop amplifier             | 1              |
| R3 current-loop amplifier             | 1              |
| DAC scaling / setpoint buffer / spare | 1              |

Practical Rev A mapping:

```text
U7:   R1 measurement amp + VBAT buffer
U11:  R1 current loop + R2 current loop
U12:  R3 current loop + DAC buffer/spare
```

Each current-loop amplifier needs compensation footprints:

```text
gate resistor
feedback capacitor
optional compensation RC
MOSFET gate pulldown
range-disable clamp
test point
```

Do not assume loop stability without bench tuning.

---

# DAC architecture

Use the STM32 internal 12-bit DAC, scaled down.

```text
DAC raw output:          0–3.3 V nominal
Effective Vset range:    0–150 mV
Normal Vset range:       0–100 mV
```

With 0–150 mV scaling:

|     Range |  Current step |
| --------: | ------------: |
|  R1, 1 kΩ |  36.6 nA/code |
|  R2, 10 Ω |  3.66 µA/code |
| R3, 0.1 Ω | 0.366 mA/code |

DAC requirements:

```text
12-bit minimum
internal STM32 DAC acceptable
scaled analog output required
1–1000 updates/s normal
≥10 k updates/s deterministic capability preferred
timer-scheduled pulse edges
safe zero-default state
```

DAC safety requirements:

```text
external pulldown or clamp to zero
range enables default off
load MOSFET gates default off
watchdog disables all ranges
```

---

# Current measurement front end

## R1 low-current range

Use external precision analog for R1.

```text
R1 shunt:        1 kΩ
Amplifier:       OPA2333M/TR-class zero-drift op-amp
Gain:            ~20 recommended
Output:          TMUX1204 input
```

Signal levels with gain 20:

| Current | Shunt voltage | ADC input |
| ------: | ------------: | --------: |
|    1 µA |          1 mV |     20 mV |
|  100 µA |        100 mV |     2.0 V |
|  150 µA |        150 mV |     3.0 V |

Do not use the STM32 internal ADC or internal analog peripherals for this measurement. Offset, drift, leakage, PCB contamination, and layout dominate R1 accuracy.

## R2/R3 mid and high ranges

Use the selected current-sense amplifiers:

```text
R2: 10 Ω  + INA181A1IDBVR gain 20
R3: 0.1 Ω + INA181A1IDBVR gain 20
```

Recommended INA181 connections:

```text
VS    → 3V3_A
GND   → AGND
REF   → AGND for unidirectional output
IN+   → high side of shunt sense
IN−   → low side of shunt sense
OUT   → TMUX1204 input
```

Signal levels:

| Range | Current | Shunt voltage | Amplifier output |
| ----: | ------: | ------------: | ---------------: |
|    R2 |   50 µA |        0.5 mV |            10 mV |
|    R2 |   10 mA |        100 mV |            2.0 V |
|    R2 |   15 mA |        150 mV |            3.0 V |
|    R3 |    5 mA |        0.5 mV |            10 mV |
|    R3 |     1 A |        100 mV |            2.0 V |
|    R3 |   1.2 A |        120 mV |            2.4 V |

---

# Battery voltage measurement

Battery voltage is measured from the sense leads through a switched high-impedance divider.

```text
Sense+
   │
 PMOS high-side switch or low-leakage analog switch
   │
 Rtop
   │
 divider midpoint → OPA2333M/TR-class buffer → TMUX1204 → MCP33151
   │
 Rbottom
   │
Sense−
```

Recommended divider:

```text
Rtop = 3.3 MΩ
Rbottom = 2.2 MΩ
divider ratio = 0.4
```

Battery mapping:

```text
5.5 V battery → 2.2 V ADC input
```

Divider current when enabled:

```text
3.0 V battery: ~0.55 µA
5.5 V battery: ~1.0 µA
```

Voltage-sense policy:

```text
High-current tests:
  voltage sense on continuously during pulse/capture

Low-current sleep/rest:
  voltage sense duty-cycled
  divider off most of the time
```

Typical low-current voltage sample:

```text
enable voltage sense
wait 5–10 ms
sample battery voltage
disable voltage sense
```

---

# ADC input network

Use this starting network:

```text
TMUX1204 D output → 100 Ω → MCP33151 AIN+
                            │
                          470 pF
                            │
                           AGND
```

Starting values:

```text
Rseries = 100 Ω
Cadc    = 470 pF
```

Firmware shall support:

```text
programmable mux-settling delay
optional first-sample discard after mux switch
timer-driven sample sequence
SPI DMA into ring buffer
```

---

# Measurement resolution

Assuming:

```text
ADC full-scale = 3.3 V
ADC resolution = 14 bit
ADC LSB        = 201 µV
```

Effective code sizes:

| Measurement     |             Scale |               Code size |
| --------------- | ----------------: | ----------------------: |
| R1 current      |     1 kΩ, gain 20 |             ~10 nA/code |
| R2 current      |     10 Ω, gain 20 |              ~1 µA/code |
| R3 current      |    0.1 Ω, gain 20 |            ~0.1 mA/code |
| Battery voltage | divider ratio 0.4 | ~0.5 mV/code at battery |

User-facing display resolution:

|           Range | Display resolution |
| --------------: | -----------------: |
|              R1 |             0.1 µA |
|              R2 |              10 µA |
|              R3 |               1 mA |
| Battery voltage |             1–5 mV |

---

# Measurement accuracy targets

Recommended low-cost product targets after zero and gain calibration:

| Measurement                        |                       Accuracy target |
| ---------------------------------- | ------------------------------------: |
| R1 current                         |  ±3% or ±0.1 µA, whichever is greater |
| R2 current                         | ±2–3% or ±20 µA, whichever is greater |
| R3 current                         |  ±2–3% or ±2 mA, whichever is greater |
| Battery voltage absolute           |       ±5 mV target, ±10 mV acceptable |
| Voltage sag/recovery repeatability |                        ±1–2 mV target |

Main error sources:

```text
shunt tolerance and tempco
amplifier offset and gain error
ADC reference accuracy
battery divider ratio
PCB leakage on R1 and voltage divider
temperature drift
calibration quality
mux settling
ADC input settling
```

---

# Sampling modes

## Long capacity mode

```text
current:       1–10 S/s
voltage:       1–10 S/s
temperature:   0.1–1 S/s
```

Purpose:

```text
capacity
energy
cutoff behavior
slow voltage curve
temperature trend
```

## Sleep / standby mode

```text
R1 current:    1–10 S/s reported
voltage:       0.1–1 S/s duty-cycled
temperature:   0.1–1 S/s
```

Use internal averaging for R1:

```text
sample many raw ADC readings
average/decimate
log stable low-current value
```

## Pulse capture mode

Normal pulse capture:

```text
active current channel: 10 kS/s
battery voltage:        10 kS/s
```

Minimum useful:

```text
5 kS/s per signal
```

Recommended:

```text
10 kS/s per signal
```

ADC conversion budget:

```text
20 kS/s valid paired data
50–100 kS/s aggregate conversion budget
```

With MCP33151-05:

```text
500 kS/s ADC throughput
sufficient for defined capture modes
```

With MCP33151-10:

```text
1 MS/s ADC throughput
more timing margin
better Rev A bring-up margin
```

---

# Pulse-mode sampling schedule

Use a 100 µs frame:

```text
every 100 µs:
  select/sample active current
  select/sample battery voltage 5–10 µs later
  store as one paired record
```

This gives:

```text
current rate:          10 kS/s
voltage rate:          10 kS/s
current/voltage skew:  ~5–10 µs typical
maximum acceptable:    ≤50 µs
```

Pulse capture shall record:

```text
pre-pulse baseline voltage
pre-pulse current
minimum voltage during pulse
average pulse current
pulse charge
pulse energy
early recovery voltage
recovery curve summary
```

Recommended pulse window:

```text
5 ms pre-pulse baseline
pulse duration
20–100 ms high-rate recovery
then decimate to slower logging
```

---

# USB data handling

Use STM32 native USB full-speed.

Do not stream high-rate CSV directly from the device.

Recommended:

```text
device streams compact binary records
PC software converts to CSV
```

Normal binary pulse record:

```text
timestamp delta
current ADC code
voltage ADC code
range/status
optional temperature/status fields
```

Bandwidth targets:

```text
10 k paired records/s:     ~100–200 kB/s typical
50 k raw samples/s:        ~300 kB/s target
USB sustained target:      ≥300 kB/s binary
```

RAM buffering:

```text
STM32G0B1RCT6 SRAM:        144 kB
minimum useful buffer:     32 kB
preferred pulse buffer:    ≥100 ms
```

The STM32G0B1RCT6 SRAM size is comfortable for DMA rings, USB buffers, capture buffers, calibration data, and protocol state.

---

# GPIO and MCU ADC budget

## Practical GPIO budget

| Function                         | Pins |
| -------------------------------- | ---: |
| USB D+ / D−                      |    2 |
| USB-C CC / UCPD, if MCU-managed  |  0–2 |
| MCP33151 SPI + CNVST             |    4 |
| Optional ADC status/debug        |  0–1 |
| TMUX1204 A0/A1/EN                |    3 |
| R1/R2/R3 range enables           |    3 |
| Global load-disable              |    1 |
| VBAT divider enable              |    1 |
| DAC output                       |    1 |
| MCU diagnostic ADC inputs        | 6–10 |
| Fault inputs                     |  2–4 |
| Fan PWM/tach/enable, optional    |  0–3 |
| SWD                              |    2 |
| UART debug                       |    2 |
| LED/button                       |  2–3 |
| I²C expansion / EEPROM, optional |    2 |

Expected practical MCU I/O use:

```text
bare minimum:         ~32–35 pins
sensible Rev A:       ~40–45 pins
with diagnostics:     ~45–50 pins
```

The LQFP64 package remains the correct choice.

## Generic STM32 ADC inputs

The external MCP33151 handles precision current and battery voltage. The STM32 ADC is diagnostic only.

Minimum generic STM32 ADC inputs:

| MCU ADC input | Purpose                      |
| ------------- | ---------------------------- |
| 1             | Battery NTC                  |
| 2             | Ambient NTC                  |
| 3             | MOSFET/load NTC              |
| 4             | USB/VBUS 5 V monitor         |
| 5             | 3V3_MAIN or 3V3_A monitor    |
| 6             | Scaled DAC setpoint readback |

Recommended additional ADC inputs:

| MCU ADC input | Purpose                                               |
| ------------- | ----------------------------------------------------- |
| 7             | 1V8_ADC monitor                                       |
| 8             | MCP1502 reference monitor through safe divider/buffer |
| 9             | MOSFET drain/compliance/saturation diagnostic         |
| 10            | spare analog diagnostic / production test pad         |

Target allocation:

```text
6 minimum
8 recommended
10 allocated if pinout allows
```

---

# Calibration

Before each test:

```text
1. Disable all load MOSFETs.
2. Set DAC output to zero.
3. Wait for analog settling.
4. Measure current-sense channels.
5. Average zero samples.
6. Store zero offsets.
7. Subtract offsets during test.
```

Recommended zero samples:

| Range | Zero samples |
| ----: | -----------: |
|    R1 |     128–1024 |
|    R2 |       64–256 |
|    R3 |       32–128 |

Factory or user calibration should include:

```text
current gain per range
battery voltage gain
battery voltage offset
ADC reference/gain correction
temperature sensor correction if needed
DAC setpoint-to-current characterization
range transition characterization
```

---

# Temperature measurement

Measure:

| Sensor                  | Purpose                  |  Sampling |
| ----------------------- | ------------------------ | --------: |
| Battery temperature     | battery characterization | 0.1–1 S/s |
| Ambient temperature     | test context             | 0.1–1 S/s |
| MOSFET/load temperature | protection and derating  |  1–10 S/s |

Recommended sensors:

```text
battery probe:       10 kΩ NTC
ambient probe:       10 kΩ NTC
MOSFET temperature:  PCB NTC near load MOSFET
```

Use STM32 internal ADC channels for these.

---

# Protection and diagnostics

Required protections:

```text
USB input current limit or fuse
USB VBUS TVS
USB D+/D− ESD protection
battery reverse-polarity protection where practical
sense-line protection
overcurrent protection
overtemperature shutdown
undervoltage cutoff
MOSFET gate pulldowns
safe DAC default state
range interlock
watchdog load disable
load saturation detection
```

Useful diagnostics:

```text
commanded current vs measured current
active range
zero offset used
battery voltage during load
minimum pulse voltage
pulse sag
pulse recovery
sense-lead status
poor contact warning
high lead resistance warning
MOSFET temperature warning
thermal derating state
USB input fault flag
3.3 V rail monitor
1.8 V ADC rail monitor
ADC reference monitor
```

Internal STM32 comparators or ADC diagnostics may be used for:

```text
fast fault detection
overcurrent threshold
MOSFET saturation detection
load disable interlock
```

---

# Thermal design

Worst-case load power:

```text
P ≈ Vbattery × Iload
```

At 1 A:

| Battery voltage | Load power |
| --------------: | ---------: |
|           1.5 V |      1.5 W |
|           3.0 V |      3.0 W |
|           4.2 V |      4.2 W |
|           5.5 V |      5.5 W |

High-current load design requires:

```text
MOSFET linear-mode SOA margin
large copper area or heatsink
temperature sensor near load device
firmware derating
overtemperature shutdown
optional fan header or footprint
```

Preferred first design:

```text
fanless
optional fan footprint/header
firmware thermal derating
```

---

# Components still to select

## Required

```text
1.8 V ADC LDO
USB-C connector
USB-C CC configuration parts
USB input fuse or current-limited switch
USB data-line ESD protection
VBUS TVS
R1 1 kΩ precision shunt
R2 10 Ω precision shunt
R3 0.1 Ω Kelvin current-sense resistor
R1 load MOSFET
R2 load MOSFET
R3 linear-mode power MOSFET
battery connector
sense-line protection
VBAT divider switch
NTCs
fan connector / fan driver footprint if used
additional OPA2333M/TR-class op-amp packages
```

## Recommended Rev A additions

```text
SWD header
UART debug pads
ADC SPI test pads
DAC setpoint test pad
3V3_MAIN test pad
3V3_A test pad
1V8_ADC test pad
3V3_REF test pad
R1/R2/R3 amplifier output test pads
TMUX output test pad
VBAT buffer output test pad
range-enable test pads
fault-line test pads
optional I²C EEPROM footprint
```

---

# Final system summary

```text
VoltMargin One is a USB-C powered IoT battery-margin tester.

MCU:
  STM32G0B1RCT6
  64 MHz Cortex-M0+
  256 kB Flash
  144 kB SRAM
  native USB full-speed
  internal 12-bit DAC

Power:
  USB-C 5 V input
  XTPS7A2033-XC for 3V3_MAIN
  second XTPS7A2033-XC or filtered branch for 3V3_A
  separate 1.8 V LDO still required for MCP33151 AVDD
  MCP1502T-33E/CHY for 3V3_REF ADC reference

Battery interface:
  4-wire force/sense connection
  battery does not power the instrument

Load:
  three low-side programmable current-sink ranges
  one active range at a time
  1 µA to 1 A advertised
  ~0.8 µA to ~1.2 A engineering headroom

Ranges:
  R1: 1 kΩ, OPA2333M/TR-class gain stage, 1–100 µA
  R2: 10 Ω, INA181A1IDBVR gain 20, 50 µA–10 mA
  R3: 0.1 Ω, INA181A1IDBVR gain 20, 5 mA–1 A

Control:
  STM32 internal DAC scaled to 0–150 mV
  analog current loops regulate MOSFET current
  MCU updates setpoints and range states

Measurement:
  MCP33151-10-E/MN 14-bit SAR ADC, 1 MS/s
  MCP33151-05-E/MN allowed as 500 kS/s cost-down
  MCP1502T-33E/CHY 3.3 V ADC reference
  TMUX1204DQAR 4:1 mux after buffers/amplifiers
  3.3 V ADC full-scale preferred
  switched high-impedance battery divider
  OPA2333M/TR-class voltage buffer

Sampling:
  long capacity: 1–10 S/s
  sleep/standby: averaged R1, duty-cycled voltage
  pulse capture: 10 kS/s current + 10 kS/s voltage
  ADC conversion budget: 50–100 kS/s aggregate

Accuracy targets:
  R1: ±3% or ±0.1 µA
  R2: ±2–3% or ±20 µA
  R3: ±2–3% or ±2 mA
  battery voltage: ±5 mV target, ±10 mV acceptable
  sag/recovery repeatability: ±1–2 mV

Data:
  native USB full-speed
  compact binary streaming
  PC-side CSV export
  ≥300 kB/s sustained binary stream target

Output:
  usable capacity
  energy delivered
  voltage sag
  recovery behavior
  cutoff behavior
  temperature behavior
  current profile validation
  battery suitability report for IoT products
```

---

# Immediate schematic corrections

```text
1. Add 1V8_ADC LDO for MCP33151 AVDD.
2. Do not power MCP33151 AVDD from 3.3 V.
3. Use MCP1502 output only as ADC VREF, not as a power rail.
4. Add more OPA2333M/TR-class channels for the three current loops.
5. Tie MCP33151 exposed pad to AGND.
6. Tie MCP33151 AIN− to quiet AGND / ADC low reference.
7. Tie INA181 REF pins to AGND for unidirectional current measurement.
8. Verify XTPS7A2033-XC pinout, EN polarity, dropout, and capacitor requirements.
9. Verify OPA2333M/TR exact supplier specs before relying on it for R1 leakage/offset accuracy.
10. Keep Rev A footprints flexible for separate 3V3_A LDO vs ferrite-fed 3V3_A.
```
