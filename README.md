# HEKA_pipeline

Electrophysiology data analysis pipeline for HEKA recordings (`Test_BN.ipynb`).

## Requirements

- Python 3.12
- Dependencies listed in `requirements.txt`

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/HEKA_pipeline.git
   cd HEKA_pipeline
   ```

2. Create and activate a virtual environment:

   **Windows (PowerShell):**

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS / Linux:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Launch the notebook:

   ```bash
   jupyter notebook Test_BN.ipynb
   ```

## Notes

- `load_heka_python` is not available on PyPI and is installed directly from
  [its GitHub repository](https://github.com/JoeZiminski/load_heka_python) via the
  `git+https://` entry in `requirements.txt`.
