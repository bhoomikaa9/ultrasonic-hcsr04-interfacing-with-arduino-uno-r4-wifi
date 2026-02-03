# Ultrasonic Distance Sensor - Arduino UNO R4 WiFi

Project that reads distance from an ultrasonic sensor (e.g., HC-SR04) using an Arduino `uno_r4_wifi` board and PlatformIO.

## Files
- `main.cpp` — application source (sensor reading, serial output).
- `platformio.ini` — build configuration (environment `uno_r4_wifi`, `upload_port` and `monitor_port` set to `COM7`, `monitor_speed` set to `9600`).

## Prerequisites
- PlatformIO (VS Code or CLI) installed on Windows.
- USB connection to the `uno_r4_wifi` board (COM7 in this project).
- Ultrasonic sensor (HC-SR04 or compatible).

## Wiring (example)
- Ultrasonic VCC -> `5V`
- Ultrasonic GND -> `GND`
- Ultrasonic TRIG -> digital pin D2
- Ultrasonic ECHO -> digital pin D3

Adjust the pins in `main.cpp` if the code uses different pins.

## Build & Upload
Using PlatformIO CLI:
- Build: `pio run -e uno_r4_wifi`
- Upload: `pio run -e uno_r4_wifi -t upload`

You can also use the PlatformIO toolbar in the IDE.

## Serial Monitor
PlatformIO serial monitor configured in `platformio.ini`:
- Port: `COM7`
- Baud: `9600`

Start serial monitor from CLI:
- `pio device monitor -p COM7 -b 9600`

## Expected Behavior
- The board triggers the ultrasonic sensor and prints distance measurements (typically in centimeters) to the serial monitor at `9600` baud.
- If values are unstable, check wiring, sensor power, and correct pin assignments.

## Troubleshooting
- If upload fails, confirm `upload_port` in `platformio.ini` matches the OS COM port.
- If distances read `0` or are erratic, verify `TRIG`/`ECHO` wiring and power (use `5V`).
- For permission/port issues on Windows, ensure no other program (e.g., another serial monitor) is using the COM port.

## License
MIT

## Author
bhoomikaa9 (GitHub)
