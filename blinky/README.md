# Zephyr Blinky on Raspberry Pi Pico

## Overview

This project runs the official Zephyr RTOS `blinky` sample on the Raspberry Pi Pico.

The firmware toggles the onboard LED repeatedly using the Zephyr GPIO driver and RTOS timing system.

---

# Requirements

## Hardware

* Raspberry Pi Pico (RP2040)
* USB cable

## Software

* Zephyr workspace installed
* west tool
* Zephyr SDK
* CMake
* Ninja

---

# Build Firmware

Go to Zephyr source directory:

```bash
cd ~/zephyrproject/zephyr
```

Build the blinky sample:

```bash
west build -p always -b rpi_pico samples/basic/blinky
```

---

# Output Firmware

After successful build:

```bash
build/zephyr/zephyr.uf2
```

This is the firmware image for the RP2040.

---

# Flash to Raspberry Pi Pico

## Step 1 — Enter BOOTSEL mode

1. Hold the `BOOTSEL` button on Pico
2. Connect USB cable
3. Release the button

The Pico appears as a USB storage device.

---

## Step 2 — Copy UF2 Firmware

```bash
cp build/zephyr/zephyr.uf2 /media/$USER/RPI-RP2/
```

The board automatically reboots after copying.

---

# Result

The onboard LED starts blinking.

---

# Project Concepts Learned

* Zephyr workspace
* west build system
* cross compilation
* ARM firmware generation
* RP2040 flashing
* GPIO control
* RTOS timing (`k_msleep`)

---

# Useful Commands

## Rebuild

```bash
west build -p always -b rpi_pico samples/basic/blinky
```

## Clean Build Directory

```bash
rm -rf build
```

---

# Project Structure

```txt
samples/basic/blinky/
├── src/main.c
├── CMakeLists.txt
└── prj.conf
```

---


