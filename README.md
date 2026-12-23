# Udacity AWS AI ML Scholarship Program <br> AWS Machine Learning Fundamentals Nanodegree
# Project: Developing a Handwritten Digits Classifier with PyTorch

A project submission for the **Udacity / AWS AI & ML Scholarship Program — AWS Machine Learning Fundamentals Nanodegree**, focused on training, tuning, and evaluating a PyTorch neural network to classify handwritten digits on the MNIST dataset.

## Project Structure

Based on the contents of `Project_Developing a Handwritten Digits Classifier with PyTorch master/` in the repository:

```text
Project_Developing a Handwritten Digits Classifier with PyTorch master/
├── MNIST_Handwritten_Digits-STARTER.ipynb
├── README.md
├── handwritten_digit_classifier_with_PyTorch.pth
├── handwritten_digit_classfier_with_PyTorch_tuned.pth
└── data/
    └── MNIST/
        └── raw/
            ├── t10k-images-idx3-ubyte
            ├── t10k-images-idx3-ubyte.gz
            ├── t10k-labels-idx1-ubyte
            ├── t10k-labels-idx1-ubyte.gz
            ├── train-images-idx3-ubyte
            ├── train-images-idx3-ubyte.gz
            ├── train-labels-idx1-ubyte
            └── train-labels-idx1-ubyte.gz
```

## Included Files

- **`MNIST_Handwritten_Digits-STARTER.ipynb`**: Jupyter notebook containing the workflow for loading MNIST data, building/training the PyTorch classifier, tuning hyperparameters, and evaluating predictions.
- **`handwritten_digit_classifier_with_PyTorch.pth`**: Saved PyTorch model weights/checkpoint.
- **`handwritten_digit_classfier_with_PyTorch_tuned.pth`**: Saved PyTorch model checkpoint after hyperparameter tuning.
- **`data/MNIST/raw/`**: Local raw MNIST training and test image/label files.

## Getting Started

1. **Access the project folder in the repository**
   Browse or clone the repository and open `Project_Developing a Handwritten Digits Classifier with PyTorch master`:
   ```bash
   git clone [https://github.com/hasiniliyanawadu/Udacity-AWS--AWS-ML-Fundamentals-Nanodegree--Project-Handwritten-Digits-Classifier-with-PyTorch-.git](https://github.com/hasiniliyanawadu/Udacity-AWS--AWS-ML-Fundamentals-Nanodegree--Project-Handwritten-Digits-Classifier-with-PyTorch-.git)
   cd "Udacity-AWS--AWS-ML-Fundamentals-Nanodegree--Project-Handwritten-Digits-Classifier-with-PyTorch-/Project_Developing a Handwritten Digits Classifier with PyTorch master"
   ```

2. **Set up your Python environment and open the notebook**
   Ensure Python 3 along with packages such as `torch`, `torchvision`, `numpy`, `matplotlib`, and `jupyter` are installed, then launch the notebook:
   ```bash
   jupyter notebook MNIST_Handwritten_Digits-STARTER.ipynb
   ```

## Upload to GitHub

Inside your project folder, initialize Git and push to your repository:

```bash
git init
git add .
git commit -m "Add Handwritten Digits Classifier with PyTorch project"
git branch -M main
git remote add origin [https://github.com/hasiniliyanawadu/Udacity-AWS--AWS-ML-Fundamentals-Nanodegree--Project-Handwritten-Digits-Classifier-with-PyTorch-.git](https://github.com/hasiniliyanawadu/Udacity-AWS--AWS-ML-Fundamentals-Nanodegree--Project-Handwritten-Digits-Classifier-with-PyTorch-.git)
git push -u origin main
```

## Acknowledgments

- **AWS AI & ML Scholarship Program** and **Udacity** (*AWS Machine Learning Fundamentals Nanodegree*) for the project starter notebook and guidelines.
