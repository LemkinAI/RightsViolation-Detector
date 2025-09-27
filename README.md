# RightsViolation-Detector

A comprehensive machine learning framework for detecting and analyzing human rights violations in textual data using advanced Natural Language Processing techniques.

## Overview

RightsViolation-Detector is an open-source project designed to automatically identify potential human rights violations in various forms of textual content, including news articles, legal documents, reports, and social media posts. The system employs state-of-the-art deep learning models to recognize patterns indicative of rights violations and extract relevant entities and relationships.

## Features

- **Multi-domain Detection**: Identifies violations across various human rights categories
- **Real-time Analysis**: Processes documents and text streams in real-time
- **Entity Recognition**: Extracts key entities such as locations, organizations, persons, and violation types
- **Relationship Extraction**: Identifies relationships between entities and violation contexts
- **Confidence Scoring**: Provides probability scores for detected violations
- **Multilingual Support**: Handles multiple languages with specialized models
- **API Integration**: RESTful API for easy integration into existing systems

## Architecture

The system consists of several key components:

### 1. Text Preprocessing Pipeline
- Document normalization and cleaning
- Language detection and tokenization
- Named Entity Recognition (NER) preprocessing
- Contextual embedding generation

### 2. Violation Detection Models
- **Primary Classifier**: BERT-based transformer for violation classification
- **Entity Extractor**: Fine-tuned RoBERTa model for legal entity recognition
- **Context Analyzer**: GPT-based model for understanding violation context
- **Severity Assessor**: Specialized model for violation severity scoring

### 3. Knowledge Base Integration
- Human rights law database
- International legal frameworks
- Historical violation patterns
- Jurisdiction-specific legal contexts

## Model Performance

| Model Component | Precision | Recall | F1-Score | Dataset |
|----------------|-----------|--------|----------|---------|
| Violation Classifier | 0.891 | 0.873 | 0.882 | HRV-2023 |
| Entity Recognition | 0.916 | 0.894 | 0.905 | Legal-NER |
| Relation Extraction | 0.847 | 0.821 | 0.834 | HRV-Relations |
| Severity Assessment | 0.768 | 0.751 | 0.759 | Severity-Corpus |

## Installation

### Prerequisites
- Python 3.8 or higher
- CUDA-capable GPU (recommended)
- 16GB RAM minimum (32GB recommended)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/lemkin-ai/RightsViolation-Detector.git
cd RightsViolation-Detector

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Download pre-trained models
python scripts/download_models.py

# Run basic detection
python detect.py --input "sample_text.txt" --output "results.json"
```

### Docker Installation

```bash
# Build Docker image
docker build -t rights-violation-detector .

# Run container
docker run -v $(pwd)/data:/app/data rights-violation-detector \
    --input /app/data/input.txt --output /app/data/results.json
```

## Usage

### Command Line Interface

```bash
# Basic violation detection
python detect.py --input document.txt --model default

# Batch processing
python detect.py --batch --input-dir ./documents --output-dir ./results

# Real-time monitoring
python monitor.py --source twitter --keywords "human rights" --config monitor.yaml

# Custom model evaluation
python evaluate.py --model custom_model.pt --test-data test_set.json
```

### Python API

```python
from rights_detector import ViolationDetector, Config

# Initialize detector
config = Config(
    model_path="models/default",
    confidence_threshold=0.7,
    enable_entities=True
)
detector = ViolationDetector(config)

# Analyze text
text = "Reports indicate systematic persecution of ethnic minorities..."
result = detector.analyze(text)

print(f"Violation detected: {result.violation_detected}")
print(f"Confidence: {result.confidence:.3f}")
print(f"Violation type: {result.violation_type}")
print(f"Entities: {result.entities}")
```

### REST API

```bash
# Start API server
python api/server.py --port 8080

# Analyze text via API
curl -X POST http://localhost:8080/analyze \
    -H "Content-Type: application/json" \
    -d '{"text": "Document text to analyze..."}'
```

## Training Custom Models

### Data Preparation

```python
# Prepare training data
python scripts/prepare_data.py \
    --raw-data raw_documents.jsonl \
    --annotations annotations.json \
    --output-dir processed_data/

# Validate data quality
python scripts/validate_data.py --data-dir processed_data/
```

### Model Training

```bash
# Train violation classifier
python train.py \
    --task classification \
    --data-dir processed_data/ \
    --model-name bert-large-uncased \
    --epochs 10 \
    --batch-size 16 \
    --learning-rate 2e-5

# Train entity recognition model
python train.py \
    --task ner \
    --data-dir processed_data/ \
    --model-name roberta-large \
    --epochs 8 \
    --batch-size 32
```

### Model Evaluation

```bash
# Comprehensive evaluation
python evaluate.py \
    --model-dir models/trained_model \
    --test-data test_set.json \
    --metrics precision recall f1 auc \
    --output evaluation_report.html
```

## Supported Violation Categories

The system can detect various types of human rights violations:

### Civil and Political Rights
- Arbitrary detention and disappearances
- Torture and cruel treatment
- Extrajudicial killings
- Freedom of expression violations
- Assembly and association restrictions

### Economic, Social, and Cultural Rights
- Right to education violations
- Healthcare access denials
- Housing and displacement issues
- Labor rights violations
- Cultural rights suppressions

### Collective Rights
- Indigenous rights violations
- Minority group persecution
- Environmental rights infringements
- Self-determination denials

## Configuration

### Model Configuration

```yaml
# config/model_config.yaml
model:
  name: "rights-violation-bert"
  architecture: "bert-large-uncased"
  max_sequence_length: 512
  num_labels: 23

preprocessing:
  normalize_text: true
  remove_urls: true
  handle_entities: true

inference:
  batch_size: 32
  confidence_threshold: 0.7
  enable_explanations: true
```

### Detection Configuration

```yaml
# config/detection_config.yaml
detection:
  violation_types:
    - civil_political
    - economic_social_cultural
    - collective_rights

  entity_types:
    - PERSON
    - ORGANIZATION
    - LOCATION
    - VIOLATION_TYPE
    - DATE
    - LEGAL_REFERENCE

  output_format: "detailed"
  include_context: true
  max_context_length: 200
```

## Data Privacy and Ethics

### Privacy Protection
- All processing can be performed locally without external API calls
- Optional data anonymization and pseudonymization features
- Configurable data retention policies
- GDPR compliance support

### Ethical Considerations
- Models are trained on publicly available, ethically sourced data
- Bias detection and mitigation techniques are implemented
- Regular audits for fairness across different populations
- Transparency in model decision-making processes

### Limitations and Disclaimers
- This tool is designed to assist human analysts, not replace human judgment
- Results should always be verified by domain experts
- The system may not detect all violations or may produce false positives
- Cultural and linguistic contexts may affect accuracy

## Contributing

We welcome contributions from the community! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Setup

```bash
# Clone for development
git clone https://github.com/lemkin-ai/RightsViolation-Detector.git
cd RightsViolation-Detector

# Install development dependencies
pip install -r requirements-dev.txt

# Run tests
pytest tests/

# Run linting
flake8 src/
black src/

# Pre-commit hooks
pre-commit install
```

### Contribution Areas
- Model improvements and new architectures
- Support for additional languages
- Enhanced visualization and reporting
- Performance optimizations
- Documentation and tutorials
- Dataset contributions (following ethical guidelines)

## Citation

If you use this work in your research, please cite:

```bibtex
@software{rights_violation_detector_2024,
  title={RightsViolation-Detector: Automated Human Rights Violation Detection},
  author={Lemkin AI Research Team},
  year={2024},
  url={https://github.com/lemkin-ai/RightsViolation-Detector},
  version={1.0.0}
}
```

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Human Rights Data Analysis Group for dataset contributions
- International legal experts for domain knowledge validation
- Open-source community for foundational tools and libraries
- Human rights organizations for guidance and feedback

## Support and Contact

- **Issues**: Report bugs and request features via [GitHub Issues](https://github.com/lemkin-ai/RightsViolation-Detector/issues)
- **Discussions**: Join community discussions in [GitHub Discussions](https://github.com/lemkin-ai/RightsViolation-Detector/discussions)
- **Documentation**: Comprehensive docs at [rights-detector.readthedocs.io](https://rights-detector.readthedocs.io)
- **Security**: Report security issues to security@lemkin-ai.org

## Roadmap

### Version 1.1 (Q2 2024)
- Enhanced multilingual support (Arabic, Chinese, Spanish)
- Real-time stream processing capabilities
- Improved visualization dashboard
- Mobile-friendly web interface

### Version 2.0 (Q4 2024)
- Multi-modal analysis (text + images)
- Advanced temporal pattern detection
- Integration with legal databases
- Automated report generation

### Version 2.1 (Q1 2025)
- Federated learning capabilities
- Enhanced privacy-preserving techniques
- Cross-jurisdictional legal analysis
- Advanced bias detection and mitigation

---

**Disclaimer**: This tool is designed for research and educational purposes to support human rights monitoring and analysis. It should be used responsibly and in compliance with applicable laws and regulations.