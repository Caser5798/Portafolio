---
layout: default
title: Research and Computer Vision
description: Projects in computer vision, human–computer interaction and applied machine learning.
permalink: /research/
---

[Portfolio home]({{ '/' | relative_url }}) · [Repository](https://github.com/Caser5798/Portafolio)

# Research and Computer Vision

Projects in computer vision, human–computer interaction and applied machine learning.

<h2 id="iris-lsm">IRIS | Mexican Sign Language Recognition</h2>

**Thesis project · Windows desktop prototype**

Built a webcam-based recognizer for fingerspelling and selected gestures in Mexican Sign Language (LSM). The prototype handles static hand poses and motion sequences, builds on-screen text, and can read it aloud. Confirmed corrections can be used to train and evaluate a candidate model before it replaces the active version.

**Stack** · Python, OpenCV, MediaPipe, scikit-learn, Tkinter

<h2 id="iris-motion-capture">IRIS Integrated | Motion Capture for a Unity Avatar</h2>

**Windows integration prototype**

Developed a camera pipeline that tracks body pose, hands, and facial movements for a Unity humanoid avatar. A C# launcher coordinates the capture, recognition, and avatar components so they can run from a single desktop entry point.

**Stack** · Python, C#, Unity, OpenCV, MediaPipe

<h2 id="iris-facial">IRIS Facial | Local Face Verification and Depth Mapping</h2>

**Computer vision prototype · Windows desktop**

Designed a guided enrollment flow with frontal and side views. The app aligns the face for one-to-one verification with OpenCV SFace and combines the 478 estimated facial references across the three views to build a 10,000-point XYZ surface. It displays a relative depth map and stores the profile encrypted on the device. Verification opens a demonstration session within the app.

**Stack** · Python, OpenCV SFace, MediaPipe, NumPy, Tkinter, Windows DPAPI

<h2 id="iris-dataset">IRIS | Capture and Dataset Pipeline</h2>

**Research tooling · Computer vision and data preparation**

Built capture and preparation tools for 13,193 still images and 1,620 motion clips with accompanying structured metadata. The pipeline records landmarks, joint angles, timing, and capture quality indicators to support review, preprocessing, and repeatable training experiments.

**Stack** · Python, OpenCV, MediaPipe, NumPy

<h2 id="food-classification">Food Image Classification</h2>

**Academic computer vision project**

Trained and evaluated image classifiers for three food categories using separate training and test datasets. Experimented with convolutional networks, ResNet50 transfer learning, and regularization.

**Stack** · Python, TensorFlow, Keras, ResNet50
