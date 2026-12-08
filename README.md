# Optimization_of_Railcar_Assignment_Problem
Research code and benchmark data for the Railcar Assignment Problem (RAP) in flat yards, including the MIP model, Adaptive Zone-DDQN, and Anderson Yard case-study instances.

This repository contains research code for solving the Railcar Assignment Problem (RAP) in flat switching yards. Starting from a given yard layout, the objective is to minimize the number of switching moves needed to consolidate all railcars for each destination onto one track. A move transfers a contiguous block of cars from the switch end of a source track to the switch end of a receiving track, preserving car order and respecting track capacity.

The repository provides a mixed-integer programming (MIP) model, a heuristic for estimating its planning horizon, Adaptive Zone-based Double Deep Q-Network (Adaptive Zone-DDQN) experiment notebooks, and inputs for an Anderson Yard–inspired sensitivity analysis.

## Repository contents

| File | Purpose |
| --- | --- |
| `Adaptive Zone-DDQN__Small case.ipynb` | Trains DDQN on the entire small yard and generates a switching sequence with the trained policy. |
| `Adaptive Zone-DDQN__Medium case.ipynb` | Runs the medium-yard workflow with preprocessing merging, yard-zone decomposition, Adaptive DDQN training and policy execution within zones, and final merging. |
| `Adaptive Zone-DDQN__Large case.ipynb` | Runs the corresponding large-yard workflow with the settings in its notebook. |
| `Find T for RAP.ipynb` | Constructs a switching sequence and reports its move count as a candidate MIP planning horizon. |
| `MIP model for RAP.ipynb` | Builds and solves the horizon-indexed RAP model in Gurobi. It can print the switching trajectory when an incumbent is available. |
| `Case Study.ipynb` | Runs the Adaptive Zone-DDQN workflow on the Anderson Yard–inspired layouts. |
| `anderson_yard_cases.py` | Provides the `ANDERSON_CASES` dictionary containing initial layouts indexed by occupancy percentage. |

## Setup

Create an isolated Python environment and launch Jupyter from the repository root so that the case-study notebook can import `anderson_yard_cases.py`. The commands below provide a starting environment. The repository does not currently supply a version-pinned environment file.

```bash
git clone https://github.com/Rhona888888/Optimization_of_Railcar_Assignment_Problem.git
cd Optimization_of_Railcar_Assignment_Problem
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyter numpy torch
jupyter notebook
```

For the MIP notebook, also install `gurobipy` in the same environment and configure an appropriate Gurobi license. Full benchmark runs may require a license that supports models of the relevant size.

```bash
python -m pip install gurobipy
```

## Input format

An initial layout is a list of tracks. Each track lists integer destination labels from the **switch end on the left** to the **dead end on the right**. Use an empty list for an empty track and positive integers for destination labels. An example is listed as below:

```python
initial_state = [
    [2, 1, 1],  # Track 0, car with destination 2 is at the switch end;
    [1, 2],     # Track 1, contains cars with destinations 1 and 2;
    [],         # Track 2 is empty
]
H = 4
```

Every track must fit within capacity `H`. The total car count for each destination must also be at most `H` so that those cars can fit on a single track in a terminal layout. Given `K` tracks with common capacity `H` and `N` cars, initial occupancy is `N / (K * H)`.

## Run the Adaptive Zone-DDQN experiment

1. Open the notebook for the desired yard scale.
2. Near the bottom of the notebook, select the intended `initial_state` block and confirm the track capacity. The supplied small, medium, and large drivers use capacities of 30, 40, and 60 cars per track, respectively.
3. Check the active `TrainConfig` and run the notebook from the beginning. Record the instance ID, seed, and exact settings used. The notebooks use seed 0 by default. Active configurations are editable and should be checked against the settings for the manuscript result you are reproducing.
4. Inspect the terminal-state result and the returned move count or pipeline summary. A complete RAP solution must consolidate every destination on one track across the entire yard.
5. Save the output before running another case. The notebooks write training statistics to `stats.pkl`, and subsequent runs can overwrite it.

The small notebook trains on the whole instance. The zone-based notebooks train on individual zones and apply each policy to the zone used for training. For an end-to-end runtime comparison, measure from the start of preprocessing through final consolidation, including zone decomposition, all training, and policy execution. Report switching counts for validated complete solutions.

## Run the MIP experiment

1. In `Find T for RAP.ipynb`, select an initial layout and set the matching capacity `H`. Run the heuristic and verify that its final layout meets the RAP terminal condition before using the move count as a feasible horizon.
2. In `MIP model for RAP.ipynb`, pass the same layout and capacity to `build_and_solve_rap_mip_switch_left` and set `T_max` to the verified horizon.
3. Set `time_limit=86400` for a 24-hour solver limit. The notebook's built-in example uses `time_limit=None`.
4. Save the final solver status and any available incumbent objective, best bound, and elapsed solver time. Confirm that the solver certified the reference objective before using it to compute a gap against the MIP optimum.

## Anderson Yard sensitivity analysis

The case study uses a modeled 15-track configuration inspired by Anderson Yard in Anderson, Indiana. The input module supplies synthetic layouts with capacity 40 cars per track and six destinations.

| Input key | Initial occupancy | Total cars | Cars per destination |
| ---: | ---: | ---: | ---: |
| 20 | 20% | 120 | 20 |
| 30 | 30% | 180 | 30 |
| 40 | 40% | 240 | 40 |

To use one of those layouts in `Case Study.ipynb`, replace the active layout in the run block with a copy of the desired entry. The notebook also contains inline layouts, so check which input is active when reproducing a particular case.

```python
from anderson_yard_cases import ANDERSON_CASES

H = 40
initial_state = [track.copy() for track in ANDERSON_CASES[20]]
```

## Reproducibility and reporting

This snapshot contains the notebooks, embedded layouts, and case-study input module. Reproduction is notebook-based. A standalone per-instance results dataset and a script that regenerates the manuscript tables are not included in this snapshot. Record the input layout, track capacity, seed, training or solver settings, outcome, switching count, and elapsed time for each run. For MIP comparisons, retain the solver log and distinguish feasible incumbents from certified optima.

## License

See [LICENSE](LICENSE) for the repository's MIT License.
