# Learn NumPy → Pandas → scikit-learn → TensorFlow

This is a hands-on course in 4 Jupyter notebooks. Each one builds on the last, so do them **in order**.

| # | Notebook | You'll learn | Time |
|---|---|---|---|
| 1 | `01_numpy.ipynb` | arrays, indexing, axis, broadcasting, gradient descent from scratch | ~2 h |
| 2 | `02_pandas.ipynb` | loading, cleaning, groupby, merge, time series, prepping data for ML | ~2 h |
| 3 | `03_scikit_learn.ipynb` | fit/predict, metrics, pipelines, cross-validation, tuning, clustering | ~2.5 h |
| 4 | `04_tensorflow.ipynb` | tensors, autodiff, Keras networks, CNNs on images, callbacks | ~2.5 h |

Each notebook mixes short explanations, runnable examples, and **✍️ exercises**. Every exercise has a `check` cell that tells you if your answer is right, plus a hidden **Show solution**.

## How to study (this is what makes it stick)
1. **Predict before you run.** Guess each cell's output, then press `Shift+Enter`.
2. **Tweak.** Change a number or a shape and run again. Errors are lessons.
3. **Do every ✍️ exercise** before opening "Show solution". Then run the `check` cell.
4. **Spread it out.** One notebook per day or two works better than all four in one sitting.
5. Tomorrow, try to **re-type a section from memory** in a blank cell.

## Setup

**Already set up on this machine?** Just run:

```powershell
cd C:\Users\RITS\Documents\learn_sckit
.\.venv\Scripts\Activate.ps1
jupyter lab
```

**Fresh clone:** create the virtual environment first. Python 3.10 or newer is needed; it was tested on 3.14.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

You can also open a notebook in **VS Code** and pick the `.venv` kernel (top right).

To start a notebook over, use *Kernel → Restart Kernel and Clear Outputs*.

## Notes
- Run notebooks from this folder: notebooks 2 and 3 read `data/orders.csv` using a relative path.
- Notebook 4 downloads Fashion-MNIST (~30 MB) the first time. Training runs on the CPU, so each CNN cell takes a few minutes.
- Models you save while working (`*.joblib`, `*.keras`) are git-ignored.

## Files
```
01_numpy.ipynb … 04_tensorflow.ipynb   the course
data/orders.csv                        small, deliberately messy store dataset (notebooks 2 & 3)
requirements.txt                       libraries to install
```
