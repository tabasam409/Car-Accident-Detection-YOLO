# 🚨 Car Accident Detection using YOLOv4

## Description
A real-time car accident detection system using YOLOv4 object detection model. The system analyzes images to detect vehicle accidents using deep learning and computer vision techniques.

## Technologies Used
- Python
- YOLOv4 (Darknet)
- OpenCV
- NumPy

## How to Run
1. Clone the repository:
   ```
   git clone https://github.com/tabasam409/Car-Accident-Detection-YOLO.git
   cd Car-Accident-Detection-YOLO
   ```
2. Install dependencies:
   ```
   pip install opencv-python numpy
   ```
3. Download YOLOv4 weights (246MB) from [here](https://github.com/AlexeyAB/darknet/releases/download/darknet_yolo_v3_optimal/yolov4.weights) and place in the project folder.

4. Run the detection:
   ```
   python accdnt.py
   ```

## Project Structure
- `accdnt.py` - Main detection script
- `yolov4.cfg` - YOLOv4 configuration file
- `coco.names` - COCO dataset class names
- `accident.jpg`, `accident1.webp`, `accident2.jpg` - Test images

> **Note:** `yolov4.weights` is not included due to GitHub file size limits (246MB). Download separately.

## Author
**tabasam409**
