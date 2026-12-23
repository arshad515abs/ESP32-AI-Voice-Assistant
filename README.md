# ESP32 Voice AI Assistant (ASR + LLM + TTS)

A Wi-Fi-connected voice assistant built around an ESP32-S3. It captures speech from an INMP441 I2S microphone, sends audio to a speech-recognition service (ASR), sends the recognized text to an OpenAI-compatible language-model API, and plays the generated response through an I2S audio amplifier and speaker (TTS).

## Recommended board

**ESP32-S3 DevKitC-1 with an ESP32-S3 module that has PSRAM (preferably N8R8 or N16R8).** The sketch uses GPIO 45, 47 and 48 for I2S speaker output, which points to an ESP32-S3 pinout rather than the classic ESP32-WROOM-32 DevKit V1. PSRAM is useful for audio/network buffers. Confirm the exact board exposes the GPIOs used in the sketch before buying or wiring.

## Features

- INMP441 I2S microphone input
- I2S speaker output through an external I2S amplifier
- Speech-to-text through ByteDance Volcengine ASR
- LLM responses through an OpenAI-compatible API
- Text-to-speech playback
- Button-controlled continuous conversation mode
- Optional conversation memory

## Hardware

- ESP32-S3 DevKitC-1 (PSRAM-equipped variant recommended)
- INMP441 I2S microphone
- I2S DAC/amplifier module such as MAX98357A
- Compatible speaker connected to the amplifier output
- Momentary button (or the board BOOT button if appropriate)
- Stable regulated power supply and jumper wires

## Before uploading

1. Install the ESP32 board support package and required libraries: `ArduinoASRChat`, `ArduinoGPTChat`, and the `Audio` library used by the sketch.
2. Enter Wi-Fi credentials and service credentials locally. Do not commit real API keys or passwords to GitHub.
3. Check that your selected ESP32-S3 board exposes GPIO 4, 5, 6, 45, 47 and 48.
4. Wire the microphone and amplifier according to `Documentation/CONNECTIONS.md`.
5. Select the correct ESP32-S3 board and upload the sketch.

## Security

Keep Wi-Fi passwords, ASR keys, and LLM/TTS API keys private. The sketch contains placeholders; replace them only in your local working copy. If real credentials were ever committed, revoke/rotate them.

## Notes

- Do not connect a passive speaker directly to an ESP32 GPIO. Use an I2S amplifier.
- INMP441 must be powered from 3.3 V, not 5 V.
- GPIO 45 is an ESP32-S3 strapping pin. Ensure attached hardware does not force an unintended level during reset.
- API availability, endpoint format, library versions, and account requirements may change; check the providers' current documentation.
