# YOLOv8 Object Detection Web Application

A comprehensive object detection system built with YOLOv8 and Flask, featuring web interface for video processing, image analysis, and real-time webcam detection.

## Features

- **Web Interface**: User-friendly Flask web application for easy access
- **Video Detection**: Upload and process video files for object detection
- **Image Detection**: Analyze static images for objects
- **Webcam Support**: Real-time object detection using webcam feed
- **YOLOv8 Integration**: State-of-the-art object detection using Ultralytics YOLOv8
- **Multiple Output Formats**: Supports various video and image formats

## Project Structure

```
YoloV8ObjectDetection/
├── Flask_YOLOv8_Web/          # Main Flask web application
│   ├── app.py                  # Flask application entry point
│   ├── YOLO_Video.py           # Video processing with YOLOv8
│   ├── templates/              # HTML templates
│   │   ├── index.html
│   │   ├── VideoHTML.html
│   │   └── WebcamHTML.html
│   └── static/                 # Static files (CSS, JS, uploads)
├── Running_YOLOv8_Images/      # Image detection scripts
├── Running_YOLOv8_Videos/      # Video detection scripts
├── Running_YOLOv8_Webcam/      # Webcam detection scripts
├── Images/                     # Sample images
├── Videos/                     # Sample videos
├── YOLO-Weights/               # YOLOv8 model weights
└── requirements.txt            # Python dependencies
```

## Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/scorpionTaj/YoloV8ObjectDetection.git
   cd YoloV8ObjectDetection
   ```

2. **Create a virtual environment:**

   ```bash
   python -m venv venv
   venv\Scripts\activate  # On Windows
   ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Download YOLOv8 weights:**
   The project includes `yolov8n.pt` in the `YOLO-Weights/` directory. If you need other weights, download them from the Ultralytics website.

## Usage

### Running the Web Application

1. Navigate to the Flask app directory:

   ```bash
   cd Flask_YOLOv8_Web
   ```

2. Run the Flask application:

   ```bash
   python app.py
   ```

3. Open your browser and go to `http://localhost:5000`

### Features Available:

- **Home Page**: Upload video files for object detection
- **Webcam Page**: Real-time object detection using your webcam
- **Video Processing**: Automatic detection and annotation of objects in uploaded videos

### Standalone Scripts

The project also includes standalone scripts for different use cases:

- `Running_YOLOv8_Images/YOLOv8_test_Img.py` - Process images
- `Running_YOLOv8_Videos/YOLOv8_test_Vid.py` - Process videos
- `Running_YOLOv8_Webcam/YOLOv8_Webcam.py` - Webcam detection

## Object Detection Classes

The system can detect 80 different object classes including:

- People (person)
- Vehicles (car, truck, bus, motorcycle, bicycle)
- Animals (dog, cat, bird, horse, etc.)
- Household items (chair, table, bottle, etc.)
- And many more...

## Requirements

- Python 3.8+
- CUDA-compatible GPU (recommended for better performance)
- Webcam (for webcam detection feature)

## Dependencies

- ultralytics (YOLOv8)
- torch (PyTorch)
- opencv-python (OpenCV)
- Flask (Web framework)
- flask-wtf (Flask forms)
- numpy (Numerical computing)
- matplotlib (Plotting)

## Configuration

- **Model Weights**: Located in `YOLO-Weights/yolov8n.pt`
- **Upload Folder**: `Flask_YOLOv8_Web/static/files/`
- **Output Videos**: Saved as `output.avi` in respective directories

## Troubleshooting

1. **CUDA Issues**: If you encounter CUDA-related errors, ensure you have compatible NVIDIA drivers and CUDA toolkit installed.

2. **Missing Dependencies**: Run `pip install -r requirements.txt` to ensure all dependencies are installed.

3. **Webcam Not Working**: Ensure your webcam is properly connected and not being used by other applications.

4. **Video Processing Slow**: Consider using a GPU-enabled environment for faster processing.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open-source. Please check the license file for more details.

## Acknowledgments

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) for the object detection model
- [Flask](https://flask.palletsprojects.com/) for the web framework
- [OpenCV](https://opencv.org/) for computer vision utilities
