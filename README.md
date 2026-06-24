# MediaPipe Pose Estimation: Bicep Curl Counter

This project is an interactive computer vision application that tracks human body poses in real-time to count bicep curls. It leverages [MediaPipe](https://google.github.io/mediapipe/) for robust pose estimation and [OpenCV](https://opencv.org/) for capturing video feeds and drawing visual overlays.

## Features
- **Real-Time Pose Detection**: Utilizes a webcam to detect your body's landmarks.
- **Angle Calculation**: Dynamically computes the angle between your shoulder, elbow, and wrist to determine the arm's extension.
- **Automatic Curl Counter**: Keeps track of your repetitions based on the angle (transitions between the "up" and "down" stages of a curl).
- **On-Screen Display**: Renders the current rep count, the stage of the curl, and skeleton connections overlay directly on the video feed.

## Prerequisites
Before running the Jupyter Notebook, make sure you have the required libraries installed.

```bash
pip install mediapipe opencv-python numpy
```

## How It Works
1. **Make Detections**: The application opens your webcam and processes the frames using `mp.solutions.pose`.
2. **Determine Joints**: It specifically extracts the coordinates for the `LEFT_SHOULDER`, `LEFT_ELBOW`, and `LEFT_WRIST`.
3. **Calculate Angles**: A custom function uses trigonometry (`np.arctan2`) to calculate the angle at the elbow joint.
4. **Count Curls**: 
   - If the angle > 160 degrees, the arm is fully extended (Stage: "down").
   - If the angle < 30 degrees and the previous stage was "down", it counts as a successful curl (Stage: "up") and increments the counter.

## Usage
1. Clone this repository.
2. Open `Media Pipe Pose.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
3. Run the cells sequentially.
4. When the video window opens, step back so your upper body (shoulder, elbow, wrist) is clearly visible to the camera.
5. Start doing bicep curls!
6. Press `q` to exit the video feed.

## Dependencies
- Python 3.x
- OpenCV (`cv2`)
- MediaPipe (`mediapipe`)
- NumPy (`numpy`)
