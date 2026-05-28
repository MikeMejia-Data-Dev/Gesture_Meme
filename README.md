# 🎭 AI Meme Detector

A real-time computer vision application built with Python, OpenCV, and MediaPipe that detects facial expressions and hand gestures using AI-powered landmark tracking. The system recognizes meme-inspired poses and dynamically displays meme images based on user interactions.

---

# 🚀 Features

- Real-time webcam processing
- Face landmark detection
- Hand tracking and finger recognition
- Gesture-based meme detection
- Adaptive facial calibration system
- Smooth prediction buffering
- Dynamic meme visualization
- Lightweight and fast execution

---

# 🧠 Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenCV | Camera access and image processing |
| MediaPipe | AI face and hand landmark detection |
| NumPy | Mathematical operations |
| Math | Distance calculations |
| Collections | Detection buffering |

---

# 📸 Supported Meme Detections

| Detection | Description |
|---|---|
| Tongue Detection | Detects tongue-out facial expression |
| Eyebrow Raise | Detects surprised/raised eyebrow expression |
| Sonic Pose | Detects both hands above the face |
| Cristiano Pose | Detects hand near mouth gesture |
| Rat Gesture | Detects specific finger configuration |
| Face Gesture | Detects both open hands near face |

---

# 🏗️ Project Architecture

```text
Webcam
   ↓
OpenCV Frame Capture
   ↓
MediaPipe AI Models
   ↓
Face & Hand Landmarks
   ↓
Custom Gesture Detection Logic
   ↓
Meme Classification
   ↓
Dynamic Meme Display
```

---

# 📂 Project Structure

```text
project/
│
├── main.py
├── cristiano.png
├── gato1.png
├── perro.jpeg
├── rata.jpeg
├── Sonic.jpeg
├── cara.jpeg
└── README.md
```

---

# ⚙️ Installation

## 1. Clone the repository

```bash
git clone https://github.com/your-username/ai-meme-detector.git
cd ai-meme-detector
```

---

## 2. Create virtual environment

### Windows

```bash
python -m venv .venv
```

Activate:

```bash
.\.venv\Scripts\activate
```

---

### Linux / Mac

```bash
python3 -m venv .venv
source .venv/bin/activate
```

---

# 📦 Install Dependencies

```bash
pip install opencv-python mediapipe numpy
```

---

# ▶️ Run the Project

```bash
python main.py
```

---

# 🎮 How It Works

1. The webcam captures video frames in real time.
2. MediaPipe detects face and hand landmarks using pretrained ML models.
3. The system calibrates the user’s neutral face.
4. Custom geometric rules analyze gestures and expressions.
5. A meme image is displayed based on the detected gesture.

---

# 🧩 Core Concepts Used

- Computer Vision
- Real-Time Image Processing
- Face Landmark Detection
- Hand Tracking
- Gesture Recognition
- Geometric Analysis
- AI-Assisted Detection
- Temporal Smoothing

---

# 🤖 Does This Project Use AI?

Yes.

This project uses pretrained Machine Learning models from MediaPipe for:

- Face landmark detection
- Hand landmark detection
- Tracking facial features

The gesture interpretation logic is rule-based and built using geometric calculations.

---

# 📈 Future Improvements

- Train custom gesture classification models
- Add more meme categories
- Implement emotion recognition
- Add sound effects
- Create a GUI interface
- Add multiplayer support
- Deploy as a web application

---

# 🖥️ Example Workflow

```text
Raise eyebrows
      ↓
Face landmarks detected
      ↓
Gesture classified
      ↓
"perro.jpeg" displayed
```

---

# 🔥 Performance

- Real-time processing (~30 FPS)
- Lightweight execution
- No GPU required
- Works with standard webcams

---

# 📚 Learning Outcomes

This project demonstrates practical knowledge of:

- Python programming
- OpenCV
- MediaPipe
- AI-assisted applications
- Human-computer interaction
- Gesture recognition systems
- Real-time video processing

---

# 👨‍💻 Author

Developed as a computer vision and AI interaction project using Python, OpenCV, and MediaPipe.

---

# 📄 License

This project is open-source and available under the MIT License.