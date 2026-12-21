# PyTorch MNIST Digit Classification (MLP)

Simple feedforward neural network (MLP) built with PyTorch to classify handwritten digits from the MNIST dataset.

- Dataset: Torchvision MNIST (55,000 train / 5,000 validation split).
- Architecture: `Flatten -> Linear(784, 128) -> ReLU -> Linear(128, 10)` trained with `CrossEntropyLoss` and Adam (`lr=0.001`) for 5 epochs.
- Result: ~97.3% validation accuracy.

