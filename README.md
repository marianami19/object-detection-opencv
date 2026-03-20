📌 Computer Vision Assignment – OpenCV & Object Detection
📖 Overview

This project demonstrates the implementation of fundamental computer vision techniques using OpenCV and deep learning-based object detection. The notebook covers feature detection, multi-scale image processing, and modern object detection methods.

🚀 Tasks Implemented
1. Harris Corner Detection

Detects corners in an image based on intensity variation.

Useful for identifying key structural points.

Key Concepts:

Gradient calculation

Corner response function

Thresholding for corner detection

2. Image Pyramid

Creates multiple scaled versions of an image.

Used in multi-scale analysis and object detection.

Techniques Used:

Gaussian Pyramid (cv2.pyrDown)

Iterative downsampling

3. Feature Detection using ORB (SURF Alternative)

Detects keypoints and descriptors efficiently.

Used instead of SURF due to licensing constraints.

Key Points:

Fast and efficient

Rotation and scale invariant

Suitable for real-time applications

4. SIFT (Scale-Invariant Feature Transform)

Detects distinctive keypoints in images.

Highly robust to scale, rotation, and illumination changes.

Applications:

Image matching

Object recognition

Feature tracking

5. Object Detection using YOLO (COCO Dataset)

Implements real-time object detection.

Uses pretrained YOLO model on the COCO dataset.

Highlights:

Detects multiple objects in a single pass

High speed and accuracy

Outputs bounding boxes with labels

🛠️ Technologies Used

Python

OpenCV (cv2)

NumPy

Matplotlib

YOLO (Deep Learning Model)

📂 Project Structure
Assignment.ipynb   # Main notebook containing all implementations
images/            # Input images (Rubik’s cube, building, etc.)
models/            # YOLO weights and config files (if applicable)
▶️ How to Run

Install dependencies:

pip install opencv-python opencv-contrib-python numpy matplotlib

Open the notebook:

jupyter notebook Assignment.ipynb

Update image paths if required:

image_path = 'your_image_path_here'

Run all cells sequentially.

⚠️ Notes

Ensure image paths are correct (especially in Google Colab /content/...)

SURF is replaced with ORB due to patent restrictions

YOLO requires pretrained weights and configuration files

📌 Results

Successfully detected:

Corners (Harris)

Multi-scale representations (Image Pyramid)

Keypoints (ORB & SIFT)

Objects (YOLO)

🎯 Conclusion

This assignment demonstrates both classical computer vision techniques and modern deep learning approaches, providing a strong foundation for real-world vision applications such as:

Autonomous systems

Image recognition

Surveillance systems

👩‍💻 Author

Maria Nelson
Artificial Intelligence Student
Georgian College
