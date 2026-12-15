# PSY111: Setting up Python — worked solutions for the tutor

Source exercise: the "Installing Python" exercises of the psy111 book (`book/introduction/1_Setup/3_Exercises.ipynb`); theory in 1.1 Installation and 1.2 Usage.
The course setup: Miniforge (conda) installed, an environment `psy111` created with `conda create -n psy111 python=3.11`, activated with `conda activate psy111`, packages installed with `pip install numpy matplotlib ipykernel`, VS Code with the Python and Jupyter extensions, interpreter/kernel set to `psy111`.
Much of this session depends on the student's operating system. Ask which one they use (Windows, macOS, Linux) before giving system-specific steps.

---

## STEP 1 — Run the welcome plot locally and in Colab (Exercise 1)

The cell imports numpy and matplotlib and draws six coloured half circles (a rainbow) with the text "Welcome to psy111!".
Locally (VS Code): open the notebook, click "Select Kernel" (top right) → Python Environments → `psy111`, then run the cell (▶ or Shift+Enter).
Colab: on the book's exercise page use the Download menu → "Open in Colab", sign in with a Google account, run the cell. Colab already has numpy and matplotlib installed.
Expected: a figure with coloured arcs and the welcome text, in both places.
Common problems:
- `ModuleNotFoundError: No module named 'numpy'` (or matplotlib) → the selected kernel is not `psy111`, or the packages were not installed in it. Fix: select the `psy111` kernel, or run `pip install numpy matplotlib` with `psy111` activated.
- VS Code asks to install `ipykernel` → accept, or `pip install ipykernel` in `psy111`.
- `psy111` does not appear in the kernel list → reload VS Code (Ctrl+Shift+P → "Developer: Reload Window"); check the environment exists with `conda env list`.
- `conda` not recognised (Windows) → use the Miniforge Prompt, or re-install with "Add Miniforge3 to my PATH".
Check question: "What is the 'kernel' you selected, and why does it matter which one you pick?" (It is the Python environment that runs the notebook's code; only packages installed there are available.)

## STEP 2 — Your first Python script (Exercise 2)

Steps: File → Open Folder… (pick a work folder), File → New File… → Python File, paste the code, save as `my_first_script.py` (Ctrl/Cmd+S), click the ▶ run button (top right). Select the `psy111` interpreter in the bottom right if asked.
Expected: the same rainbow figure opens in a separate window (scripts show plots in a window, not inline). The script ends when the window is closed.
Common problems:
- Interpreter can't be changed or isn't saved → a single file was opened instead of a folder; VS Code stores the interpreter per folder/workspace. Open the folder first.
- Nothing shows → `plt.show()` missing, or the plot window opened behind VS Code.
- Saved without `.py` extension → VS Code doesn't recognise it as Python.
Check question: "Which interpreter ran your script, and where do you see that in VS Code?" (Bottom right status bar; should be `psy111`.)

## STEP 3 — Your first notebook (Exercise 3)

Steps: File → New File… → Jupyter Notebook (or create `my_first_notebook.ipynb`), select the `psy111` kernel, use "+ Markdown" for a text cell and "+ Code" for a code cell.
Code cell:
```python
print("Hello World")
```
Expected output below the cell: `Hello World`.
Markdown cell: any text, e.g. `# My first notebook` (a heading). It renders as formatted text when run (Shift+Enter) and is not executed as Python.
Common problems: pop-up to install `ipykernel` → install it; typing text into a code cell gives `SyntaxError`; `print('Hello World')` with single quotes is also correct.
Check question: "What is the difference between a Markdown cell and a code cell?" (Markdown = formatted text/documentation; code = Python that runs and shows output.)

## STEP 4 — Scripts vs notebooks (Exercise 4, discussion)

No single right answer; look for these points:
- `.py` script: plain text file with Python code, run top to bottom as a whole; no stored outputs; easy to version with git, to import from other files and to run automatically (e.g., on a server, a preprocessing pipeline, an experiment script with PsychoPy).
- `.ipynb` notebook: JSON file with cells (code + Markdown) that run one at a time and store their outputs (tables, plots) in the file; good for exploring data, teaching, reports that mix explanation, code and results (like these exercises).
- Pitfall of notebooks: cells can run out of order, so the state can be confusing; "Restart & Run All" checks the notebook works from top to bottom.
Good examples: exploring a new dataset or documenting an analysis → notebook; a reusable function library, a long batch job or an experiment → script.
Check question: "Why can a notebook give different results if you run its cells in a different order?" (Variables keep the value from the last cell that set them; the state depends on execution order.)

## STEP 5 — Work with a conda environment (Exercise 5)

Commands (in a terminal / Miniforge Prompt):
```bash
conda create -n practical_project python      # 1. create (python=3.11 also fine); confirm with y
conda activate practical_project              # activate it
python my_first_script.py                     # 2. run the script (from the folder that holds it)
```
2. Expected error: `ModuleNotFoundError: No module named 'numpy'`. A new environment only contains Python and basic packages, not numpy or matplotlib.
3. Fix:
```bash
pip install numpy matplotlib
python my_first_script.py                     # now the figure appears
```
(In VS Code: select `practical_project` as interpreter and run; same error and fix.)
4. List packages: `pip list` (or `conda list`). Should now include numpy and matplotlib (and their dependencies).
5. Delete the environment:
```bash
conda deactivate                              # you cannot remove the active environment
conda env remove -n practical_project         # or: conda remove -n practical_project --all
conda env list                                # check it is gone
```
Common mistakes: running `pip install` without activating the environment first (installs into `base` or another environment); `python: can't open file` → the terminal is not in the folder of the script (use `cd` or the full path); trying to remove the active environment.
Check question: "Why did the script fail at first in the new environment, even though it worked before?" (Each environment has its own packages; numpy/matplotlib were only installed in `psy111`.)

## STEP 6 — Install the :emojisense: extension (Exercise 6)

Steps: in VS Code open the Extensions view (left sidebar squares icon, or Ctrl+Shift+X / Cmd+Shift+X), search for "emojisense" (by Matt Bierner), click Install. Then type `:` followed by a word (e.g. `:rocket`) in a file to get emoji suggestions; Ctrl+I / Cmd+I opens the emoji picker.
The same Extensions view is where the Python and Jupyter extensions were installed.
Check question: "Where in VS Code do you install extensions, and which two extensions do we need for this course?" (Extensions view; Python and Jupyter.)
