# IDM-VTON: Virtual Try-On Web Application

## Overview

IDM-VTON is an AI-based virtual try-on system that allows users to visualize how a clothing item would look on a person without physically wearing it.
The system uses diffusion-based generative models to realistically align and render garments on human images.

This project demonstrates the use of deep learning and computer vision techniques for fashion technology and e-commerce applications.

---

## Features

* Virtual try-on of clothing on a person image
* Realistic garment alignment and rendering
* Image preprocessing using pose estimation and human parsing
* Web interface for user interaction
* AI-based generative model for clothing transfer

---

## Tech Stack

* Python
* PyTorch
* Stable Diffusion
* OpenPose
* DensePose
* ONNX Runtime
* Gradio (for web interface)

---

## Project Structure

```
IDM-VTON
│
├── src/                 # Core model and pipeline code
├── ckpt/                # Pretrained model weights (not included in repo)
├── app.py               # Web interface using Gradio
├── inference.py         # Model inference script
├── requirements.txt     # Python dependencies
└── README.md
```

---

## Installation

Clone the repository:

```
git clone https://github.com/Harsh-jha23/IDM-VTON.git
cd IDM-VTON
```

Create environment:

```
conda create -n idm python=3.10
conda activate idm
```

Install dependencies:

```
pip install -r requirements.txt
```

---

## Download Pretrained Models

The pretrained models are not included due to GitHub size limits.

Download the required checkpoints and place them in the following folder:

```
ckpt/
```

Example structure:

```
ckpt/
 ├── densepose/
 ├── humanparsing/
 ├── image_encoder/
 ├── ip_adapter/
 └── openpose/
```

---

## Run the Application

```
python app.py
```

Then open the generated local URL in your browser.

---

## Applications

* Fashion e-commerce
* Virtual fitting rooms
* Online clothing retail
* AI-driven fashion technology

---

## Future Improvements

* Real-time inference optimization
* Mobile deployment
* Multi-garment try-on
* Improved garment segmentation

---

## Author

Harsh Kumar 
