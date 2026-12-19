# Quantum Qubit Noise Classifier (5-Qubit GHZ State)

A mini-project exploring quantum noise characterization using **Qiskit** and **Machine Learning**. 
This project simulates a 5-qubit GHZ state on `FakeManilaV2` under scaled gate and readout noise levels, extracts statistical features from measurement distributions, and trains a Random Forest classifier to predict the noise level.

## Tech Stack
- Python 3.11
- Qiskit `2.2.3` & Qiskit Aer
- Qiskit IBM Runtime (`FakeManilaV2`)
- scikit-learn (`RandomForestClassifier`)
- NumPy, Pandas, Matplotlib, Seaborn

## Features Extracted
- Raw bitstring probabilities (`state_00000` to `state_11111`)
- Shannon Entropy
- GHZ Populations (`pop_00000`, `pop_11111`)
- Total Variation Distance (TVD)
- Fidelity Estimate

## Setup & Usage
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/quantum-noise-classifier.git
   cd quantum-noise-classifier