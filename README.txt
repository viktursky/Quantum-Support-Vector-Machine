# Quantum Support Vector Machine (QSVM)

## Description
This project implements a Quantum Support Vector Machine (QSVM) using the PennyLane framework.  
It explores how quantum kernels can enhance classical SVMs for non linear data classification,  
using the known "Two Moons" dataset as a benchmark.

The code demonstrates:
- Data preparation and preprocessing (scikit-learn)
- Quantum feature map creation using parameterized quantum circuits
- Quantum kernel computation
- Quadratic programming (QP) optimization for SVM training
- Model evaluation and visualization of decision boundaries


## Requirements
Python 3.10 or later  
Required ependencies are listed in "requirements.txt".

---

## Usage
1. Open and run the Jupyter Notebook

2. The notebook automatically:
- Generates the “Two Moons” dataset.
- Builds a quantum feature map and computes the quantum kernel.
- Trains a QSVM via a quadratic programming solver.
- Finally it evaluates accuracy and plots results.

---

## Results
The QSVM achieves around **90% accuracy** on the noisy "Two Moons" dataset.  
It successfully learns non linear decision boundaries using quantum feature mappings.

---

## Files
- "Quantum_Support_Vector_Machine.ipynb": Main code notebook.
- "report.txt" or "report.pdf": Detailed theoretical explanation and discussion.
- "requirements.txt": List of Python dependencies.
- "README.txt": Overview and usage guide.

---

## Author
Victor Herrero Cabrerizo  
Lodz International Faculty of Engineering  
Date: 22.01.2025
