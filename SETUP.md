# Setup checklist

1. Use an ESP32-S3 DevKitC-1 with PSRAM (N8R8 or N16R8 recommended).
2. Install the ESP32 Arduino core and the required third-party libraries.
3. Wire the INMP441 microphone and I2S amplifier using `CONNECTIONS.md`.
4. In your local sketch, set `ssid` and `password`.
5. Set your Volcengine ASR key, OpenAI-compatible API key and API base URL locally.
6. Keep credentials out of commits. Consider using a separate untracked `secrets.h` file if you adapt the sketch.
7. Select the exact ESP32-S3 board in Arduino IDE, compile, then upload.
8. Open Serial Monitor at 115200 baud, wait for Wi-Fi and ASR connection, then press BOOT to toggle continuous conversation mode.

## Troubleshooting

- No microphone input: verify INMP441 3.3 V, GND, L/R-to-GND, and WS/SCK/SD wiring.
- No speaker output: verify amplifier power, common ground, speaker wiring and I2S BCLK/LRC/DIN mapping.
- Boot/upload trouble: disconnect external circuitry from GPIO 0 and check the GPIO 45 strapping-pin circuit.
- API connection failure: verify Wi-Fi, credentials, endpoint/base URL, account access and provider-side service configuration.
