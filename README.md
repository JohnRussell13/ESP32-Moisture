# ESP32-Moisture

Rust firmware for the soil moisture sensor of [degarden](https://github.com/JohnRussell13/degarden). An ESP32-C6 wakes up, reads the probe through the ADC, sends the reading over Wi-Fi to the degarden backend, and sleeps until the next reading.

Rust (no_std, esp-hal). The code is in `esp32c6/`; copy `esp32c6/.env.example` to `.env` and set the backend host, port and sleep interval before building.
