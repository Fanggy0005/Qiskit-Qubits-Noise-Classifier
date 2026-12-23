# Quantum Qubit Noise Classifier (5-Qubit GHZ State)

A mini-project exploring quantum noise characterization using **Qiskit** and **Machine Learning**.
This project simulates a 5-qubit GHZ state on `FakeManilaV2` under scaled gate and readout noise levels, extracts statistical features from measurement distributions, and trains a Random Forest classifier to predict the noise level.

## Tech Stack
- Python 3.11+ (tested on `3.14.4`)
- Qiskit `2.2.3` & Qiskit Aer (`qiskit-aer>=0.17`, tested on `0.18.4`)
- Qiskit IBM Runtime (`FakeManilaV2`, tested on `0.47.0`)
- `pylatexenc` (required for `qc.draw('mpl')` circuit diagrams)
- scikit-learn (`RandomForestClassifier`)
- NumPy, Pandas, Matplotlib, Seaborn

## Features Extracted
- Raw bitstring probabilities (`state_00000` to `state_11111`)
- Shannon Entropy
- GHZ Populations (`pop_00000`, `pop_11111`)
- Total Variation Distance (TVD)
- Fidelity Estimate

## Setup & Usage

### 1. Clone this repository
```bash
git clone https://github.com/Fanggy0005/Qiskit-Qubits-Noise-Classifier.git
cd Qiskit-Qubits-Noise-Classifier
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```cmd
python -m venv .venv
.venv\Scripts\activate.bat
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies
With the virtual environment activated, install all required packages from `requirements.txt`:
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

> **Note:** On Windows, if PowerShell blocks `Activate.ps1`, you can skip activation and run `.\.venv\Scripts\python.exe -m pip install --upgrade pip` followed by `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`.

### 4. Run the notebook
**Option A: VS Code (recommended)**
1. Open `Qiskit with ML Qubit Noise Classifier.ipynb` in VS Code (with the **Jupyter** extension installed).
2. Click **Select Kernel** → **Python Environments...** and choose your `.venv` environment.
3. Click **Run All** (or run Cells 1 through 13 **in order** — later cells depend on imports and variables from earlier ones).

**Option B: Jupyter in your browser**
```bash
pip install jupyter
jupyter notebook "Qiskit with ML Qubit Noise Classifier.ipynb"
```

> **Tip:** Cell 9 runs 5,000 noisy circuit simulations (`5` noise levels × `1,000` samples × `4,096` shots), so it may take a few minutes depending on your CPU. For a quick test run, temporarily lower the counts in `samples_distribution` (Cell 8).

### 5. Expected output (sanity check)
After running all cells from top to bottom:
- **Cell 2:** `2.2.3`
- **Cell 3:** `backend: fake_manila have 5 qubits`
- **Cell 5:** `Circuit depth: 6`
- **Cell 9:** `Extract all data of 5000 rows, have 37 features`
- **Cell 11:** Model accuracy around `85%` (exact score varies slightly due to simulator sampling), classification report, and confusion matrix
- **Cells 12–13:** Feature importance bar chart and learning curve plot

## Troubleshooting
- **`NameError: name 'NoiseModel' is not defined` (or `depolarizing_error` / `ReadoutError`)**
  Make sure you run Cell 1 before Cell 6 and Cell 9, and that Cell 1 includes:
  ```python
  from qiskit_aer.noise import NoiseModel, depolarizing_error, ReadoutError
  ```
- **`MissingOptionalLibraryError: The 'pylatexenc' library is required to use 'MatplotlibDrawer'`**
  Make sure your notebook kernel is set to `.venv` and run `pip install -r requirements.txt` (or `pip install pylatexenc`) inside that same environment.
- **PowerShell error: `Activate.ps1 cannot be loaded because running scripts is disabled`**
  Use Command Prompt (`.venv\Scripts\activate.bat`), or allow local scripts for your current session with `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` before activating.
- **Wrong kernel / `ModuleNotFoundError`**
  If VS Code does not list `.venv`, restart VS Code or reload the window after installing `requirements.txt` (which includes `ipykernel`), then select the `.venv` interpreter.
