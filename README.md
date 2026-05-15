# 🚀 Deep Learning with PyTorch using `nn.Sequential`

<div align="center">

![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red?style=for-the-badge&logo=pytorch)
![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

### 🧠 Neural Network Implementation using PyTorch Sequential API

A beginner-friendly deep learning project demonstrating how to build, train, and evaluate neural networks using **PyTorch** and `nn.Sequential`.

</div>

---

# 📌 Overview

This repository contains a complete implementation of a **Deep Neural Network (DNN)** using **PyTorch**.  
The notebook explains the entire workflow of building a neural network from scratch using the powerful `nn.Sequential` API.

The project covers:

- 📂 Data preprocessing
- 🔄 Tensor reshaping
- 🧠 Neural network architecture creation
- 📉 Loss calculation
- 🔁 Backpropagation
- ⚡ Optimization
- 📈 Learning rate scheduling
- 🎯 Model evaluation

This project is ideal for:

- Beginners learning PyTorch
- Students exploring Deep Learning
- Machine Learning enthusiasts
- Anyone interested in neural networks

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| PyTorch | Deep Learning Framework |
| Jupyter Notebook | Development Environment |
| NumPy | Numerical Computation |
| Matplotlib | Visualization |

---

# 🧠 Neural Network Workflow

```text
Input Data
    ↓
Data Preprocessing
    ↓
Tensor Conversion
    ↓
Neural Network (nn.Sequential)
    ↓
Forward Propagation
    ↓
Loss Calculation
    ↓
Backpropagation
    ↓
Optimizer Step
    ↓
Learning Rate Scheduling
    ↓
Prediction & Evaluation
```

---

# 📂 Project Structure

```bash
📦 Deep-Learning-PyTorch
 ┣ 📜 nn.sequential.ipynb
 ┣ 📜 README.md
 ┗ 📜 requirements.txt
```

---

# 🔥 Features

✅ Built using `nn.Sequential`  
✅ Clean and beginner-friendly code  
✅ Learning Rate Scheduler implementation  
✅ Proper training loop structure  
✅ Forward & backward propagation  
✅ Optimizer integration  
✅ Model evaluation  
✅ Easy to understand notebook format  

---

# 📖 Concepts Covered

## 🧩 PyTorch Basics
- Tensors
- Tensor reshaping
- GPU/CPU handling

## 🧠 Deep Learning Concepts
- Neural Networks
- Activation Functions
- Loss Functions
- Backpropagation
- Gradient Descent

## ⚙️ Training Techniques
- Optimizers
- Learning Rate Scheduling
- Epoch Training
- Model Evaluation

---

# 📸 Example Code Snippet

```python
model = nn.Sequential(
    nn.Linear(784, 128),
    nn.ReLU(),
    nn.Linear(128, 64),
    nn.ReLU(),
    nn.Linear(64, 10)
)
```

---

# 🚀 Getting Started

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/Deep-Learning-PyTorch.git
```

---

## 2️⃣ Navigate to Project Directory

```bash
cd Deep-Learning-PyTorch
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Run the Notebook

```bash
jupyter notebook
```

Open:

```bash
nn.sequential.ipynb
```

---

# 📊 Learning Rate Scheduler Example

```python
scheduler.step()
```

The project also demonstrates how learning rate scheduling improves training performance and convergence.

---

# 🎯 Project Goals

- Understand PyTorch fundamentals
- Learn neural network implementation
- Practice model training workflows
- Explore deep learning optimization techniques
- Build a strong foundation in AI & ML

---

# 📚 Who Is This For?

👨‍🎓 Students learning Machine Learning  
👨‍💻 Beginners exploring PyTorch  
🧠 Deep Learning enthusiasts  
📘 AI researchers starting with neural networks  

---

# 🌟 Future Improvements

- Add CNN implementation
- Add GPU acceleration
- Add visualization dashboards
- Hyperparameter tuning
- Model saving/loading
- Advanced architectures

---

# 🤝 Contributing

Contributions are welcome!

If you'd like to improve this project:

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Open a Pull Request

---

# ⭐ Support

If you found this project helpful:

🌟 Star this repository  
🍴 Fork the project  
📢 Share it with others  

---

# 📜 License

This project is licensed under the MIT License.

---

<div align="center">

## 💡 “Deep Learning is not just code — it's teaching machines to think.”

### Made with ❤️ using PyTorch

</div>
