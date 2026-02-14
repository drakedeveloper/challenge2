Casting Defect Detection — Pretrained ResNet18

This project performs binary classification on casting images (OK vs Defective) using a pretrained ResNet18 model.

Workflow:

Data loading: Uses structured datasets (train_data and test_data DataFrames).

Image preprocessing: Resizing and normalization to match ResNet18 requirements.

Model setup: Pretrained ResNet18 backbone is frozen; a custom classifier head is added for binary prediction.

Training: Includes early stopping and learning rate scheduling.

Evaluation: Metrics include Accuracy, Precision, Recall, and F1-score.

Note:
During plotting of the prediction probability histogram, a ValueError related to the color argument may appear (The 'color' keyword argument must have one color per dataset). This is a matplotlib plotting issue only and does not affect model training or evaluation.
