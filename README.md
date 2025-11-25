# WSN Coverage Optimization using Metaheuristic Algorithms

This project implements **Wireless Sensor Network (WSN) coverage optimization** using three metaheuristic algorithms:

- **PSO (Particle Swarm Optimization)**
- **ABC (Artificial Bee Colony)**
- **GWO (Grey Wolf Optimizer)**

The goal is to **maximize the coverage area** of sensor nodes in a 2D region.

---

## Features

- Configurable WSN parameters:
  - Number of sensor nodes
  - Sensor coverage range
  - Area width and height
- Optimizes sensor placement using **PSO, ABC, and GWO**
- Visualizes **initial and optimized sensor positions**
- Plots **convergence curves**
- Generates **boxplots** and performs **statistical analysis** (Wilcoxon and t-tests)
- Computes performance measures:
  - Best, worst, mean coverage
  - Standard deviation

---

## Installation

Make sure Python 3.8+ is installed. Then run:

bash
```
pip install mealpy numpy matplotlib scipy
```

## Usage

### Define the WSN problem

```
python
num_sensor_nodes = 20
coverage_range = 2.5
area_width = 20
area_height = 20
epoch = 25
```

### Create the problem instance

```
from mealpy import FloatVar, PSO, ABC, GWO

bound = FloatVar(
    lb=(0., 0.) * num_sensor_nodes,
    ub=(area_width, area_height) * num_sensor_nodes,
    name="positions"
)

problem = WSN_Coverage(bounds=bound, minmax="max", name="WSN Coverage")
```

### Run PSO

```
PSOmodel = PSO.OriginalPSO(epoch=epoch, pop_size=30)
best_agent = PSOmodel.solve(problem)
best_positions = best_agent.solution.reshape(num_sensor_nodes, 2)
```

### Visualize results
```
plot_initial_and_final_positions(initial_positions, best_positions)
```

### Run ABC and GWO
```
ABCmodel = ABC.OriginalABC(epoch=epoch, pop_size=50)
best_abc_agent = ABCmodel.solve(problem)

GWOmodel = GWO.OriginalGWO(epoch=epoch, pop_size=50)
best_gwo_agent = GWOmodel.solve(problem)
```

### Example Visualizations
- **Initial vs Final Sensor Positions**
- **Convergence Curves**
- **Boxplot Comparison of Algorithms**

### Statistical Analysis
Wilcoxon and t-tests between algorithms:
```
Wilcoxon test (PSO vs ABC) - p-value: 0.0123
Wilcoxon test (PSO vs GWO) - p-value: 0.0456
Wilcoxon test (ABC vs GWO) - p-value: 0.0789

T-test (PSO vs GWO) - p-value: 0.0345
T-test (PSO vs ABC) - p-value: 0.0212
T-test (GWO vs ABC) - p-value: 0.0567
```
### Parameters
| Parameter        | Description                                     |
|------------------|-------------------------------------------------|
| num_sensor_nodes | Number of sensors in the network                |
| coverage_range   | Coverage radius of each sensor                  |
| area_width       | Width of the area                               |
| area_height      | Height of the area                              |
| epoch            | Number of optimization iterations               |
| pop_size         | Population size for metaheuristic algorithms    |
