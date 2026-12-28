# ESP32-CAM Web Server with Static IP

Streams video and captures images from an ESP32 camera through a web page.

**Credit:** based on Espressif's `CameraWebServer` example for Arduino-ESP32 (Apache 2.0 notice in the source). This version selects the AI Thinker board and adds a static IP setting.

## Tech
ESP32, Arduino (C/C++), esp_camera, HTTP server.

## How to run
1. Open `CameraWebServer.ino` in the Arduino IDE with ESP32 support.
2. Set `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD`.
3. Change `local_IP`, `gateway` and `subnet` to match your network. The camera's IP must differ from the gateway (the current values are identical).
4. Select a board with PSRAM and the included custom partition scheme, then upload.
5. Open the address printed in the Serial Monitor.
