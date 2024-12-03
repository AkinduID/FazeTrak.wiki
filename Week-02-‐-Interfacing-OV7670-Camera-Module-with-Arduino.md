# Goal
* interface OV7670 Camera Module with arduino and achive the basic functionality of the camera

### Components
* Arduino Uno R3
* OV7670 Camera Module
* 10k Resisot x2
* 1k Resistor
* 680 Ohm Resistor 

## Wiring
### Part 1
Necessary connections to get the camera running and configured by the Arduino. 
<div class="image-container">
<img src = https://github.com/AkinduID/Face-Tracking-WebCam/blob/main/Assets/ov7670arduino1.webp width=500>
</div>

### Part 2

connecting pixel data inputs. Pixels are streamed from the camera one byte at a time. Each pixel consists of two bytes that are read sequentially.
<div class="image-container">
<img src = https://github.com/AkinduID/Face-Tracking-WebCam/blob/main/Assets/ov7670arduino2.webp width=500>
</div>

## Schematic
<div class="image-container">
<img src = https://github.com/AkinduID/Face-Tracking-WebCam/blob/main/Assets/ov7670schem.png width=500>
</div>

Uploaded a code to get the camera feed to plugin which was featured on a tutorial and the video stream did not get captured well due to using outdated libraries of the pulgin

## Next Steps
* Using an ESP32 Board to get a video stream to the web browser via WiFi
* Pausing Option 5 and start Option 4