📂 Hand Gesture Volume Control Using OpenCV & MediaPipe

This project demonstrates how to control your system's audio volume using hand gestures captured through a webcam. It leverages OpenCV for video capture and visualization, MediaPipe for accurate hand tracking, and PyCaw for controlling the Windows audio volume in real time.

✅ Features

Detects hand landmarks using MediaPipe.

Tracks the distance between thumb and index finger.

Maps the distance to volume levels for smooth control.

Displays visual feedback with a volume bar and percentage indicator.

Clamps volume values to avoid out-of-range errors.

Provides system volume feedback for better user experience.

📂 Technologies Used

Python

OpenCV – Webcam feed and graphical interface

MediaPipe – Hand detection and tracking

Pycaw – Audio control on Windows

NumPy – Mathematical interpolation

🚀 How to Run

Install dependencies:

pip install opencv-python mediapipe numpy comtypes pycaw


Run the Python script.

Use hand gestures (thumb and index finger) in front of your webcam to control the system volume.
