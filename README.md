# homemade-transformer

Hands-on exercises for learning machine learning and Transformer components from first principles.

Task 01 keeps the original notebook intact and provides two copies with the same questions, section order, and cell layout.

| Task | Blank exercise | Reference answers |
| --- | --- | --- |
| 01: Pairwise dot-product scores | [Exercise](notebooks/task01/exercise.ipynb) | [Answers and original personal work](notebooks/task01/answers.ipynb) |

Your original notebook remains at [task01_score_matrix.ipynb](task01_score_matrix.ipynb), unchanged, including your answers, code, saved outputs, and red review notes.

## Task 01

Start with `notebooks/task01/exercise.ipynb`. Fill in the mathematical answers, implement the dot product and score matrix with loops, add a test, then implement the NumPy version. The exercise includes provided tests but leaves the core implementations empty.

`notebooks/task01/answers.ipynb` fills in the same notebook with reference explanations and runnable solutions. After the original 20-cell layout, it appends a complete copy of your original notebook, preserving native Markdown and code cells and their saved outputs. This appendix is a historical record and may contain incorrect or incomplete answers. Running all cells also runs the original code in the appendix; stop before the appendix if you only want to run the reference implementation.

The exact original notebook is also saved on the local branch `codex/task01-my-answers`, at its original path `task01_score_matrix.ipynb`.

## Run a notebook

From this repository's root directory:

```sh
jupyter notebook notebooks/task01/exercise.ipynb
```

Select the Python 3 kernel. Edit one cell at a time, then press **Shift + Enter** to run it. Unfinished function stubs intentionally raise `NotImplementedError`. NumPy is needed for V2; if it is missing from the selected kernel, run `%pip install numpy` in a temporary notebook cell.

The root-level notebook is your original work. Use the separate exercise copy when you want to start again from blank answers.

## Check the reference answers

This runs the answer notebook in a fresh kernel and writes the executed copy outside the repository:

```sh
jupyter nbconvert --to notebook --execute --output task01-checked --output-dir /tmp notebooks/task01/answers.ipynb
```
