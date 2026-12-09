# 5G Radar Resource Scheduling Using Optimization Algorithms

## Overview

This project focuses on resource scheduling in a joint 5G communication and radar environment. It explores how limited resources can be allocated between communication users and radar tasks while considering communication performance, Quality of Service (QoS), radar requirements, and resource constraints.

Three scheduling approaches are implemented and studied:

- **Greedy Algorithm** – Allocates resources using a rule-based decision strategy.
- **Genetic Algorithm (GA)** – Uses evolutionary optimization to search for resource allocation solutions.
- **Quantum-Inspired Genetic Algorithm (QIGA)** – Uses quantum-inspired representations and update mechanisms to explore possible allocations.

The objective is to study and compare different resource allocation strategies in a simulated joint communication and radar environment.

## Objectives

- Model a joint 5G communication and radar resource scheduling environment.
- Define communication scenarios and radar task requirements.
- Formulate resource allocation constraints and an optimization objective.
- Implement Greedy, Genetic Algorithm, and Quantum-Inspired Genetic Algorithm approaches.
- Analyze scheduling performance using numerical results and visualizations.

## Algorithms Used

| Algorithm | Description |
|---|---|
| Greedy | Makes allocation decisions using predefined rules. |
| Genetic Algorithm | Evolves a population of candidate solutions using selection, crossover, and mutation. |
| QIGA | Uses quantum-inspired solution representation and update operations. |

## Project Structure

```text
5G-Radar-Resource-Scheduling/
│
├── data/
│   ├── train_dataset.csv
│   ├── test_dataset.csv
│   ├── train_working.csv
│   └── test_working.csv
│
├── notebooks/
│   ├── 01_Dataset_Preparation.ipynb
│   ├── 02_System_Model_and_Objective_Function.ipynb
│   ├── 03_Greedy_Algorithm.ipynb
│   ├── 04_Genetic_Algorithm.ipynb
│   ├── 05_QIGA_Algorithm.ipynb
│   └── 06_Performance_Comparison.ipynb
│
├── results/
│   ├── dataset_inspection_report.csv
│   ├── communication_scenarios.csv
│   ├── radar_tasks.csv
│   ├── greedy_results.csv
│   ├── greedy_summary.csv
│   ├── greedy_user_load_summary.csv
│   └── [Generated plots and algorithm results]
│
├── src/
├── README.md
├── requirements.txt
└── .gitignore
```

## Methodology

1. **Dataset Preparation:** Load, inspect, clean, and prepare the datasets for simulation.
2. **System Modeling:** Define communication scenarios, radar tasks, system parameters, resource constraints, and the objective function.
3. **Greedy Scheduling:** Implement a rule-based resource allocation approach.
4. **Genetic Algorithm:** Optimize resource allocation using evolutionary operations.
5. **Quantum-Inspired Genetic Algorithm:** Explore resource allocation using quantum-inspired optimization.
6. **Performance Comparison:** Analyze algorithm outputs using tables and visualizations.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
- Optimization Algorithms

## How to Run

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/5G-Radar-Resource-Scheduling.git
```

**2. Navigate to the project folder**

```bash
cd 5G-Radar-Resource-Scheduling
```

**3. Create a virtual environment (recommended)**

```bash
python -m venv venv
```

Activate it:

Windows:
```bash
venv\Scripts\activate
```

Linux/macOS:
```bash
source venv/bin/activate
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Run the notebooks in numerical order, starting with dataset preparation.

## Results

The project generates scheduling results, summary tables, convergence plots, and performance visualizations for analyzing the implemented algorithms.

The comparison is intended to evaluate resource allocation behavior and scheduling performance under the modeled simulation conditions.

## Future Scope

- Validate all algorithms using an identical objective function and constraints.
- Perform repeated independent simulation runs.
- Extend the scheduling environment with more realistic 5G network parameters.
- Explore additional optimization and reinforcement learning approaches.
- Evaluate performance under varying communication and radar workloads.

## Author

**Anadee Yadav**

Electronics and Telecommunications Engineering  
RV College of Engineering, Bangalore
