GNSS Signal Spoofing Detection Using MAML

Overview

An AI/ML-based GNSS signal spoofing detection system designed to identify malicious or counterfeit satellite navigation signals using Model-Agnostic Meta-Learning (MAML).

The system analyzes 10 GNSS signal features, including signal strength, SNR, carrier phase, Doppler shift, temporal derivatives, and cross-feature correlations, to distinguish genuine signals from spoofed signals.

Key Features

- Machine Learning-based GNSS spoofing detection.
- MAML-based few-shot adaptation across multiple datasets.
- Lightweight neural network implemented using pure Python NumPy.
- Feature preprocessing using StandardScaler.
- Real-time inference on Raspberry Pi 5.
- UDP/IPv6 communication between laptop and Raspberry Pi.
- 10 Hz inference pipeline.
- Approximately 86% offline classification accuracy.

Technology Stack

- Python
- NumPy
- Machine Learning
- Meta-Learning (MAML)
- GNSS Signal Processing
- Raspberry Pi 5
- UDP/IPv6

Objective

To develop a lightweight and adaptable GNSS spoofing detection framework capable of identifying suspicious navigation signals while supporting deployment on resource-constrained edge devices.