# Goals
* Implement Simple GUI


## GUI Libraries
* Kivy
* PyQT
* Streamlit

I initially attempted to implement a GUI using Streamlit, leveraging my previous experience with it. However, since Streamlit is web-based, it didn't meet my requirements. I then explored Kivy and PyQt, ultimately finding that PyQt is much more flexible and faster.

### Sample Code
This sample code demonstrates how to use PyQt as a GUI framework to display a webcam stream in a window
```Python
from PyQt5 import QtWidgets
from PyQt5.QtGui import QImage,QPixmap
from PyQt5.QtCore import QThread,pyqtSignal as Signal,pyqtSlot as Slot
import cv2,imutils
import sys
class MyThread(QThread):
    frame_signal = Signal(QImage)
    def run(self):
        self.cap = cv2.VideoCapture(0)
        while self.cap.isOpened():
            _,frame = self.cap.read()
            frame = self.cvimage_to_label(frame)
            self.frame_signal.emit(frame)
    def cvimage_to_label(self,image):
        image = imutils.resize(image,width = 640)
        image = cv2.cvtColor(image,cv2.COLOR_BGR2RGB)
        image = QImage(image,
                       image.shape[1],
                       image.shape[0],
                       QImage.Format_RGB888)
        return image
class MainApp(QtWidgets.QMainWindow):
    def __init__(self):
        super().__init__()
        self.init_ui()
        self.show()
    def init_ui(self):
        self.setFixedSize(640,640)
        self.setWindowTitle("Camera FeedBack")
        widget = QtWidgets.QWidget(self)
        layout = QtWidgets.QVBoxLayout()
        widget.setLayout(layout)
        self.label = QtWidgets.QLabel()
        layout.addWidget(self.label)
        self.open_btn = QtWidgets.QPushButton("Open The Camera", clicked=self.open_camera)
        layout.addWidget(self.open_btn)
        self.camera_thread = MyThread()
        self.camera_thread.frame_signal.connect(self.setImage)
        self.setCentralWidget(widget)
    def open_camera(self):        
        self.camera_thread.start()
        print(self.camera_thread.isRunning())
    @Slot(QImage)
    def setImage(self,image):
        self.label.setPixmap(QPixmap.fromImage(image))
if __name__ == "__main__":
    app = QtWidgets.QApplication([])
    main_window = MainApp()
    sys.exit(app.exec())
```
The following image shows the simple GUI that was created for the main Program.
<div class="image-container">
  <img src="https://github.com/AkinduID/Face-Tracking-WebCam/blob/main/Assets/simplegui.png" width="400" alt="Simple GUI" />
</div>

## Conclusions
* PyQT proved to be fast and flexible for my purpose

## Next Steps
* Improve servo movements further
* Add error handling logic to main program
* Add functionality to detect webcam ad microcontroller to main program
* Improve gestures
* Improve GUI

