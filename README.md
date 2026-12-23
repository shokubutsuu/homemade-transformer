# homemade-transformer

Hands-on exercises for learning machine learning and Transformer components from first principles.

Each task has a blank exercise named `taskNN_<short_topic>.ipynb`. `my_answers.ipynb` holds your work; `answers.ipynb` holds reference solutions and is created only when requested. New exercises follow Task 01's section order and cell layout.

| Task | Blank exercise | Your work | Reference answers |
| --- | --- | --- | --- |
| 01: Pairwise dot-product scores | [Exercise](notebooks/task01/task01_score_matrix.ipynb) | [My answers](notebooks/task01/my_answers.ipynb) | [Answers](notebooks/task01/answers.ipynb) |
| 02: Softmax | [Exercise](notebooks/task02/task02_softmax.ipynb) | — | — |
| 03: Single-head attention | [Exercise](notebooks/task03/task03_single_head_attention.ipynb) | — | — |

Your Task 01 work is in [my_answers.ipynb](notebooks/task01/my_answers.ipynb), including your answers, code, saved outputs, and red review notes.

## Task 01

Start with `notebooks/task01/task01_score_matrix.ipynb`. Fill in the mathematical answers, implement the dot product and score matrix with loops, add a test, then implement the NumPy version. The exercise includes provided tests but leaves the core implementations empty.

`notebooks/task01/answers.ipynb` fills in the same notebook with reference explanations and runnable solutions. After the original 20-cell layout, it appends a complete copy of your original notebook, preserving native Markdown and code cells and their saved outputs. This appendix is a historical record and may contain incorrect or incomplete answers. Running all cells also runs the original code in the appendix; stop before the appendix if you only want to run the reference implementation.

The exact original notebook is also saved on the local branch `codex/task01-my-answers`, at its original path `task01_score_matrix.ipynb`.

## Task 03

Start with `notebooks/task03/task03_single_head_attention.ipynb`. Reuse your completed dot-product and stable Softmax functions from Tasks 01 and 02 in the provided slots. Implement weighted sums and general matrix multiplication, then connect query/key/value projections, score scaling, and attention into one pipeline. The optional NumPy section reuses your Task 02 array Softmax. Only the blank exercise is provided.

## Run a notebook

From this repository's root directory:

```sh
jupyter notebook notebooks/task01/task01_score_matrix.ipynb
```

Select the Python 3 kernel. Edit one cell at a time, then press **Shift + Enter** to run it. Unfinished function stubs intentionally raise `NotImplementedError`. NumPy is needed for V2; if it is missing from the selected kernel, run `%pip install numpy` in a temporary notebook cell.

Use the separate exercise copy when you want to start again from blank answers, keeping your work in `my_answers.ipynb`.

## Check the reference answers

This runs the answer notebook in a fresh kernel and writes the executed copy outside the repository:

```sh
jupyter nbconvert --to notebook --execute --output task01-checked --output-dir /tmp notebooks/task01/answers.ipynb
```
