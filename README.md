Fashion Apparel Classification using Convolutional Neural Network (CNN)
📌 Project Overview
This project demonstrates an end-to-end Deep Learning pipeline designed to classify images of clothing and fashion items. By building and training a Convolutional Neural Network (CNN) from scratch, this model successfully identifies 10 different categories of apparel with high accuracy. The project covers the entire machine learning workflow, including data preprocessing, model architecture design, training, and performance evaluation.

📊 The Dataset
The model is trained on the Fashion-MNIST dataset, which serves as a more challenging drop-in replacement for the classic MNIST digits dataset.

Content: 70,000 grayscale images of fashion products.

Format: 28x28 pixels per image.

Classes (10): T-shirt/top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, and Ankle boot.

Split: 60,000 images for training/validation and 10,000 images for testing.

🧠 Model Architecture
The core of this project is a Sequential CNN architecture built to effectively extract features from the image matrices and prevent overfitting. The network consists of:

Input Layer: Accepts (28, 28, 1) grayscale image matrices.

Convolutional Layer (Conv2D): 64 filters of size 3x3 with ReLU activation function to extract foundational visual features (edges, shapes, textures).

Pooling Layer (MaxPooling2D): A 2x2 pool size to perform down-sampling, reducing spatial dimensions and computational load while retaining the most prominent features.

Regularization (Dropout): A 20% dropout rate is applied to randomly deactivate neurons during training, forcing the network to generalize better and preventing overfitting.

Flatten Layer: Converts the 2D feature maps into a 1D vector.

Fully Connected Layer (Dense): A hidden layer with 32 neurons (ReLU activation) for deeper classification logic.

Output Layer (Dense): 10 neurons with a Softmax activation function to output the probability distribution across the 10 fashion classes.

🚀 Training Configuration
Optimizer: Adam

Loss Function: Sparse Categorical Crossentropy

Epochs: 50

Batch Size: 512

📈 Results & Evaluation
The model achieved an outstanding Test Accuracy of 91.69% on the unseen 10,000 test images.

Model predictions were visually evaluated using a 5x5 grid subplot comparing the predicted labels against the true labels. The confusion matrix analysis indicates that the model performs exceptionally well on distinct items like Trousers and Bags, while showing expected, minor misclassifications among highly similar top-wear silhouettes (e.g., distinguishing between a Shirt and a Pullover in low-resolution grayscale).

🛠️ Tech Stack
Language: Python

Deep Learning Framework: TensorFlow / Keras

Data Manipulation: Pandas, NumPy

Data Visualization: Matplotlib, Seaborn

Environment: Jupyter Notebook