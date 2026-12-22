# AMC 10/12 Monte Carlo Simulator

A Python script that models math contest (AMC 10/12) score distributions using probability curves and Monte Carlo simulations. This project provides quantitative insight into how strategic blind guessing affects contest scores and AIME qualification probabilities.

 ## View the full, more comprehensive analysis here! 
 
 [ANALYSIS](./ANALYSIS.md)

## How to run

### Option 1: Google Colab
1. Download `amc_monte_carlo_sim.ipynb` and upload it at [colab.research.google.com](https://colab.research.google.com/)).
2. Run the cell(s). All required libraries (`matplotlib`, `numpy`, `random`, `math`, `statistics`, `tabulate`) are already pre-installed in Colab.

### Option 2: Locally (Jupyter Notebook / VS Code)
1. Open your terminal and install the required libraries:
   ```bash
   pip install jupyter matplotlib numpy tabulate
   ```

##  Preview:

AIME Qualification Rate (%) via AMC 12 by Strategy over 10,000 iterations per cell

<img width="519" height="420" alt="image" src="https://github.com/user-attachments/assets/58502f5f-408e-4df1-85e8-c82dc9c9297a" />


## MAA Official Distribution:
<img width="1327" height="428" alt="MAA Distribution" src="https://github.com/user-attachments/assets/6e87852e-9437-4888-bcf5-4883c1e24cae" />

## Simulation Output (100,000 Iterations):
<img width="1160" height="329" alt="Simulation Distribution" src="https://github.com/user-attachments/assets/465cb615-8e0a-4ae6-9865-0afe68bc36c1" />


##  Key Features

### A) Score Calculator: Simple utility based on blank, correct, and incorrect answers.

### B) Strategy Simulation: Models how different blind guessing strategies impacts results.

### C) Monte Carlo Distribution Simulation: Runs up to 100,000 iterations using psychometric Item Response Theory (IRT) and Gaussian modeling.

### D) Reverse Parameter Optimization: Approximates distributions consistent with official MAA data.

### E) Strategy Comparison Mass-Simulation: Simulates all guessing strategy permutations and visualizes the results.

##  Technicals

### Language: Python

### Libraries: random, math, statistics, matplotlib, numpy, tabulate

### Environment: Google Colab

##  Explore Further

[Interactive Desmos Demonstration](https://www.desmos.com/calculator/xbnczxi87t)

View other files for more information!
