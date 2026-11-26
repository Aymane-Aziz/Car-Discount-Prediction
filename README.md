# Jannati car discount prediction

Estimate how far below the asking price a car will sell, using information available when the ad is posted. The training data covers ads for cars that sold.

## Set up on Windows

Install Python 3.11. From the project folder in PowerShell, run the following with `python` pointing to that installation.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

If `python` is unavailable in PowerShell, use the full path to your Python 3.11 executable to create the environment. For a standard per-user installation, that looks like this.

```powershell
& "$env:LOCALAPPDATA\Programs\Python\Python311\python.exe" -m venv .venv
```

In VS Code, open the project folder and select `.venv\Scripts\python.exe` as the Python interpreter. In JupyterLab, use the Python 3 kernel started from this environment.

## Data

Place `train.csv` and `test.csv` in `data/`. The training file contains the `discount` label. The test file is unlabeled. Confirm the units of `discount` before interpreting model output as a percentage. Buyer messages arrive after posting, so exclude `n_messages` from model inputs.

The `data/` and `outputs/` folders are ignored by Git. Keep a local copy of the CSVs when moving the project to another machine.
