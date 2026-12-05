# MH6832 Assignment 1 — Portfolio optimization in a binomial market

The three notebooks use a simulated ten-stock binomial market with initial wealth 50, exit boundaries 20 and 80, risk aversion 0.03, and discount factor 0.95. Each notebook runs independently and requires only the packages below.

| Notebook | Method | Report outputs |
| --- | --- | --- |
| [Task 1.ipynb](Task%201.ipynb) | Synchronous value iteration over the enumerated market outcomes | Figure 1 (`Figure1.pdf`) |
| [Task 2.ipynb](Task%202.ipynb) | Policy iteration and comparison against a separate value-iteration calculation | Figure 2 (`Figure2.pdf`) and Table 1 (`Table1.csv`) |
| [Task 3.ipynb](Task%203.ipynb) | First-visit Monte Carlo control with exploring starts and fixed exploration rates of 0.05 and 0.20 | Figure 3 (`Figure3.pdf`) and Table 2 (`Table2.csv`) |

## Setup

Use Python 3.12. Run these commands from the repository root on macOS or Linux.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install numpy==1.26.4 pandas==2.2.2 matplotlib==3.9.2 nbconvert==7.16.4 ipykernel==6.28.0
```

On Windows PowerShell, create the environment with `py -3.12 -m venv .venv`, activate it with `.\.venv\Scripts\Activate.ps1`, and run the same package installation command.

## Run a task

Run the line for the task you want to reproduce from the repository root. Each command starts a fresh Python kernel and writes a separate executed notebook. The figure and table files appear in the repository root.

```sh
python -m nbconvert --to notebook --execute --ExecutePreprocessor.kernel_name=python3 --ExecutePreprocessor.timeout=-1 --output "Task 1.executed.ipynb" "Task 1.ipynb"
python -m nbconvert --to notebook --execute --ExecutePreprocessor.kernel_name=python3 --ExecutePreprocessor.timeout=-1 --output "Task 2.executed.ipynb" "Task 2.ipynb"
python -m nbconvert --to notebook --execute --ExecutePreprocessor.kernel_name=python3 --ExecutePreprocessor.timeout=-1 --output "Task 3.executed.ipynb" "Task 3.ipynb"
```

Task 3 trains for 20,000 episodes per method using seed 100 and records checkpoints at 100, 1,000, 5,000, 10,000, and 20,000 episodes. It then tests the final exploring-starts policy and the final 0.05-exploration policy on 10,000 episodes each using seed 200. The pilot simulations in Tasks 1 and 2 use seed 42.

## Expected results

- **Task 1:** Figure 1 converges to 16.60212406 at wealth 50 after 349 sweeps. The selected portfolio is P4.
- **Task 2:** Figure 2 reaches 16.60212418 in policy round 2. In Table 1 the final portfolios at wealth levels 20, 35, 50, 65, and 79 are P3, P3, P4, P2, and P1.
- **Task 3:** Figure 3 uses the benchmark 16.602124180509204 recorded from Task 2. The final gaps are 0.0833 for exploring starts, 0.2535 for the 0.05 rate, and 0.3485 for the 0.20 rate. In Table 2, exploring starts has lower/upper exit fractions of 0.0082/0.9918 and a mean exit time of 395.0462 weeks. The 0.05-exploration policy has fractions of 0.0115/0.9885 and a mean exit time of 247.2004 weeks.
