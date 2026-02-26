# 🧠 Convolutional Neural Networks from Scratch — CIFAR-10

A **single, self-contained Jupyter notebook** that teaches Convolutional Neural Networks (CNNs) from the ground up using the CIFAR-10 dataset and **PyTorch**.

> Built for beginners who want to understand *why* CNNs work, not just *how* to run them.

---

## 🎯 What You'll Learn

| # | Topic | Highlights |
|---|-------|-----------|
| 1 | **Introduction** | Image classification, why CIFAR-10, MLP limitations |
| 2 | **Environment Setup** | Imports, seeds, GPU/CPU detection |
| 3 | **CIFAR-10 Dataset** | Load, explore, visualize samples, understand image shape |
| 4 | **MLP Baseline** | Intentional ~53% failure — *why* fully-connected networks struggle with images |
| 5 | **CNN Intuition** | Convolutions, kernels, feature maps, pooling, weight sharing (pure Markdown) |
| 6 | **First CNN** | Conv → ReLU → Pool ×2 + FC — every layer explained |
| 7 | **Training Pipeline** | Explicit training loop with loss, train acc, test acc per epoch |
| 8 | **Evaluation** | Overall + per-class accuracy with visual bar charts |
| 9 | **Visualizations** | First-layer filters + feature maps from both conv layers |
| 10 | **Overfitting** | Training curves, data augmentation, Dropout, before/after comparison |
| 11 | **Experiments** | What helped, what didn't, common beginner mistakes |
| 12 | **Summary** | Key takeaways, real-world CNN applications, next steps |

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.8+**
- **PyTorch ≥ 2.0** and **torchvision ≥ 0.15**

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/cnns.git
cd cnns

# (Optional) Create a virtual environment
python -m venv venv
source venv/bin/activate   # Linux / macOS
venv\Scripts\activate      # Windows

# Install dependencies
pip install -r requirements.txt
```

### Run the Notebook

```bash
jupyter notebook cnn_cifar10_tutorial.ipynb
```

CIFAR-10 will be **downloaded automatically** on first run into a `data/` directory (already in `.gitignore`).

---

## 📂 Repository Structure

```
cnns/
├── cnn_cifar10_tutorial.ipynb   # The complete tutorial notebook
├── requirements.txt             # Python dependencies
├── LICENSE                      # MIT License
├── .gitignore                   # Ignores data/, checkpoints, OS files
└── README.md                    # You are here
```

---

## 🧑‍🏫 Teaching Philosophy

- **Concepts before code** — every section starts with Markdown explanations
- **Intentional failure** — the MLP baseline shows *why* we need CNNs
- **No magic** — training loops are fully explicit, no helper libraries
- **See what the model sees** — filter and feature-map visualizations
- **Learn from mistakes** — overfitting is demonstrated, then fixed

---

## 🛠️ Tech Stack

- **PyTorch** — model building & training
- **torchvision** — CIFAR-10 dataset & transforms
- **matplotlib** — all visualizations
- **NumPy** — numerical utilities

> *No PyTorch Lightning, no fastai, no hidden abstractions.*

---

## 📌 Next Steps

After completing this notebook, consider exploring:

- 🏗️ **Deeper architectures** — VGG, ResNet, DenseNet
- ⚡ **Batch Normalization** — faster, more stable training
- 📉 **Learning rate schedulers** — better convergence
- 🎯 **CIFAR-100** — same images, 100 classes
- 🔄 **Transfer Learning** — pretrained ImageNet models
- 🎯 **Object Detection** — YOLO, Faster R-CNN

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## ⭐ Support

If you found this helpful, please **star the repo** — it helps others discover this resource!
