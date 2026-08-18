# Age and Gender Estimation

A Deep Learning based **Real-Time Age and Gender Estimation** project that analyzes faces from a webcam and predicts the estimated age and gender of the detected person.

## Project Overview

This project uses a pretrained Deep Learning model based on **Wide ResNet** to perform age and gender estimation from facial images.

The application captures frames from a webcam, detects faces, processes the facial region, and uses the trained model to estimate the person's age and gender.

## How It Works

```text
Webcam
   ↓
Capture Video Frame
   ↓
Detect Face
   ↓
Preprocess Face Image
   ↓
Wide ResNet Deep Learning Model
   ↓
Age & Gender Prediction
   ↓
Display Result
```

## Technologies Used

* Python
* Deep Learning
* Wide ResNet
* OpenCV
* NumPy
* Keras / TensorFlow
* Computer Vision

## Features

* Real-time webcam processing
* Face detection
* Age estimation
* Gender estimation
* Pretrained Deep Learning model
* Real-time prediction display

## Project Structure

```text
Age-and-Gender-Estimation/
│
├── pretrained_models/
│   └── Pretrained model files
│
├── realtime_demo.py
├── wide_resnet.py
├── requirements.txt
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/krishnaik06/Gender-Recognition-and-Age-Estimator.git
```

Move into the project directory:

```bash
cd Gender-Recognition-and-Age-Estimator
```

Create a virtual environment:

```bash
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### macOS/Linux

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Run the Project

Start the real-time demo:

```bash
python realtime_demo.py
```

Make sure your computer has a working webcam.

The application will capture video from the webcam and display the estimated age and gender for detected faces.

## Deep Learning Model

The project uses a pretrained **Wide ResNet** model for age and gender estimation.

The pretrained model files are included in the `pretrained_models` directory.

The model processes facial images and produces predictions for:

* Estimated age
* Estimated gender

## Applications

Age and gender estimation can be used as a demonstration of computer vision and facial analysis techniques.

Possible applications include:

* Human-computer interaction
* Demographic analysis
* Computer vision research
* Interactive camera applications
* AI and Deep Learning demonstrations

## Learning Objectives

This project is useful for learning:

* Computer Vision
* Deep Learning
* Face Detection
* Image Processing
* OpenCV
* Neural Networks
* Pretrained Models
* Real-Time AI Applications

## Future Improvements

* Improve prediction accuracy
* Add support for image and video files
* Add a web interface
* Display prediction confidence
* Optimize the model for faster inference
* Deploy the application as a web service

## Author

This project is based on the original repository by **Krish Naik**.

Original Repository:

https://github.com/krishnaik06/Gender-Recognition-and-Age-Estimator

## License

This project is intended for educational and learning purposes.
