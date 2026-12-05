# 🚨 Car Accident Detection using YOLOv4

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)
![YOLOv4](https://img.shields.io/badge/YOLOv4-OpenCV_DNN-5C3EE8?logo=opencv&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A vehicle accident detection application using **YOLOv4** via OpenCV's DNN module. Users can select any traffic image through a GUI file picker (	kinter), and the script automatically downloads required YOLOv4 configuration/weights if they are not already present locally.

![Sample Accident Input](accident.jpg)

## ✨ Features
- Automated download of yolov4.cfg, yolov4.weights, and coco.names on first run
- Interactive image upload dialog via 	kinter
- Object detection using cv2.dnn.readNet and Matplotlib/OpenCV visualization

## 🛠️ Project Structure
`	ext
Car-Accident-Detection-YOLO/
├── accdnt.py            # Main YOLOv4 detection script
├── yolov4.cfg           # YOLOv4 network configuration
├── coco.names           # COCO class labels
├── accident.jpg         # Sample test image
├── requirements.txt     # Python dependencies
└── LICENSE              # MIT License
`

> **Note:** yolov4.weights (~246 MB) is excluded from Git due to GitHub's 100 MB file limit. Running python accdnt.py downloads it automatically.

## 🚀 Getting Started
`ash
git clone https://github.com/tabasam409/Car-Accident-Detection-YOLO.git
cd Car-Accident-Detection-YOLO
pip install -r requirements.txt
python accdnt.py
`

## 👤 Author
**Tabasam Imdad** — [GitHub](https://github.com/tabasam409)
