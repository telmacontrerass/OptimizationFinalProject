# Optimal Assignment of Queries to different AI Models

Optimization final project- 3º iMAT 2026

The goal is to assign queries to GPT-3.5, GPT-4 and Mixtral,
minimizing total cost while meeting demand, capacity limits
and minimum accuracy requirements.

## Notebooks

- `01_explore_data.ipynb`: prepares the RouterBench data and
  estimates costs and accuracy.
- `02_optimization.ipynb`: solves the basic daily allocation problem.
- `03_extended_optimization.ipynb`: adds fixed activation costs
  and compares different scenarios.
- `04_temporal_optimization.ipynb`: adds time slots, waiting
  penalties and cost–quality analysis.
- `05_policy_evaluation.ipynb`: evaluates the selected allocation
  using held-out data and compares it with a simple baseline.

## Data

The original dataset is available at:
https://huggingface.co/datasets/withmartian/routerbench

Notebook 01 requires `routerbench/routerbench_0shot.pkl`.
The prepared data in `data/processed/` can be used to run
the remaining notebooks directly.

Costs and accuracy come from RouterBench. Demand, capacities,
fixed costs and waiting penalties are assumptions of the case study.

## How to run

Install the required packages:

    pip install pandas numpy matplotlib gurobipy jupyter

A valid Gurobi license is required for the optimization notebooks.

Open the notebooks and run their cells in order.

## Authors

Marta de Mingo Sanz and Telma Contreras Sáenz.
