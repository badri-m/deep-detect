# DEEPDETECT

## Description

DEEPDETECT is a deep learning-based system for detecting deepfake (face-swap) videos. It combines automated face extraction, a hybrid Xception + Bidirectional LSTM model for video classification, and a modern web interface for user-friendly predictions. The project is designed for researchers, content moderators, and anyone interested in video authenticity verification.

---

## Features

- Automated face detection and extraction from videos (MTCNN)
- Deepfake/real video classification using Xception + BiLSTM
- Data augmentation during training
- Two-phase model training (feature extraction, fine-tuning)
- Flask web app for video upload and real-time prediction
- Responsive, modern web UI (HTML/CSS/JS)
- Confidence scoring for predictions
- Error logging during preprocessing

---

## Tech Stack

- **Languages:** Python 3.x, HTML5, CSS3, JavaScript
- **ML/DL:** TensorFlow, Keras, OpenCV, MTCNN, NumPy, scikit-learn
- **Web:** Flask, Werkzeug
- **Frontend:** HTML, CSS (custom, dark theme), JavaScript

---

## Installation

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/Deepdetect.git
cd Deepdetect
```

2. **Create and activate a virtual environment**

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
```

3. **Install dependencies**

```bash
pip install tensorflow keras opencv-python mtcnn numpy scikit-learn flask werkzeug tqdm
```

4. **(Optional) Prepare your dataset**

- Organize videos in `train`, `test`, and `validation` folders under `real` and `fake` categories.

---

## Usage

1. **Preprocess videos to extract faces**

```bash
python preprocess.py
```

2. **Train the model**

```bash
python train_lstm_model.py
```

3. **Run the web application**

```bash
cd web_app
python app.py
```

- Visit `http://127.0.0.1:5000` in your browser.
- Upload a `.mp4` video and click "Analyze Video" to get a prediction.

---

_For more details, see the code and comments in each script. This README reflects only features and usage present in the actual codebase._

- **Vanilla JavaScript** - Drag-and-drop, file handling, and UI interaction

### Model Architecture

- **Xception** - Pretrained CNN for feature extraction
- **Bidirectional LSTM** - Temporal sequence modeling
- **Batch Normalization** - Training stability
- **Dropout** - Regularization to prevent overfitting

---

## 📁 Project Structure

```
Deepdetect/
├── preprocess.py                # Data preprocessing: video → face extraction
├── train_lstm_model.py          # Model training: Xception + BiLSTM pipeline
├── web_app/
│   ├── app.py                   # Flask API and inference server
│   ├── static/
│   │   ├── uploads/             # Uploaded videos (generated at runtime)
│   │   └── css/
│   │       └── style.css        # UI styling
│   └── templates/
│       └── index.html           # Web interface
├── .git/                        # Git version control
└── README.md                    # This file
```

### File Descriptions

| File                  | Purpose                                                                                                                 |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `preprocess.py`       | Extracts frames from videos, detects faces using MTCNN, resizes to 224×224, saves as images organized by split/category |
| `train_lstm_model.py` | Trains Xception+BiLSTM model in two phases: initial training, then fine-tuning with frozen early layers                 |
| `web_app/app.py`      | Flask server handling video upload, inference, face extraction, and API responses                                       |
| `web_app/index.html`  | Frontend with file upload zone, loading animation, and result display                                                   |
| `web_app/style.css`   | Modern dark theme with neon accents, responsive layout, and animations                                                  |

---

## 🚀 Installation

### Prerequisites

- **Python 3.8+** installed on your system
- **pip** package manager
- **GPU (optional but recommended)** - NVIDIA GPU with CUDA for faster training

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/Deepdetect.git
cd Deepdetect
```

### Step 2: Create Virtual Environment

```bash
python -m venv venv
```

**On Windows:**

```bash
venv\Scripts\activate
```

**On macOS/Linux:**

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install tensorflow>=2.10
pip install keras>=2.10
pip install opencv-python
pip install mtcnn
pip install numpy
pip install scikit-learn
pip install flask
pip install werkzeug
```

**Or use a requirements file (create `requirements.txt` if needed):**

```bash
pip install -r requirements.txt
```

### Step 4: Verify Installation

```bash
python -c "import tensorflow; import flask; import cv2; print('✅ All dependencies installed!')"
```

---

## 🔧 Environment Variables

Before running the application, set up the following paths:

Create a `.env` file in the project root (or set system environment variables):

```env
# Data Paths
SOURCE_DIR=D:\data                          # Path to raw video dataset
PROCESSED_DIR=D:\processed_new             # Path to save extracted faces
MODEL_PATH=D:\proj\deepdetect\final_train_model.keras  # Trained model path

# Flask Configuration
UPLOAD_FOLDER=static/uploads                # Where uploaded videos are saved
MAX_CONTENT_LENGTH=52428800                 # Max upload size (50MB in bytes)
FLASK_ENV=development                       # Or 'production'
FLASK_DEBUG=1                               # Set to 0 for production

# Model Configuration
IMG_SIZE=224                                 # Image size for input
SEQ_LENGTH=20                               # Number of frames per sequence
BATCH_SIZE=4                                # Batch size for training
```

**Note:** Update `SOURCE_DIR`, `PROCESSED_DIR`, and `MODEL_PATH` according to your system before running preprocessing or inference.

---

## 💻 Usage

### Phase 1: Data Preprocessing

Organize your video dataset as:

```
D:\data\
├── train\
│   ├── real\ (real video files)
│   └── fake\ (fake/deepfake video files)
├── validation\
│   ├── real\
│   └── fake\
└── test\
    ├── real\
    └── fake\
```

Then run the preprocessing script:

```bash
python preprocess.py
```

**What it does:**

- Creates output directory structure
- Extracts 20 face frames per video
- Detects faces using MTCNN
- Resizes faces to 224×224 pixels
- Saves processed frames to `D:\processed_new`

**Log file:** Check `preprocessing_errors.log` for any issues

### Phase 2: Train the Model

Train the Xception+BiLSTM model:

```bash
python train_lstm_model.py
```

**Training process:**

- **Phase 1 (20 epochs):** Train with frozen base model for feature extraction
- **Phase 2 (35 epochs):** Fine-tune last 80 layers with reduced learning rate
- Automatically saves best models: `xception_phase1.keras`, `xception_final.keras`
- Final model saved as: `deepfake_xception_lstm.keras`

**Expected files after training:**

- `xception_phase1.keras` - Phase 1 best model
- `xception_final.keras` - Phase 2 best model (fine-tuned)
- `deepfake_xception_lstm.keras` - Final production model

### Phase 3: Run Web Application

Start the inference server:

```bash
cd web_app
python app.py
```

**Output:**

```
✅ Model Loaded Successfully!
 * Running on http://127.0.0.1:5000
 * Press CTRL+C to quit
```

### Phase 4: Use the Web Interface

1. Open your browser to: `http://127.0.0.1:5000`
2. Upload a video file (.mp4 format, max 50MB)
3. Click **"Analyze Video"**
4. Wait for AI analysis
5. View prediction results with confidence score

---

## 🔌 API Endpoints

### Inference Endpoint

**POST** `/predict`

Upload a video and get deepfake prediction.

**Request:**

```bash
curl -X POST -F "file=@video.mp4" http://localhost:5000/predict
```

**Response (JSON):**

```json
{
  "prediction": "REAL",
  "confidence": 0.87,
  "confidence_percentage": "87%",
  "risk_level": "LOW"
}
```

**Or if FAKE:**

```json
{
  "prediction": "FAKE",
  "confidence": 0.92,
  "confidence_percentage": "92%",
  "risk_level": "HIGH"
}
```

**Error Response:**

```json
{
  "error": "No faces detected in video.",
  "success": false
}
```

---

## 🏗️ Build & Deployment

### Production Build

#### 1. Export Model to TensorFlow SavedModel Format (for serving)

```bash
python -c "
import tensorflow as tf
model = tf.keras.models.load_model('deepfake_xception_lstm.keras')
model.save('deepfake_model_savedmodel/1')
"
```

#### 2. Docker Deployment (Optional)

Create `Dockerfile`:

```dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "web_app/app.py"]
```

Build and run:

```bash
docker build -t deepdetect:latest .
docker run -p 5000:5000 deepdetect:latest
```

#### 3. Deploy on Cloud (AWS, Google Cloud, Azure)

**AWS EC2 Example:**

```bash
# SSH into instance
ssh -i key.pem ec2-user@your-instance-ip

# Clone repo, install deps, run app
git clone https://github.com/yourusername/Deepdetect.git
cd Deepdetect
pip install -r requirements.txt
python web_app/app.py
```

**For production, use Gunicorn:**

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 web_app.app:app
```

---

## 📊 Model Architecture

### Feature Extraction (Xception)

- **Input:** 224×224×3 RGB images
- **Architecture:** Xception (pre-trained on ImageNet)
- **Output:** 2048-dimensional feature vectors
- **Training:** Phase 1 - Frozen weights, Phase 2 - Fine-tuned last 80 layers

### Temporal Modeling (Bidirectional LSTM)

- **Input:** Sequence of 20 frames (20 × 2048 features)
- **Architecture:**
  - BiLSTM (256 units, dropout=0.4)
  - Batch Normalization
  - Dense (128 units, ReLU activation)
  - Dropout (0.5)
  - Output (1 unit, Sigmoid activation)
- **Output:** Probability (0=Real, 1=Fake)

### Data Augmentation

- Horizontal flip (50% probability)
- Rotation: ±10° (30% probability)
- Gaussian blur 3×3 (30% probability)
- Brightness adjustment 0.8-1.2x (40% probability)

---

## 🐛 Troubleshooting

### Issue: Model Not Loading

```
Error: Model file not found at: D:\proj\deepdetect\final_train_model.keras
```

**Solution:** Update `MODEL_PATH` in `web_app/app.py` to point to your trained model location.

### Issue: No Faces Detected

```
Error: No faces detected in video.
```

**Cause:** Video quality too low or faces too small
**Solution:**

- Ensure video has clear, frontal face shots
- Try video with resolution ≥ 480p
- Minimum face size ~50×50 pixels

### Issue: Out of Memory During Training

```
CUDA out of memory. Tried to allocate...
```

**Solution:**

- Reduce `BATCH_SIZE` from 4 to 2 in `train_lstm_model.py`
- Reduce `SEQ_LENGTH` from 32 to 16
- Use GPU with more VRAM or CPU training (slower)

### Issue: Very Slow Inference

```
Prediction takes 30+ seconds
```

**Solution:**

- Ensure GPU is being used: `tf.test.is_gpu_available()`
- Reduce number of frames extracted
- Use GPU inference with TensorRT optimization

### Issue: Flask App Won't Start

```
Address already in use
```

**Solution:**

```bash
# Linux/macOS
lsof -i :5000
kill -9 <PID>

# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

### Issue: Video Upload Fails

```
413 Request Entity Too Large
```

**Solution:** Increase `MAX_CONTENT_LENGTH` in `web_app/app.py` or compress video.

---

## 🚧 Future Improvements

### Machine Learning

- [ ] **Multi-Class Classification** - Extend to detect specific deepfake types (face-swap, expression transfer, etc.)
- [ ] **Ensemble Models** - Combine multiple architectures (ResNet, EfficientNet, ViT)
- [ ] **Attention Mechanisms** - Add temporal attention layers to focus on suspicious frame regions
- [ ] **3D CNN** - Use 3D convolutions for volumetric temporal analysis
- [ ] **Audio Analysis** - Detect audio-video synchronization anomalies

### Data & Training

- [ ] **Adversarial Training** - Train against adversarial perturbations
- [ ] **Domain Adaptation** - Fine-tune on new deepfake generation techniques
- [ ] **Active Learning** - Semi-supervised training on unlabeled video data
- [ ] **Larger Datasets** - Train on FaceForensics++, DFDC, Deepfake Detection Challenge datasets

### Infrastructure

- [ ] **Real-Time Video Stream Analysis** - Process webcam/RTSP streams live
- [ ] **Batch Processing API** - Analyze multiple videos asynchronously
- [ ] **Model Quantization** - Compress model for mobile/edge deployment
- [ ] **REST API Documentation** - OpenAPI/Swagger integration
- [ ] **Database Integration** - Store predictions and audit logs

### Frontend

- [ ] **Progressive Web App (PWA)** - Offline capability
- [ ] **Detailed Report Generation** - Frame-by-frame analysis visualization
- [ ] **Multiple Language Support** - i18n implementation
- [ ] **Advanced Analytics** - Confidence heatmaps, temporal plots
- [ ] **User Authentication** - Role-based access control

### DevOps & Monitoring

- [ ] **CI/CD Pipeline** - GitHub Actions for automated testing and deployment
- [ ] **Model Monitoring** - Drift detection and performance tracking
- [ ] **Logging & Analytics** - ELK stack for request/error logging
- [ ] **Health Checks** - Endpoint monitoring and alerting
- [ ] **Containerization** - Kubernetes deployment manifests

---

## 📝 License

This project is licensed under the **MIT License**. See the LICENSE file for details.

```
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software.
```

---

## 👤 Author

**[Your Name Here]**

- GitHub: [@yourprofile](https://github.com/yourprofile)
- Email: your.email@example.com
- LinkedIn: [Your Profile](https://linkedin.com/in/yourprofile)

---

## 📚 References & Resources

### Papers & Research

- **FaceForensics++**: A Learning to Detect Manipulated Facial Images ([Paper](https://arxiv.org/abs/1901.08971))
- **Xception: Deep Learning with Depthwise Separable Convolutions** ([Paper](https://arxiv.org/abs/1610.02357))
- **Understanding LSTM Networks**: ([Blog](https://colah.github.io/posts/2015-08-Understanding-LSTMs/))

### Datasets

- [FaceForensics++](https://github.com/ondyari/FaceForensics)
- [Deepfake Detection Challenge (DFDC)](https://www.kaggle.com/c/deepfake-detection-challenge)
- [TIMIT Deepfake + Bonafide (DFDC)](https://www.usenix.org/conference/usenixsecurity20)

### Tools & Libraries

- [TensorFlow Documentation](https://www.tensorflow.org/)
- [MTCNN GitHub](https://github.com/ipazc/mtcnn)
- [OpenCV Tutorials](https://docs.opencv.org/)
- [Flask Documentation](https://flask.palletsprojects.com/)

### Community

- [Papers With Code - Deepfake Detection](https://paperswithcode.com/task/deepfake-detection)
- [Hugging Face Models](https://huggingface.co/models?task=video-classification)

---

## ❓ FAQ

**Q: Can this detect all types of deepfakes?**  
A: DEEPDETECT is trained primarily on face-swap and expression-transfer deepfakes. Detection accuracy may vary for other synthesis methods (e.g., full-face generation).

**Q: What video formats are supported?**  
A: Currently supports `.mp4`. Other formats can be added by modifying the file upload handler.

**Q: How long does inference take?**  
A: Typically 5-15 seconds per video (depends on length, hardware, and face detection complexity).

**Q: Can I use this model for commercial purposes?**  
A: Yes, under MIT License. Ensure proper attribution and review licensing terms for pretrained Xception weights.

**Q: How can I improve detection accuracy?**  
A: Train on larger, diverse datasets (FaceForensics++, DFDC); use ensemble models; apply adversarial training; experiment with different architectures (ViT, 3D CNN).

---

## 📞 Support & Contributing

Found a bug? Have a feature request? **Open an issue** on GitHub!

**Contributing:**

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

**Last Updated:** April 2026  
**Status:** Active Development ✅

---

_DEEPDETECT: Making the Internet Safer, One Frame at a Time._
