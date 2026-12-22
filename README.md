# homemade-transformer

Hands-on exercises for learning machine learning and Transformer components from first principles.

Each task has a blank exercise notebook and a separate reference answer notebook. Questions match between the two; symbols and unfamiliar terms are explained where they first appear.

| Task | Blank exercise | Reference answers |
| --- | --- | --- |
| 01: Pairwise dot-product scores | [Exercise](notebooks/task01/exercise.ipynb) | [Answers and original personal work](notebooks/task01/answers.ipynb) |

## Task 01

Start with `notebooks/task01/exercise.ipynb`. Fill in the mathematical answers, implement the dot product and score matrix with loops, add a test, then implement the NumPy version. The exercise includes provided tests but leaves the core implementations empty.

`notebooks/task01/answers.ipynb` contains complete reference explanations and runnable solutions. Its appendix preserves the original personal notebook, including answers, saved outputs, and red review notes. The appendix is a historical record, not a second answer key. Its code is displayed as text so it does not run or replace the reference functions.

The exact original notebook is also saved on the local branch `codex/task01-my-answers`, at its original path `task01_score_matrix.ipynb`.

## Run a notebook

From this repository's root directory:

```sh
jupyter notebook notebooks/task01/exercise.ipynb
```

Select the Python 3 kernel. Edit one cell at a time, then press **Shift + Enter** to run it. Unfinished function stubs intentionally raise `NotImplementedError`. NumPy is needed for V2; if it is missing from the selected kernel, run `%pip install numpy` in a temporary notebook cell.

The former root-level notebook has moved into this task structure. Reopen one of the links above if you still have the old file open.

## Check the reference answers

This runs the answer notebook in a fresh kernel and writes the executed copy outside the repository:

```sh
jupyter nbconvert --to notebook --execute --output task01-checked --output-dir /tmp notebooks/task01/answers.ipynb
```
