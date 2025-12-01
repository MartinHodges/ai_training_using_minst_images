# AI Training 'Hello World' Application
Most tutorials on training a Neural network using PyTorch, use an application that learns to classify handwritten digits based on the MNIST training set [described here](https://www.kaggle.com/competitions/digit-recognizer/overview).

## Note

***These instructions have been written for a macOS machine. You can find instructions to set up a WIndows machine using your preferred AI.***

## Getting Started
The project is designed to be run within the Jupyter IDE. To install and use this, follow the following instructions:

### Create the Python environment
You should always run Python projects in their own environment to avoid clashing and incompatible dependencies.
```
python3 -m venv ai3_tutorial
cd ai3_tutorial
source bin/activate
```

### Install dependencies
Note that the versions of some PyTorch libraries are incompatible with each other (and some with Apple silicon).
```
python -m pip install torch==2.9.1 torchvision==0.24.1 matplotlib
```
And install the library required for Jupyter to use your Python environment
```
pip install ipykernel
python -m ipykernel install --user --name=my_pytorch_env --display-name=\"PyTorch Venv (2.9.1)\"
```

## Install and start Jupyter
I assume you have homebrew installed.
```
brew install jupyter
```
You can now run the notebook with:
```
jupyter-lab
```
Note that this supersedes `jupyter notebook`

Open the `ai_training_using_minst_images` file. Then select the new kernel envrionment we created earlier - PyTorch Venv (2.9.1) from the dropdown in the top right corner.

## How it works
Within Jupyter, you can run all the cells at once or one at a time. The steps the process goes through are:

1. Obtain and set up the data for training against
2. Build a computation (feed forward) graph
3. Set up otimiser
4. Set up evaluation criterion / loss function
5. Set up network training
6. Set up evaluation of the network
7. Run the training and evaluation
8. Try to predict classifications of images