# Environment Setup (Week 0)

Complete this **before Week 1**. Budget ~1–2 hours. Goal: a working Python + Jupyter + pandas environment that can read the first rows of the capstone dataset. Don't worry about understanding the code yet — you just need it to run.

> Environment setup is fiddly for everyone. If you hit a wall for more than ~20 minutes, ping your mentor. This is not part of the assessment.

---

## 1. Install Python (3.10 or newer)
We recommend **Miniconda** (a lightweight Python distribution) because it makes environments easy.

- Download Miniconda: https://docs.conda.io/en/latest/miniconda.html
- Install with default options.
- Verify: open a new terminal (on Windows, "Anaconda Prompt") and run:
  ```bash
  python --version
  ```
  You should see `Python 3.10.x` or higher.

*(Alternative: install Python from python.org and use `venv` + `pip`. Either is fine; the conda steps below have pip equivalents in parentheses.)*

## 2. Create the project environment
From a terminal:
```bash
conda create -n analytics python=3.11 -y
conda activate analytics
```
*(venv equivalent: `python -m venv .venv` then activate it — `.venv\Scripts\activate` on Windows, `source .venv/bin/activate` on macOS/Linux.)*

## 3. Install the libraries
```bash
conda install -y pandas numpy matplotlib seaborn jupyterlab
pip install duckdb            # optional but recommended for big-data exercises
```
*(pip-only equivalent: `pip install pandas numpy matplotlib seaborn jupyterlab duckdb`.)*

## 4. Launch Jupyter
From the `DataAnalyticTrack` folder:
```bash
jupyter lab
```
Your browser opens Jupyter Lab. Create a new notebook to test it.

## 5. Smoke test — read the first rows of the dataset
The dataset is **~4 GB**. The command below reads **only the first 1,000 rows**, which is safe. Adjust the path so it points to `Data/capstonedata_2026.csv` from where your notebook is.

```python
import pandas as pd

path = "../Data/capstonedata_2026.csv"   # adjust if needed
df = pd.read_csv(path, nrows=1000)
print(df.shape)
df.head()
```

✅ **Success looks like:** a table of 1,000 rows × 28 columns prints out, with columns like `Country Code`, `Trans Date`, `Reporting$ Sales`, `Product Line`.

❌ **If your kernel crashes or your machine freezes:** you probably tried to read the whole file. Always use `nrows=` (or `chunksize=`) until Week 2 teaches you the safe patterns.

## 6. Confirm and report
Send your mentor a screenshot of the `df.head()` output. That's your Week 0 check-in.

---

## Troubleshooting
| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `conda: command not found` | Terminal opened before install finished | Close and reopen the terminal (use Anaconda Prompt on Windows). |
| `FileNotFoundError` on the CSV | Wrong relative path | Confirm where the notebook is; use the correct number of `../`. Or use an absolute path. |
| Kernel dies / machine freezes | Read the full 4 GB file | Always pass `nrows=` or `chunksize=`. |
| `ModuleNotFoundError: pandas` | Wrong environment active | Run `conda activate analytics` (or re-activate your venv) before launching Jupyter. |

## What you should have at the end
- [ ] Python 3.10+ working in a dedicated `analytics` environment
- [ ] Jupyter Lab launches
- [ ] pandas, numpy, matplotlib, seaborn importable
- [ ] You can read the first 1,000 rows of the capstone CSV
