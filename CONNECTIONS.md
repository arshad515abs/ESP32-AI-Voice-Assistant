# Wiring / Connections

These connections are taken from the pin definitions and comments in the supplied sketch. Verify the pin labels on the exact ESP32-S3 board before connecting anything.

## INMP441 microphone → ESP32-S3

| INMP441 pin | ESP32-S3 connection | Purpose |
|---|---:|---|
| VDD | 3V3 | 3.3 V supply only — never 5 V |
| GND | GND | Common ground |
| L/R | GND | Select left channel, as expected by the sketch |
| WS | GPIO 4 | I2S word-select / left-right clock |
| SCK | GPIO 5 | I2S bit clock |
| SD | GPIO 6 | I2S serial data into ESP32-S3 |

## I2S amplifier (for example MAX98357A) → ESP32-S3

| Amplifier pin | ESP32-S3 connection | Purpose |
|---|---:|---|
| BCLK | GPIO 48 | I2S bit clock |
| LRC / WS | GPIO 45 | I2S word-select / left-right clock |
| DIN | GPIO 47 | I2S audio data from ESP32-S3 |
| GND | GND | Common ground |
| VIN | As required by the amplifier breakout | Follow the amplifier board's voltage specification |
| Speaker + / − | Speaker terminals | Connect speaker to amplifier, not ESP32 GPIOs |

The sketch configures output with `audio.setPinout(I2S_BCLK, I2S_LRC, I2S_DOUT)`, so the table maps BCLK=48, LRC=45 and DOUT=47.

## Button

| Button terminal | Connection |
|---|---|
| One side | GPIO 0 (BOOT_BUTTON_PIN) |
| Other side | GND |

The sketch enables `INPUT_PULLUP`, so the button reads LOW when pressed. GPIO 0 is also a boot/strapping pin on ESP32-S3 boards. Avoid holding it during reset/upload unless intentionally entering download mode. If using an external button causes boot issues, move the button to a suitable free GPIO and update `BOOT_BUTTON_PIN` in the sketch.

## Power and grounding

- Power the INMP441 from 3.3 V only.
- Power the amplifier according to its breakout-board specifications.
- Use a common ground between ESP32-S3, microphone and amplifier.
- Do not power a speaker directly from an ESP32 GPIO.
- Use a stable supply capable of handling amplifier and Wi-Fi current peaks.

## Board compatibility warning

The pin numbers 45, 47 and 48 are intended for ESP32-S3. This sketch is not a drop-in sketch for the classic ESP32-WROOM-32 DevKit V1. Confirm that the exact S3 board/module exposes all listed pins. GPIO 45 is a strapping pin, so connected hardware must not disturb its reset-time level.
