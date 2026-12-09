# ThreatHawk

ThreatHawk is an AI-powered security log analysis tool
that uses Qwen Coder to identify potential security threats.

## Features
- Classifies logs as BENIGN, SUSPICIOUS, or MALICIOUS.
- Assigns severity scores and explanations.
- Processes security logs in batches.
- Exports results in CSV and JSON formats.
- Generates Sigma detection rules.
- Uses hardened prompts to resist prompt injection.
- Includes offline tests for validation and JSON parsing.

## Analysis Results
- Total entries: 200
- Benign: 119
- Suspicious: 73
- Malicious: 8

## Requirements
- Python
- Jupyter Notebook
- OpenAI Python package
- Qwen Coder API access

## Usage
Open the notebook and run the cells in order.
Enter your API key securely when prompted.

## Security
API keys are not stored in the source code.

## License
MIT License
