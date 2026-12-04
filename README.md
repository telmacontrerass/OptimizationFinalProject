# Optimal Assignment of Queries to AI Models

Final project for the Optimization and Simulation course,
3rd year iMAT, ICAI.

## Objective

Assign 1,000 daily queries across GPT-3.5, GPT-4 and Mixtral,
minimizing cost while meeting demand, model capacities and
minimum expected accuracy for mathematics, programming and science.

The project includes fixed activation costs, time slots,
waiting penalties, sensitivity analysis and cost–quality trade-offs.
It optimizes the use of existing models; it does not train them.

## Notebooks

Run the notebooks from the repository root:

1. `01_explore_data.ipynb`: prepares the data, separates estimation
   and evaluation samples, and calculates costs and accuracy.
2. `02_optimization.ipynb`: solves the basic daily allocation problem.
3. `03_extended_optimization.ipynb`: adds fixed activation costs
   and analyzes when activating a model is worthwhile.
4. `04_temporal_optimization.ipynb`: adds time slots and waiting,
   and analyzes capacity, delay penalties and quality requirements.
5. `05_policy_evaluation.ipynb`: evaluates the fixed base policy
   on held-out data and compares it with a simple allocation rule.

## Data

Source: https://huggingface.co/datasets/withmartian/routerbench

Notebook 01 requires the original file at:

    routerbench/routerbench_0shot.pkl

Download this file from the dataset source if it is not available
locally. Cloning this project does not automatically download it.

The remaining notebooks use the prepared files in `data/processed/`:

- `model_parameters.csv`: estimated costs and accuracy for the
  three selected models.
- `estimation_samples.csv`: samples used to estimate parameters.
- `evaluation_samples.csv`: held-out samples used for evaluation.

The other files document the split and data preparation.

Costs and accuracy are estimated from RouterBench.
Demand, capacities, accuracy requirements, fixed costs and delay
penalties are assumptions of the case study.

## Requirements

Install the required packages:

    python -m pip install pandas numpy matplotlib gurobipy jupyter

A valid Gurobi license is required for notebooks 02–04.

Open Jupyter from the repository root, restart each notebook's
kernel and run all cells in order. Save after execution.

## Main results

- The temporal base scenario serves all 1,000 queries, with no
  unfinished queries at the end of the day.
- Its estimated total cost is 0.398522 benchmark monetary units,
  including activation and waiting penalties.
- The demand peak causes 150 query-periods of waiting.
- On held-out data, the base policy meets the three accuracy
  thresholds and costs 19.09% less than the simple reference rule.
  The reference rule provides higher accuracy.
- In the saved quality sweep, the 3.5-percentage-point improvement
  scenario reaches the 120-second time limit. It is excluded from
  the optimal trade-off plot and is not classified as infeasible.

Results apply to the stated assumptions. Sample accuracy does not
guarantee future performance, and benchmark costs are not current
provider prices.

## Authors

Marta de Mingo Sanz and Telma Contreras Sáenz.
