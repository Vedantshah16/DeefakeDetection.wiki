# Model Evaluation

## Model Used

TrueSight AI uses a fine-tuned **EfficientNet-B4** model for deepfake detection.

## Reported Metrics

The following metrics are reported for the current model:

- **Accuracy:** 87.6%
- **F1 Score:** 0.80
- **ROC-AUC:** 0.89
- **Train/Validation Gap:** approximately 6%
- **Decision Threshold:** 0.70

## Evaluation Artifacts

The project includes evaluation artifacts such as:

- training curves
- validation curves
- confusion matrix
- ROC curve
- sample predictions

These artifacts are stored in the backend evaluation graphs directory.

## Interpretation

### Accuracy
Accuracy shows the percentage of total predictions that were correct.

### F1 Score
The F1 score balances precision and recall, making it useful for classification tasks where both false positives and false negatives matter.

### ROC-AUC
ROC-AUC measures how well the model separates real and fake classes across thresholds. A higher value indicates better discrimination ability.

### Train/Validation Gap
A train/validation gap of around 6% suggests the model is learning effectively without extreme overfitting.

## Why Model Evaluation Matters

Model evaluation is essential because deepfake detection systems must be judged not only by raw accuracy but also by generalization, confidence behavior, and practical limitations on real-world inputs.