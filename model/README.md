# RightsViolation-Detector Model Files

## Model Structure

This directory contains the trained TensorFlow SavedModel for human rights violation detection:

### Files:
- `saved_model.pb` - Model graph definition (266 KB)
- `fingerprint.pb` - Model validation fingerprint (54 bytes)
- `variables/` - Model weights directory
  - `variables.data-00000-of-00001` - Model weights (56.7 MB)
  - `variables.index` - Variable index (2.2 KB)

## Loading the Model

```python
import tensorflow as tf

# Load the complete model
model = tf.saved_model.load('path/to/model')

# Or load with Keras
model = tf.keras.models.load_model('path/to/model')
```

## Usage Example

```python
import tensorflow as tf
import numpy as np

# Load model
model = tf.saved_model.load('model/')

# Example text processing
def detect_violations(text):
    # Preprocess text (tokenization, encoding)
    # This is a simplified example - actual preprocessing depends on model architecture
    processed_input = preprocess_text(text)

    # Make prediction
    predictions = model(processed_input)

    return predictions

# Example usage
text = "Civilians were targeted in the attack"
result = detect_violations(text)
```

## Model Specifications

- **Total Size**: ~56.9 MB
- **Architecture**: Optimized VGG16-based CNN with 89.3% compression
- **Parameters**: 14.85 million (vs 138M in standard VGG16)
- **Framework**: TensorFlow 2.x SavedModel format
- **Training Data**: 243,827 images

## Detection Categories

- Military Facilities (11.4% of training)
- Hospitals (4.8%)
- Police Stations (4.7%)
- Critical Infrastructure
- Civilian Protection Zones

## Performance

- **Estimated Accuracy**: ~95%
- **Inference Speed**: 10x faster than standard VGG16
- **Compression Ratio**: 89.3% reduction in model size