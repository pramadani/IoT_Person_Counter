# IoT Person Counter

A dashboard that shows how many people are in a room and how warm it is. A YOLO model counts people from a webcam, and a MicroPython board sends the temperature over Wi-Fi. When the room gets crowded, too hot, or too cold, the app says so out loud in Indonesian.

Built with Python, Streamlit, Ultralytics YOLO, and OpenCV. I last worked on it in August 2024.

## What it does

- Shows the camera feed with a box around each person it detects.
- Charts the person count and the temperature once a minute, keeping the last 10 points.
- Every 30 seconds, announces the count at 5 people or more, with an extra crowd message from 20.
- Announces the temperature at 31 °C and above, or 20 °C and below.
- Has a button to turn the sound off.

## Run it

You need Python, a webcam, and speakers. Run these from the repository folder.

Linux:

```sh
bash util/linux_setup.sh
bash util/linux_run.sh
```

Windows:

```bat
util\win_setup.bat
util\win_run.bat
```

Streamlit opens the dashboard at http://localhost:8501.

### Without the sensor

Activate the virtual environment in a second terminal, then send random temperatures to the running app:

```sh
python util/dummy_sensor.py
```

### With the sensor

`sensor.py` runs on a MicroPython board with Wi-Fi, such as a Raspberry Pi Pico W, and a BME280 sensor (SDA on pin 6, SCL on pin 7).

1. Set `ssid`, `password`, and `ip` in `sensor.py`. `ip` is the address of the computer that runs the dashboard.
2. Copy `sensor.py` to the board, along with a BME280 driver saved as `bme280.py`. The one in [Microdot_Note_App](https://github.com/pramadani/Microdot_Note_App/blob/main/lib/bme280.py) works with this class name.
3. Allow the board to reach port 65432 on the computer.

## Known issue

The voice skips the word "belas", so it reads 12 to 19 as 2 to 9. The recording is in `resources/sound`, but `sound.py` doesn't use it yet.
