# 👁️ AuthEye — On-Device Deepfake Face Detector

AI-powered deepfake detection app for iOS and Android. Analyses faces in photos in real time using on-device machine learning — no data ever leaves your device.

[![App Store](https://img.shields.io/badge/App%20Store-iOS-black)](https://apps.apple.com/app/autheye)
[![PyTorch](https://img.shields.io/badge/PyTorch-EfficientNet--Lite0-red)](https://pytorch.org)
[![TFLite](https://img.shields.io/badge/TFLite-INT8-blue)](https://tensorflow.org/lite)
[![Flutter](https://img.shields.io/badge/Flutter-iOS%20%26%20Android-cyan)](https://flutter.dev)

> ⚠️ This repository contains no source code — AuthEye is a proprietary app.
> Full source code (Flutter app + ML training pipeline) is maintained in a private repository.

---

## 📊 Model Performance

| Metric | Value |
|---|---|
| Validation Accuracy | 97.2% |
| Precision | 97.3% |
| Recall | 97.0% |
| F1 Score | 97.2% |
| Validation Set | 261,588 images (exactly 50/50 balanced) |
| Training Dataset | 1,583,727 images across 15 datasets |
| Model Size (float32) | 12.9 MB |
| Model Size (INT8) | 4.0 MB (3.2x reduction) |

---

## 🧠 What It Does

In a world where AI-generated faces are indistinguishable from real ones, AuthEye gives you the power to verify what you are seeing. Whether checking a profile photo, verifying an image online, or protecting yourself from fraud — AuthEye gives you an instant, private answer.

The app analyses every detected face independently and shows:
- REAL / FAKE / UNCLEAR verdict per face
- Confidence percentage
- Colour-coded bounding boxes on each detected face
- Multi-face summary for group photos

---

## 🏗️ ML Pipeline

```
Training Data (1.58M images, 15 datasets)
    ↓ PyTorch — EfficientNet-Lite0
Training (Run 5 — 15 epochs, MPS)
    ↓ litert-torch
autheye.tflite (float32, 12.9MB)
    ↓ TFLite Calibrator API (INT8, 200 calibration images)
autheye_int8.tflite (INT8, 4.0MB)
    ↓ tflite_flutter
On-device inference (iOS & Android)
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| Model Architecture | EfficientNet-Lite0 (3.37M parameters) |
| Training Framework | PyTorch |
| Export | litert-torch (PyTorch → TFLite) |
| Quantization | TFLite Calibrator API — INT8 dynamic range |
| Face Detection | Google ML Kit |
| Inference Runtime | TFLite via tflite_flutter |
| App Framework | Flutter (iOS + Android) |
| Inference | Test-Time Augmentation — 3 views averaged per face |

---

## 📦 Training Dataset

1,583,727 images across 15 datasets covering:

| Category | Datasets |
|---|---|
| Real faces | FFHQ, CelebA, VGGFace2, UTKFace, CelebA-HQ, AffectNet, EasyPortrait, UCF Selfies + more |
| GAN fakes | StyleGAN2, DeepFake-StyleGAN |
| Video deepfakes | CelebDF v2, FaceForensics++ |
| Text-to-image fakes | SFHQ-T2I (DALL-E 3, Stable Diffusion XL, Flux — 2024) |
| Face-swap fakes | DeepFakeFace (inpainting, insight, text2img, wiki) |

---

## 🔑 Key Engineering Decisions

- **On-device only** — ML Kit face detection + TFLite inference runs entirely on device. Zero network calls during analysis.
- **INT8 quantization** — 3.2x size reduction (12.9MB → 4.0MB) via post-training dynamic range quantization with 200-image CelebA calibration set.
- **litert-torch export** — direct PyTorch → TFLite conversion via MLIR without ONNX intermediate. Avoids LLVM conflicts between torch and tensorflow by running quantization in an isolated subprocess.
- **Test-Time Augmentation** — each face analysed across 3 augmented views (original + horizontal flip + 90% centre crop). Softmax probabilities averaged for more stable predictions.
- **Three-tier verdict system** — FAKE (>70% confidence), REAL (>55% confidence), UNCLEAR (between) — prevents overconfident wrong answers on borderline images.
- **Inference hardening** — 800px → 512px two-tier memory fallback, per-face error isolation, edge margin filter (5%), IoU overlap filter (30%), minimum face size filter (6%).
- **WeightedRandomSampler** — handles 1.42:1 real:fake class imbalance during training, ensuring 50/50 batch distribution.

---

## 📱 App Features

- Real-time multi-face detection and analysis
- Colour-coded bounding boxes (green = REAL, red = FAKE, orange = UNCLEAR)
- Per-face confidence percentages
- Multi-face summary ("3 faces • 2 real • 1 fake")
- Camera and gallery support
- No account required — works fully offline
- Coming soon: Voice cloning detection, Video deepfake detection, AI Audio detection (PRO)

---

## 🔒 Privacy

All processing happens locally on your device. No photos are uploaded, stored, or transmitted anywhere. No account required. No analytics on image content.

---

## 👤 Author

**Mathew Prasanth, P.E.**
AI/ML Engineer | U.S. Licensed Professional Engineer
[LinkedIn](https://www.linkedin.com/in/mathewprasanth/)

*AWS Certified ML Specialty · AWS Cloud Practitioner*
