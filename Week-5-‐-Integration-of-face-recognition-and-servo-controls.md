# Goals
* Compare and test face detection models
* develop presentation for the knowledge sharing session on cascade classifiers
* Integrate Facial recognition and servo control

## Components

* 720p Webcam
* Arduino Uno R3
* SG90 Servo Motor x2
* Servo pan and tilt bracket

# Face Tracking 

## Python Code
This code detect faces and send commands to arduino via serial to control the servos and keep the face in the center of the video stream.
```python
import cv2
import serial
import time
import imutils

# Initialize serial communication with Arduino
arduino = serial.Serial('COM9', 9600)  # Change 'COM3' to your Arduino's port
time.sleep(2)  # Give some time for the connection to establish

# Face detection classifier (Haar Cascade)
face_cascade = cv2.CascadeClassifier(cv2.data.haarcascades + 'haarcascade_frontalface_default.xml')

# Camera setup
cap = cv2.VideoCapture(0)

# Servo movement parameters
pan_angle = 90  # Initial angle for pan servo (horizontal)
tilt_angle = 90  # Initial angle for tilt servo (vertical)
pan_max = 180
pan_min = 0
tilt_max = 180
tilt_min = 0
step = 5  # How much to move the servo in each step

# Camera resolution (for face tracking)
frame_width = int(cap.get(3))
frame_height = int(cap.get(4))
center_x = frame_width // 2
center_y = frame_height // 2
tolerance = 50  # Tolerance for centering the face

def move_servos(pan, tilt):
    command = f'P{pan}T{tilt}\n'
    arduino.write(command.encode())

# Function to move servos based on face position
def track_face(x, y, w, h):
    global pan_angle, tilt_angle

    face_center_x = x + w // 2
    face_center_y = y + h // 2

    # Pan servo control (horizontal)
    if face_center_x < center_x - tolerance:
        pan_angle += step
    elif face_center_x > center_x + tolerance:
        pan_angle -= step

    # Tilt servo control (vertical)
    if face_center_y < center_y - tolerance:
        tilt_angle += step
    elif face_center_y > center_y + tolerance:
        tilt_angle -= step

    # Constrain angles to servo limits
    pan_angle = max(pan_min, min(pan_max, pan_angle))
    tilt_angle = max(tilt_min, min(tilt_max, tilt_angle))

    # Send angles to Arduino
    move_servos(pan_angle, tilt_angle)

while True:
    ret, frame = cap.read()
    #  frame = imutils.resize(frame, width=500)
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    faces = face_cascade.detectMultiScale(gray, scaleFactor=1.05, minNeighbors=5, minSize=(30, 30), flags=cv2.CASCADE_SCALE_IMAGE)

    for (x, y, w, h) in faces:
        # Draw rectangle around the face
        cv2.rectangle(frame, (x, y), (x + w, y + h), (255, 0, 0), 2)
        # Track face position and move servos
        track_face(x, y, w, h)

    # Display the frame
    cv2.imshow('Face Tracking', frame)

    # Exit on 'q' key press
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Clean up
cap.release()
cv2.destroyAllWindows()
arduino.close()
```

## Arduino Code
This code reads commands sent from pc through serial and control the servos.
```c++
#include <Servo.h>

Servo panServo;
Servo tiltServo;

int panPin = 9;    // Pin connected to pan servo
int tiltPin = 10;  // Pin connected to tilt servo
int panAngle = 90; // Initial position for pan
int tiltAngle = 90; // Initial position for tilt

void setup() {
  Serial.begin(9600);
  panServo.attach(panPin);
  tiltServo.attach(tiltPin);
  panServo.write(panAngle);
  tiltServo.write(tiltAngle);
}

void loop() {
  if (Serial.available() > 0) {
    String command = Serial.readStringUntil('\n');
    
    // Parse the command
    if (command.startsWith("P") && command.indexOf("T") > 0) {
      int panPos = command.substring(1, command.indexOf("T")).toInt();
      int tiltPos = command.substring(command.indexOf("T") + 1).toInt();
      
      // Move the servos
      panServo.write(panPos);
      tiltServo.write(tiltPos);
    }
  }
}

```
# YOLO
Following code is used to detect objects in a video stream using YOLOv8
```python
import cv2
from ultralytics import YOLO

# Load the model
yolo = YOLO('yolov8s.pt')

# Load the video capture
videoCap = cv2.VideoCapture(0)

# Function to get class colors
def getColours(cls_num):
    base_colors = [(255, 0, 0), (0, 255, 0), (0, 0, 255)]
    color_index = cls_num % len(base_colors)
    increments = [(1, -2, 1), (-2, 1, -1), (1, -1, 2)]
    color = [base_colors[color_index][i] + increments[color_index][i] * 
    (cls_num // len(base_colors)) % 256 for i in range(3)]
    return tuple(color)


while True:
    ret, frame = videoCap.read()
    if not ret:
        continue
    results = yolo.track(frame, stream=True)


    for result in results:
        # get the classes names
        classes_names = result.names

        # iterate over each box
        for box in result.boxes:
            # check if confidence is greater than 40 percent
            if box.conf[0] > 0.4:
                # get coordinates
                [x1, y1, x2, y2] = box.xyxy[0]
                # convert to int
                x1, y1, x2, y2 = int(x1), int(y1), int(x2), int(y2)

                # get the class
                cls = int(box.cls[0])

                # get the class name
                class_name = classes_names[cls]

                # get the respective colour
                colour = getColours(cls)

                # draw the rectangle
                cv2.rectangle(frame, (x1, y1), (x2, y2), colour, 2)

                # put the class name and confidence on the image
                cv2.putText(frame, f'{classes_names[int(box.cls[0])]} {box.conf[0]:.2f}', (x1, y1), cv2.FONT_HERSHEY_SIMPLEX, 1, colour, 2)
                
    # show the image
    cv2.imshow('frame', frame)

    # break the loop if 'q' is pressed
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# release the video capture and destroy all windows
videoCap.release()
cv2.destroyAllWindows()
```

## Conclusions
* Servoes sometimes show an occilating movement. therefore a PID Controller type solution is required.
* Cascade classifiers detect other objects (due to its high false positive rate). therefore a more accurate way to detect faces is required.
* YOLO inference speed is slow. therefore a fast model is required.

## Next Steps
* try out Blazeface. an object detection model
* Modify the srduino code to smoothen servo movements
