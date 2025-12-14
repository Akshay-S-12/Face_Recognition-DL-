# Face Recognition System using Deep Learning

This project is a Deep Learning–based Face Recognition System that detects and recognizes human faces from images and live webcam video. The system compares detected faces with a set of known face images and identifies the person if a match is found. It is designed to demonstrate practical implementation of face recognition using modern computer vision and deep learning techniques.
The application uses a pre-trained deep learning model to generate facial encodings, which are then compared to recognize individuals accurately. The system can handle multiple faces in a single frame and works in real time using a webcam.

## Features
- Face detection from images and live webcam feed
- Deep learning–based face recognition
- Supports multiple faces in a single frame
- Real-time face recognition
- Displays recognized person name on the video frame
- High accuracy with face encodings

## Technologies Used
- Python
- OpenCV
- face_recognition (Deep Learning)
- NumPy
- dlib
- OS module

## Project Structure
- dataset/        -> Known face images (one folder per person)
- images/         -> Test images
- main.py         -> Main execution file
- encode_faces.py -> Script to encode known faces



## Installation
1. Clone the repository:
   git clone https://github.com/Akshay-S-12/Face_Recognition-DL-

2. Navigate to the project directory:
   cd Face_Recognition-DL-

3. Install required dependencies:
   pip install opencv-python face-recognition numpy dlib

## Usage
1. Add known face images to the dataset folder (folder name = person name).
2. Run the encoding script (if applicable):
   python encode_faces.py
3. Run the main program:
   python main.py
4. Webcam will start recognizing faces.
5. Press 'q' to exit.

## Output
- Real-time video feed with face bounding boxes
- Name of the recognized person displayed on the screen

## Applications
- Face recognition systems
- Smart security systems
- Access control systems
- AI-based surveillance
- Learning project for computer vision and deep learning

## Future Enhancements
- Face recognition with mask detection
- Database integration
- Attendance system integration
- Face recognition using CNN models
- Improved accuracy and performance
