# Empirical Characterization of Barren Plateaus with Circuit Depth and Qubit Count

Quantum Computing (BAI703D) - CCA Course Project 3. Measures the variance of the cost-function
gradient of a variational quantum classifier at random initialisation, over a systematic sweep of
circuit depth and qubit count, in Qiskit. Runs locally in VS Code inside a virtual environment.

**What is in this folder**

| File | Purpose |
|---|---|
| `barren_plateau_characterization.ipynb` | The runnable notebook (all experiments, all figures) |
| `QC_CCA-3_Barren_Plateau_Report.pdf` | The written report |
| `results/` | Every number quoted in the report, as CSV, plus a manifest of versions and settings |
| `figures/` | Every figure used in the report |
| `requirements.txt`, `setup.ps1`, `setup.sh` | Environment setup |

## 1. Create the venv

From this folder, in a terminal.

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

**Windows (PowerShell)**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks the activate script, run
`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` first. It applies to that
terminal session only. Alternatively run `setup.ps1` (Windows) or `setup.sh` (macOS / Linux),
which do all of the above in one step.

Requires **Python 3.9-3.13**. Check with `python3 --version`.

> **Windows tip.** Keep the project in a *short* path (for example `C:\qc\barren_plateau`).
> Qiskit Aer depends on `psutil`, whose DLL fails to load with "The filename or extension is too
> long" when the venv sits in a very deeply nested folder.

## 2. Point VS Code at the venv

1. Install the **Python** and **Jupyter** extensions if you don't already have them.
2. Open this folder in VS Code (`File -> Open Folder`, not a single file: the notebook writes
   `results/` and `figures/` relative to the folder).
3. Open `barren_plateau_characterization.ipynb`.
4. Click the **kernel picker** in the top-right of the notebook ->
   **Select Another Kernel... -> Python Environments...** -> pick the interpreter whose path
   contains `.venv`.

If `.venv` doesn't show up in the list, run **Developer: Reload Window** from the command
palette (`Ctrl/Cmd+Shift+P`) and try again.

## 3. Run

Set `PROFILE` in the configuration cell (Section 1 of the notebook):

| Profile | Grid | Time on a laptop CPU | Use |
|---|---|---|---|
| `"quick"` | n in {2,4,6,8}, L in {1,2,5,10,20}, 30 inits x 5 seeds | about 3 minutes | check that everything works |
| `"full"`  | n in {2,...,12}, L in {1,...,100}, 60 inits x 5 seeds | see report, Section 6 | reproduces the report |

then **Run All**. Everything is simulated locally with the Qiskit Aer statevector simulator; there is
no network access, no IBM Quantum account and no real hardware involved. The expectation values are exact
(no shot noise), so re-running reproduces the numbers exactly: every random draw is seeded.

## 4. Headless run (optional)

```powershell
.\.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute barren_plateau_characterization.ipynb --output executed.ipynb
```
