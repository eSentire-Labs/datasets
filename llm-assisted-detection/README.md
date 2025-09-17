# LLM-Assisted Detection of Malicious Scheduled Tasks

## What it is
A synthetic dataset of Windows scheduled task process logs, each labeled as either legitimate or malicious. Every entry includes cmdline, process name, process path, parent process name, parent process path. In total, the dataset contains approximately `1840` logs: `980` malicious and `860` legitimate.

## How it was developed
Since real-world datasets are scarce, we generated both malicious and benign logs using multiple external LLMs (Gemini, Claude, Meta) with a multi prompt strategy. The design ensured diversity, environmental realism, and balanced coverage.

## Why are we publishing it
To fill the gap in public resources for scheduled-task detection, support reproducibility of our research, and provide the community with realistic, labeled logs for testing and evaluation.

## Who it would help
Cybersecurity researchers, SOC engineers, and educators who need labeled process logs for developing or evaluating detection methods against malicious scheduled-task operations.

## Copy of the paper
The paper is currently under review, and will be shared when available.

