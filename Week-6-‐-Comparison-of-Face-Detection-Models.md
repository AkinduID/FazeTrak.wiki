# Goals
* Compare and evaluate several face detection models
* Optimize Servo Movements

### Components
* 720p Webcam
* Arduino Uno R3
* SG90 Servo Motor x2
* Servo pan and tilt bracket

### Models
* Haar Cascades
* MediaPipe BlazeFace
* MediaPipe Holistics
* MTCNN

## Conclusions
* BlazeFace offers the best accuracy and speed
* Holistics Comes in the second place in terms of speed. Accuracy is at the level of BlazeFace.
* Haar Cascades are poor in both accuracy and speed relative to  BlazeFace and Holistics
* MTCNN has a high accuracy but lacks speed compared to other methods

## Next Steps
* Replace cascade classifier method with BlazeFace or Holistics. 
* Choose BlazeFace or Holistics based on the ease of usage.
* Optimize Servo Movements.
