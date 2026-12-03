# OptimizationFinalProject

Allocation of 1,000 daily queries across GPT-3.5, GPT-4 and Mixtral, minimizing benchmark-based costs under category-specific expected accuracy and capacity constraints.

**Course:** Optimization and Simulation, 3rd year iMAT, ICAI.

The project optimizes the use of existing language models; it does not train a new language model or maximize the query count. Mathematical formulation and interpretation are in the Spanish draft under `report/`.

## Run the project

Use a Python environment with pandas, numpy, matplotlib, Jupyter/ipykernel and gurobipy. Gurobi requires a valid license. Install these packages in the environment selected as the notebook kernel. Open the repository root in VS Code or Jupyter so relative paths resolve correctly.

```bash
python -m pip install pandas numpy matplotlib gurobipy ipykernel jupyter
```

Run each notebook from top to bottom with a fresh kernel. Notebooks 02–05 use the committed processed CSV files and can be run without downloading the raw dataset or running notebook 01. Notebook 05 freezes the base allocation reported by notebook 04; if that policy changes, do not silently reuse the evaluation as an independent test.

| Notebook | Purpose |
| --- | --- |
| `01_explore_data.ipynb` | Validate RouterBench, select tasks, remove repeated prompts, split samples and estimate parameters. |
| `02_optimization.ipynb` | Solve the original daily allocation model. |
| `03_extended_optimization.ipynb` | Add daily activation costs and analyze activation thresholds. |
| `04_temporal_optimization.ipynb` | Add four time periods, backlog, delay penalties, capacity sensitivity and cost–quality analysis. |
| `05_policy_evaluation.ipynb` | Evaluate the frozen base policy on held-out observations and compare it with a fixed routing rule. |

## Data and reproducibility

Source: [RouterBench](https://huggingface.co/datasets/withmartian/routerbench), file `routerbench_0shot.pkl`.

The original data are required only for notebook 01. Download the source dataset into `routerbench/` and verify that the actual pickle file is present before running it. For example, from the project root, with the destination absent or empty:

```bash
git clone https://huggingface.co/datasets/withmartian/routerbench routerbench
```

A Git reference to the dataset repository is not a copy of the dataset. The current project history includes a `routerbench` gitlink without `.gitmodules`; a normal clone of this project therefore does not retrieve the raw pickle. If the dataset download produces a small pointer file instead of the actual data, complete the large-file download using the dataset hosting instructions. Do not overwrite an existing local dataset directory.

Prepared files under `data/processed/`:

- `model_parameters.csv`: the 9 category/model rows used by the optimization.
- `all_model_parameters.csv`: estimates for all 11 benchmark models.
- `estimation_samples.csv` and `evaluation_samples.csv`: paired model results per question in long format. These contain 11 rows per unique question, not 11 independent questions.
- `split_assignments.csv`, `split_summary.csv`, `preparation_metadata.json`: split membership, counts, seed and preprocessing assumptions.

There are 2,194 estimation questions and 549 held-out questions, split within benchmark with seed 42. Costs and accuracies are estimated using the estimation split only. The raw dataset version is represented by gitlink `784021482c3f320c6619ed4b3bb3b41a21424fcb` in the reviewed repository; full end-to-end rerunning of notebook 01 also requires access to that source data.

## Scenarios and results

Demand is fixed at 300 mathematics, 300 programming and 400 science queries. Minimum expected daily category accuracies are 45%, 60% and 85%. Costs are benchmark monetary units, not current provider prices. Demand, capacities, availability costs and delay penalties are synthetic assumptions.

- Original daily capacities: 600 / 250 / 700. Variable cost: about 0.278522.
- Activation costs: 0.02 / 0.05 / 0.02 per day. All three models are necessary under the original limits.
- Increased GPT-4 capacity: 450. GPT-3.5 activation break-even: about 1.281315 per day.
- Temporal base: daily capacities 600 / 450 / 700, four two-hour periods. A peak creates 150 query-periods of unavoidable delay. Total cost with penalty 0.0002: about 0.398522.
- Held-out evaluation of the frozen base allocation: category accuracies about 45.21% / 64.41% / 85.96%, estimated scenario total cost about 0.390823. This is an offline estimate, not a deployment guarantee.

Notebook 04 uses lexicographic objectives: first minimum total cost, then maximum minimum category quality improvement among equal-cost solutions. It limits each solve to 20 seconds and distinguishes infeasibility from other termination statuses. If a run reaches the time limit, it must not be reported as infeasible or proven optimal. Equivalent optimal solutions may allocate backlog differently.

## Limitations

Quality is an expected daily average by category, not an individual-response or per-period guarantee. Arrival profiles are assumed known, model performance is time-invariant, and backlog penalties do not measure actual service time. Capacity expansion is exogenous, with no purchase price. Evaluation does not reoptimize on held-out outcomes and does not empirically validate synthetic delay assumptions.

The fixed reference rule costs more and offers additional quality; the reported saving is relative to that specific policy, not evidence that the optimizer dominates every alternative. Confidence-bound quality constraints remain an optional, unimplemented extension.

