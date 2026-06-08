# 🧠 Deep Learning Specialization — Coursera (DeepLearning.AI)

> **Instructor:** Andrew Ng &nbsp;|&nbsp; **Platform:** Coursera &nbsp;|&nbsp; **Status:** ✅ All 5 Courses Complete

Implementation of all graded assignments from the [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning) by Andrew Ng and DeepLearning.AI. Covers everything from building neural networks from scratch with NumPy to sequence models with attention mechanisms.

📜 **[View Certificate](#)** ← *(replace with your Coursera certificate link)*

---

## 📁 Repository Structure

```
deep-learning-specialization/
│
├── course1-neural-networks-and-deep-learning/
│   ├── week2/   → Logistic Regression as a Neural Network
│   ├── week3/   → Shallow Neural Network
│   └── week4/   → Deep Neural Network (step-by-step + application)
│
├── course2-improving-deep-neural-networks/
│   ├── week1/   → Initialization, Regularization, Gradient Checking
│   ├── week2/   → Optimization Methods (Adam, RMSProp, Momentum)
│   └── week3/   → TensorFlow Introduction + Hyperparameter Tuning
│
├── course3-structuring-ml-projects/
│   └── key-learnings.md   → Case study notes (no programming assignments)
│
├── course4-convolutional-neural-networks/
│   ├── week1/   → Convolution Model Step-by-Step + Application
│   ├── week2/   → ResNets + Transfer Learning with MobileNet
│   ├── week3/   → Object Detection with YOLO
│   └── week4/   → Face Recognition + Neural Style Transfer
│
└── course5-sequence-models/
    ├── week1/   → RNNs, Character-Level Language Model
    ├── week2/   → Word Embeddings, Emojify
    ├── week3/   → Neural Machine Translation, Trigger Word Detection
    └── week4/   → Transformers + Attention Mechanism
```

---

## 📚 Course Breakdown

### Course 1 — Neural Networks and Deep Learning
> *Build neural networks from scratch using NumPy. Understand the mathematical foundations of forward and backward propagation.*

| Week | Assignment | Key Concepts |
|------|-----------|--------------|
| Week 2 | Logistic Regression as a Neural Network | Binary classification, sigmoid, gradient descent |
| Week 3 | Planar Data Classification | 1-hidden-layer NN, tanh/ReLU activations |
| Week 4 | Deep Neural Network — Step by Step | L-layer NN, vectorized backprop |
| Week 4 | Deep Neural Network — Application | Cat vs non-cat image classifier |

---

### Course 2 — Improving Deep Neural Networks: Hyperparameter Tuning, Regularization and Optimization
> *Learn the "black magic" of tuning DNNs — regularization, batch normalization, and advanced optimizers.*

| Week | Assignment | Key Concepts |
|------|-----------|--------------|
| Week 1 | Initialization | Zero, random, He initialization comparison |
| Week 1 | Regularization | L2 regularization, dropout |
| Week 1 | Gradient Checking | Numerical gradient verification |
| Week 2 | Optimization Methods | Mini-batch GD, Momentum, RMSProp, Adam |
| Week 3 | TensorFlow Introduction | TF 2.x basics, hyperparameter tuning |

---

### Course 3 — Structuring Machine Learning Projects
> *Case-study based course. No programming assignments. Notes on error analysis, data strategy, and ML project structuring.*

Key frameworks covered: Orthogonalization, satisficing vs optimizing metrics, avoidable bias analysis, error analysis on misclassified examples, train/dev/test distribution strategy, transfer learning decision framework, and end-to-end deep learning trade-offs.

→ See [`course3-structuring-ml-projects/key-learnings.md`](./course3-structuring-ml-projects/key-learnings.md)

---

### Course 4 — Convolutional Neural Networks
> *From convolution filters to YOLO object detection and neural style transfer — covering the full CNN landscape.*

| Week | Assignment | Key Concepts |
|------|-----------|--------------|
| Week 1 | Convolution Model Step-by-Step | Conv, pool layers from scratch |
| Week 1 | Convolution Model Application | CNN for image classification |
| Week 2 | ResNets | Skip connections, identity/conv blocks |
| Week 2 | Transfer Learning with MobileNet | Fine-tuning pretrained models |
| Week 3 | Car Detection with YOLO | Object detection, IoU, anchor boxes, NMS |
| Week 4 | Face Recognition | FaceNet, Siamese networks, triplet loss |
| Week 4 | Neural Style Transfer | Content/style cost, gram matrix |

---

### Course 5 — Sequence Models
> *RNNs, LSTMs, GRUs through to the Transformer architecture and attention mechanism.*

| Week | Assignment | Key Concepts |
|------|-----------|--------------|
| Week 1 | Building RNN Step-by-Step | Vanilla RNN, BPTT |
| Week 1 | Dinosaur Island | Character-level language model |
| Week 2 | Operations on Word Vectors | Word embeddings, cosine similarity, debiasing |
| Week 2 | Emojify | Sentiment classification with GloVe embeddings |
| Week 3 | Neural Machine Translation | Seq2seq + attention mechanism |
| Week 3 | Trigger Word Detection | 1D convolutions, GRU for audio |
| Week 4 | Transformers | Self-attention, multi-head attention, positional encoding |

---

## 🛠 Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python 3.x |
| DL Frameworks | TensorFlow 2.x, Keras |
| Scientific Computing | NumPy, SciPy |
| Data Handling | Pandas, h5py |
| Visualization | Matplotlib |
| Environment | Jupyter Notebook |

---

## 🚀 Running the Notebooks

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/deep-learning-specialization.git
cd deep-learning-specialization

# Install dependencies
pip install numpy matplotlib tensorflow keras pandas h5py jupyter

# Launch Jupyter
jupyter notebook
```

> **Note:** Datasets used in assignments are either included in the `/datasets` subfolder of each week or sourced from the Coursera assignment environment. Some notebooks may require the original Coursera-provided helper files (`dnn_utils.py`, `cnn_utils.py`, etc.) which are included alongside each notebook.

---

## 📌 Key Takeaways

- Built complete neural networks from scratch using only NumPy — no high-level framework abstractions — to develop a ground-level understanding of forward pass, backward pass, and gradient descent
- Implemented regularization techniques (L2, dropout) and advanced optimizers (Adam, RMSProp) and validated their effect on training dynamics empirically
- Applied transfer learning with MobileNet and ResNet architectures to real image classification tasks
- Implemented the full YOLO pipeline for object detection including IoU, anchor boxes, and non-max suppression
- Built sequence-to-sequence models with attention from scratch, culminating in transformer architecture implementation

---

## 📄 License

This repository contains personal implementations of Coursera assignments for educational and portfolio purposes. All course material, datasets, and problem statements are the intellectual property of DeepLearning.AI and Coursera.

---

<div align="center">

**Made with focus and a lot of backpropagation**

⭐ Star this repo if you found it useful

</div>
