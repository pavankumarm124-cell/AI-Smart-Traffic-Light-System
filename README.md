# Smart Traffic Light — AI and Ultrasonic Prototype

A two-lane tabletop traffic signal prototype. A webcam and pretrained YOLOv8 model count visible vehicles in the left and right halves of the frame. Two HC-SR04 sensors report nearby object presence through an ESP32. Python combines the counts and sensor readings and sends A, B, Y or R over USB serial to control six LEDs.

## Files
- `python/main.py`: camera detection and signal controller
- `esp32/esp32.ino`: ESP32 sensor and LED firmware
- `requirements.txt`: Python dependencies

## Hardware
ESP32 DevKit, two HC-SR04 sensors, six LEDs, six 220–330 ohm resistors, breadboard, jumper wires, USB cable and webcam. Use a voltage divider on EACH echo pin: sensor ECHO -> 1k resistor -> GPIO junction -> 2k resistor -> GND. ESP32 GPIO is 3.3 V only; never connect 5 V ECHO directly. Both sensor VCC -> 5V/VIN (only if your board exposes USB 5V); both GND -> ESP32 GND. All grounds common. Check your board pinout.

| Component | ESP32 GPIO |
|---|---|
| Sensor A TRIG / ECHO | 18 / 19 (via divider) |
| Sensor B TRIG / ECHO | 21 / 22 (via divider) |
| A red / yellow / green | 25 / 26 / 27 |
| B red / yellow / green | 14 / 13 / 32 |

Connect each LED anode to its GPIO through its own 220–330 ohm resistor, cathode to GND. Do not connect LEDs directly to 5V. Sensors measure nearby objects, not specifically vehicles.

## Setup
1. Install Arduino IDE and the ESP32 board package. Open `esp32/esp32.ino`, select your board and port, upload.
2. Install Python 3.10 or another version supported by your installed packages. In the project folder create a virtual environment: `python -m venv .venv`. Activate it on Windows with `.venv\Scripts\activate` or Linux with `source .venv/bin/activate`.
3. Run `python -m pip install -r requirements.txt`.
4. Close Arduino Serial Monitor. Set PORT in `python/main.py` to your ESP32 port (e.g. COM3 or /dev/ttyUSB0).
5. Run `python python/main.py`. Internet is needed for the first automatic YOLO weights download. Press Q in the camera window to quit.

## Operation
Green lasts at least 5 seconds before switching to another occupied lane, and at most 15 seconds before a transition. If both lanes have no detected activity, the system returns to red. Yellow lasts 2 seconds and an all-red interval follows. Sensor presence adds one point per lane; ties retain the active lane or alternate when starting. Missing sensor updates cause a red request. The ESP32 also has a command timeout. The camera counts only selected vehicle classes; the ultrasonic sensors can detect any nearby object. Position sensors and camera carefully. Adjust `thresholdCm`, camera position, and confidence as needed.

## Limitations
This is an educational tabletop prototype, not a certified road controller. No pedestrian or animal detection is implemented in this version. YOLO may miss or misclassify objects, and ultrasonic sensors cannot identify them. Test only with LEDs, not public-road signals. Real deployment requires professional safety engineering, pedestrian phases, independent interlocks, extensive testing and authority approval. No measured performance claims are made.
