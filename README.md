# Explainable DGA Detection Pipeline

## Overview
Three-stage pipeline for detecting Domain Generation Algorithms (DGAs) with explainable AI and automated playbook generation.

![Pipeline Architecture](docs/architecture.png)

## Usage

1. Install dependencies:
```bash
pip install -r requirements.txt

2. Analyze a domain:
python scripts/2_analyze_domain.py --domain xkcd12345.net

3. Generate a playbook with google API
python scripts/3_generate_playbook.py --domain xkcd12345.net

4. Structure
.
├── logs
├── model
│   └── DGA_Leader.zip
├── README.md
├── requirements.txt
├── scripts
│   ├── 1_train_and_export.py
│   ├── 2_analyze_domain.py
│   ├── dga_dataset_train.csv
│   └── model
│       ├── DGA_Leader.zip
│       └── temp
└── TESTING.md
