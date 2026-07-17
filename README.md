## CNN for Image Classification: Custom vs. Transfer Learning

A deep learning project implemented in Keras/TensorFlow to evaluate and compare convolutional neural network (CNN) architectures on the **Cats vs Dogs** dataset. The project analyzes the performance differences between a manually constructed custom CNN and a transfer learning approach.

### Key Features

* **Custom CNN Architecture:** A multi-layer convolutional neural network built from scratch using Keras layers, utilizing **Global Average Pooling (GAP)** before the final classification layer to optimize structure and parameters.


* **Transfer Learning:** An advanced CNN leveraging a pre-trained **ResNet50** backbone as a feature extractor, similarly utilizing a Global Average Pooling (GAP) layer for the final classification mapping.


* **Balanced Dataset Exploration:** Features a balanced subset of 3,600 training samples (1,800 per class) and 400 test samples (200 per class) from the standard benchmark to ensure unbiased comparative testing.


* **Performance Analysis:** Comprehensive tracking of multi-class metrics including Accuracy, Precision, Recall, F1-Score, and confusion matrices to compare custom design execution against pre-trained networks.



### Evaluation Metrics

* **Primary Metric:** **Accuracy** is selected as the baseline performance metric.


* **Justification:** Because the experiment relies on an equally balanced distribution across both the training and test splits, and holds no asymmetric misclassification costs between classes, accuracy directly reflects the overall engineering capability without class-bias.
