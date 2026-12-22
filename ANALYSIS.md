# AMC 10/12 Monte Carlo Simulator
A Python script that models math contests (AMC10/12) score distributions using probability curves.

This gives quantitative insight into how different strategies affect AMC scores and results.

___________________________

I. Hypothesis and Purpose

II. Features

III. MAA vs Simulation Comparison

IV. Technical Features and Use

V. Experimental Design, Data & Visualizations

VI. Data Analysis

VII. Mathematical Explanation (and more on cliffs)

VIII. Conclusions & Key Findings

IX. Limitations & Future Directions

X. Explore Further
_________________________

## Hypothesis and Purpose

As a 9th grader, involved in competition math, I have a personal interest in the AMC 10 and 12. In the last few minutes before taking the AMC 10 exam, I was fiddling with scoring equations when I realized something:

If you try to solve 15 problems, and leave the rest blank, you will score 15 x 6 + 10 x 1.5 = 105 points, surpassing the 100 point limit. If you get one of those 15 you tried wrong, you will fail to qualify, at 99 points.

But if you guess *three times* incorrectly on the test, you will still qualify if you solve all the problems, at 100.5 points.

There is no detriment to guessing, in this example.

I wondered, when exactly, you should guess, and how much? You can't just know for sure that you should guess three times, if you solve 15 questions. Because, well, you can't just know for sure that you solved 15 questions.

So I explored this in a python simulation, eventually leading me to my hypothesis:

Within the simulation, optimized blind guessing will lower average performance on the AMC 10 and AMC 12, but will increase the probability of qualification for the AIME exam.

## II. Features

### a) A simple score calculator (based on blank, correct, incorrect questions)
### b) A simulation of AMC strategies

-Input user math capability to better estimate scores

-Blind guessing can be beneficial despite a lower expected score

-Students can optimize the # of blind guesses
(for AMC 10, followed pattern of 15 correct: guess 3 is optimal; 16 correct=> guess 2; 17 correct => guess 1;
18 correct=> don't guess (repeats 3-2-1-0))

-Same pattern for AMC12 but offset so 15 correct=> 1 guess

-This is due to AIME qualification cutoffs at 100/85 (per MAA policy)

### c) A distribution Monte Carlo simulation with given parameters (simulates up to 100k iterations)

### d) A reverse parameter optimization search that supports the simulation's ability to approximate a distribution consistent with official MAA distributions

### e) A strategy-comparison mass-simulation that showcases the effect and significance of strategy on a student with given capability's performance on the AMC exams

## III. MAA vs Simulation Comparison

MAA 2026 AMC 10 A:
<img width="1327" height="428" alt="image" src="https://github.com/user-attachments/assets/1200d66f-b0a9-46a1-ad9a-95c33613c2a7" />


*Average score of 62.39, AIME qualification 5-10% (closer to 10%).

My simulation:
<img width="1161" height="331" alt="image" src="https://github.com/user-attachments/assets/612db730-2288-489f-823c-1d229f22f180" />


-Shorter left tail => see Limitations section

*100,000 iterations, arriving at an average score of 61.627, and AIME qualification happened 7.581 % of the time. The mode was 37.5. The corresponding math level was 1.81 with a standard deviation of 0.8. This represents, according to my scale, an average student who can solve early-middle AMC 10 problems, which is a reasonable result.

## IV. Technical Features and Use

-Logistic probability modeling (psychometric Item Response Theory)

-Gaussian probability modeling

-Large-scale data iteration

-Matplotlib data visualization

-Difficulty ratings based on the AOPS scale

*Used Python, random, math, statistics, tabulate, NumPy, and Matplotlib on Google Colab*

## V. Experimental Design, Data & Visualizations

My objective is to test how blind guessing affects overall average scores and AIME qualification rates.

Independent variable: number of blind guesses and number of questions attempted

Dependent variable: Average score and AIME qualification rate

Constants: student capability, code/statistical simulation, iteration count

I conducted:

-Group 1: Across 10,000 iterations, I investigated a baseline control group for a student with capability 2.0 across varying attempt strategies (0-25 questions attempted) without guessing

-Group 2: Across 10,000 iterations, I investigated an experimental group for a student with capability 2.0 across varying attempt and guess strategies (0-25 questions attempted, 0-(25-attempts) guesses) 

Data & Visualizations:

### AMC10:

<img width="504" height="439" alt="image" src="https://github.com/user-attachments/assets/d52c7ad1-fe94-49c3-94b4-845b4bc6b3a7" />



<img width="528" height="445" alt="image" src="https://github.com/user-attachments/assets/69842b64-06c2-406e-992a-b6d3f2de2ae0" />


AMC10 Score Average by Strategy

|            |   0 attempts |   1 attempts |   2 attempts |   3 attempts |   4 attempts |   5 attempts |   6 attempts |   7 attempts |   8 attempts |   9 attempts |   10 attempts |   11 attempts |   12 attempts |   13 attempts |   14 attempts |   15 attempts |   16 attempts |   17 attempts |   18 attempts |   19 attempts |   20 attempts |   21 attempts |   22 attempts |   23 attempts |   24 attempts |   25 attempts |
|------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|
| 0 guesses  |      37.5    |      40.4268 |      43.2576 |      46.209  |      49.0806 |      51.849  |      54.849  |      57.6618 |      60.6966 |      63.3906 |       66.309  |       67.9536 |       69.4824 |       71.043  |       72.2166 |       74.0454 |       75.441  |       76.8432 |       78.741  |       79.9128 |       81.6756 |       81.1584 |       80.5362 |       79.686  |       79.0158 |       78.1428 |
| 1 guesses  |      37.2162 |      40.083  |      43.026  |      45.8268 |      48.684  |      51.5484 |      54.5928 |      57.456  |      60.2382 |      63.1698 |       65.904  |       67.53   |       68.997  |       70.5258 |       71.9892 |       73.5774 |       75.201  |       76.6254 |       78.1872 |       79.7976 |       81.111  |       80.5236 |       79.8522 |       79.3656 |       78.4752 |      nan      |
| 2 guesses  |      36.906  |      39.7218 |      42.7068 |      45.4416 |      48.4488 |      51.333  |      54.072  |      57.093  |      59.9244 |      63.0666 |       65.7744 |       67.0926 |       68.7252 |       70.3572 |       71.5998 |       73.4322 |       74.9382 |       76.3716 |       77.9778 |       79.3854 |       80.9142 |       80.1732 |       79.6638 |       79.4106 |      nan      |      nan      |
| 3 guesses  |      36.5862 |      39.4062 |      42.387  |      45.2238 |      48.075  |      50.9208 |      53.9418 |      56.8074 |      59.751  |      62.484  |       65.5512 |       66.981  |       68.4066 |       70.0134 |       71.5872 |       73.0494 |       74.5104 |       76.0128 |       77.4444 |       79.0542 |       80.3706 |       79.9302 |       79.4514 |      nan      |      nan      |      nan      |
| 4 guesses  |      36.2964 |      39.18   |      42.0984 |      44.967  |      47.8644 |      50.7438 |      53.5344 |      56.5476 |      59.3892 |      62.2326 |       65.1696 |       66.6222 |       68.1954 |       69.7476 |       71.0466 |       72.6936 |       74.0658 |       75.7878 |       77.3028 |       78.9252 |       80.2806 |       79.7862 |      nan      |      nan      |      nan      |      nan      |
| 5 guesses  |      36.0114 |      38.8512 |      41.718  |      44.6586 |      47.6982 |      50.5044 |      53.1684 |      56.2548 |      59.0124 |      62.0082 |       64.6212 |       66.2052 |       67.9464 |       69.348  |       70.9356 |       72.1662 |       73.8804 |       75.4254 |       76.926  |       78.5148 |       79.9188 |      nan      |      nan      |      nan      |      nan      |      nan      |
| 6 guesses  |      35.694  |      38.5368 |      41.3544 |      44.4222 |      47.3064 |      50.214  |      53.0622 |      55.8744 |      58.7958 |      61.743  |       64.5186 |       66.036  |       67.5072 |       69.054  |       70.467  |       71.9424 |       73.71   |       74.9916 |       76.485  |       78.1608 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 7 guesses  |      35.3904 |      38.2248 |      41.1636 |      44.109  |      46.8654 |      49.7724 |      52.6896 |      55.6932 |      58.29   |      61.2804 |       64.227  |       65.8242 |       67.3668 |       68.655  |       70.2864 |       71.802  |       73.326  |       74.8062 |       76.3716 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 8 guesses  |      35.1264 |      38.0712 |      40.8132 |      43.8012 |      46.4814 |      49.4538 |      52.4094 |      55.23   |      58.188  |      61.023  |       63.7512 |       65.5476 |       67.1286 |       68.418  |       69.7422 |       71.6262 |       73.113  |       74.8782 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 9 guesses  |      34.8756 |      37.7442 |      40.641  |      43.4412 |      46.3338 |      48.9858 |      52.239  |      54.8196 |      57.7686 |      60.6288 |       63.5508 |       65.19   |       66.4692 |       68.2428 |       69.6336 |       71.3142 |       72.6612 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 10 guesses |      34.4568 |      37.344  |      40.2348 |      43.2048 |      46.038  |      48.9546 |      51.78   |      54.7356 |      57.6294 |      60.3132 |       63.4218 |       64.9026 |       66.2376 |       67.923  |       69.2376 |       70.89   |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 11 guesses |      34.323  |      36.9726 |      40.0074 |      42.987  |      45.8394 |      48.6936 |      51.468  |      54.216  |      57.42   |      60.18   |       63.222  |       64.371  |       65.8872 |       67.6242 |       69.081  |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 12 guesses |      33.876  |      36.8436 |      39.6162 |      42.4362 |      45.4188 |      48.4524 |      51.1068 |      54.2586 |      56.805  |      59.925  |       62.8686 |       63.9714 |       65.85   |       67.2552 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 13 guesses |      33.5946 |      36.5184 |      39.5148 |      42.1782 |      45.1524 |      47.9634 |      50.8428 |      53.8278 |      56.8074 |      59.451  |       62.6178 |       63.9396 |       65.5422 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 14 guesses |      33.3552 |      36.3654 |      39.0816 |      41.9208 |      44.8254 |      47.7594 |      50.5452 |      53.4702 |      56.3016 |      59.3898 |       62.2236 |       63.5826 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 15 guesses |      32.9922 |      35.8848 |      38.667  |      41.8362 |      44.565  |      47.2554 |      50.538  |      53.2458 |      56.2272 |      58.83   |       61.7148 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 16 guesses |      32.5716 |      35.6754 |      38.6016 |      41.2824 |      44.0808 |      47.3376 |      50.1462 |      52.854  |      55.7046 |      58.8006 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 17 guesses |      32.325  |      35.1876 |      38.2218 |      41.1504 |      44.1    |      46.7652 |      49.4958 |      52.7274 |      55.194  |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 18 guesses |      31.9092 |      35.073  |      37.9218 |      40.5666 |      43.8138 |      46.7382 |      49.4718 |      52.35   |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 19 guesses |      31.8246 |      34.7526 |      37.818  |      40.5318 |      43.2282 |      46.2498 |      49.0854 |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 20 guesses |      31.3602 |      34.4148 |      37.3362 |      40.0746 |      43.266  |      46.0332 |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 21 guesses |      31.2642 |      34.1832 |      36.7128 |      40.0056 |      42.498  |     nan      |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 22 guesses |      30.6882 |      33.6624 |      36.849  |      39.7356 |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 23 guesses |      30.7032 |      33.2778 |      36.3096 |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 24 guesses |      30.2664 |      33.1092 |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 25 guesses |      30.1518 |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |

AMC 10 AIME Qualification Rate (%) by Strategy

|            |   0 attempts |   1 attempts |   2 attempts |   3 attempts |   4 attempts |   5 attempts |   6 attempts |   7 attempts |   8 attempts |   9 attempts |   10 attempts |   11 attempts |   12 attempts |   13 attempts |   14 attempts |   15 attempts |   16 attempts |   17 attempts |   18 attempts |   19 attempts |   20 attempts |   21 attempts |   22 attempts |   23 attempts |   24 attempts |   25 attempts |
|------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|
| 0 guesses  |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0    |         0    |          0    |          0    |          0    |          0    |          0.54 |          0.35 |          1.4  |          3.64 |          7.94 |          5.03 |          9.37 |         10.59 |         12.6  |          6.61 |          7.62 |          8.28 |
| 1 guesses  |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0    |         0    |          0    |          0    |          0    |          0.27 |          0.09 |          0.69 |          2.2  |          4.98 |          3.57 |          7.04 |         10.98 |         12.98 |          6.77 |          7.8  |          8.45 |        nan    |
| 2 guesses  |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0    |         0    |          0    |          0    |          0.1  |          0.02 |          0.4  |          1.34 |          3.32 |          2.16 |          4.81 |          8.78 |         12.99 |          7.14 |          8.58 |         10.08 |        nan    |        nan    |
| 3 guesses  |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0    |         0    |          0    |          0.07 |          0.01 |          0.15 |          0.62 |          2.09 |          1.31 |          3.03 |          5.66 |         10.47 |          7.6  |          8.38 |          9.83 |        nan    |        nan    |        nan    |
| 4 guesses  |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0    |         0    |          0    |          0    |          0.03 |          0.33 |          1.15 |          0.77 |          1.99 |          4.56 |          7.17 |          5.71 |          8.94 |          9.9  |        nan    |        nan    |        nan    |        nan    |
| 5 guesses  |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0    |         0    |          0    |          0.03 |          0.23 |          0.62 |          0.39 |          1.03 |          2.94 |          5.29 |          3.89 |          6.54 |         10.33 |        nan    |        nan    |        nan    |        nan    |        nan    |
| 6 guesses  |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0    |         0    |          0    |          0.09 |          0.4  |          0.25 |          0.65 |          1.83 |          3.82 |          2.48 |          4.99 |          7.84 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 7 guesses  |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0    |         0.01 |          0.09 |          0.11 |          0.14 |          0.34 |          1.11 |          2.43 |          1.75 |          3.47 |          5.93 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 8 guesses  |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0    |         0.02 |          0.1  |          0.02 |          0.25 |          0.78 |          1.38 |          1.11 |          2.42 |          4.71 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 9 guesses  |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0    |         0.04 |          0.02 |          0.08 |          0.41 |          0.83 |          0.63 |          1.53 |          3.09 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 10 guesses |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0    |         0.01 |          0.02 |          0.16 |          0.73 |          0.43 |          1    |          1.99 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 11 guesses |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0.01 |         0.04 |          0.17 |          0.3  |          0.19 |          0.74 |          1.46 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 12 guesses |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0.01 |         0.08 |          0.2  |          0.09 |          0.41 |          0.69 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 13 guesses |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0.01 |         0.12 |          0.05 |          0.21 |          0.51 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 14 guesses |            0 |            0 |            0 |            0 |         0    |         0    |         0    |         0    |         0.02 |         0.07 |          0.14 |          0.37 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 15 guesses |            0 |            0 |            0 |            0 |         0    |         0.01 |         0.01 |         0.01 |         0.01 |         0.02 |          0.2  |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 16 guesses |            0 |            0 |            0 |            0 |         0    |         0    |         0.01 |         0.01 |         0.02 |         0.06 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 17 guesses |            0 |            0 |            0 |            0 |         0.01 |         0    |         0    |         0    |         0.03 |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 18 guesses |            0 |            0 |            0 |            0 |         0    |         0    |         0.02 |         0.04 |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 19 guesses |            0 |            0 |            0 |            0 |         0    |         0    |         0.02 |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 20 guesses |            0 |            0 |            0 |            0 |         0    |         0    |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 21 guesses |            0 |            0 |            0 |            0 |         0    |       nan    |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 22 guesses |            0 |            0 |            0 |            0 |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 23 guesses |            0 |            0 |            0 |          nan |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 24 guesses |            0 |            0 |          nan |          nan |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 25 guesses |            0 |          nan |          nan |          nan |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |


### AMC 12:

<img width="503" height="443" alt="image" src="https://github.com/user-attachments/assets/6892d8dc-0996-40a8-b7bc-07a1e931cb25" />


_______

AIME Qualification Rate (%) via AMC 12 by Strategy over 10,000 iterations per cell
<img width="579" height="443" alt="image" src="https://github.com/user-attachments/assets/5faaf95d-a966-4bb1-aba1-69ff390c2f6b" />

AMC 12 Score Average by Strategy

|            |   0 attempts |   1 attempts |   2 attempts |   3 attempts |   4 attempts |   5 attempts |   6 attempts |   7 attempts |   8 attempts |   9 attempts |   10 attempts |   11 attempts |   12 attempts |   13 attempts |   14 attempts |   15 attempts |   16 attempts |   17 attempts |   18 attempts |   19 attempts |   20 attempts |   21 attempts |   22 attempts |   23 attempts |   24 attempts |   25 attempts |
|------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|
| 0 guesses  |      37.5    |      40.3512 |      43.2468 |      46.209  |      49.0644 |      51.9324 |      54.8208 |      57.6324 |      60.5454 |      63.3684 |       66.1998 |       66.0528 |       65.6112 |       65.1822 |       64.7082 |       64.4004 |       64.038  |       63.5832 |       63.0954 |       62.5728 |       62.3256 |       61.1304 |       60.2412 |       58.9944 |       57.8454 |       56.8464 |
| 1 guesses  |      37.1862 |      40.083  |      42.9384 |      45.8676 |      48.7386 |      51.471  |      54.4914 |      57.3348 |      60.2694 |      63.237  |       66.1188 |       65.7426 |       65.1012 |       64.875  |       64.5144 |       64.0008 |       63.6426 |       63.0876 |       62.7012 |       62.4246 |       61.7454 |       60.7788 |       59.7726 |       58.6554 |       57.5052 |      nan      |
| 2 guesses  |      36.8814 |      39.7506 |      42.7254 |      45.6624 |      48.4074 |      51.36   |      54.2676 |      57.0528 |      60.1236 |      62.8302 |       65.7048 |       65.3916 |       64.9602 |       64.6104 |       64.1694 |       63.6858 |       63.228  |       62.8128 |       62.2956 |       62.0568 |       61.8102 |       60.5592 |       59.5542 |       58.4148 |      nan      |      nan      |
| 3 guesses  |      36.6024 |      39.4704 |      42.2646 |      45.1836 |      48.1596 |      51.0936 |      54.036  |      56.6352 |      59.6574 |      62.6904 |       65.3496 |       64.9776 |       64.7286 |       64.1598 |       63.9552 |       63.342  |       62.9112 |       62.7642 |       62.2458 |       61.8972 |       61.2138 |       60.3114 |       59.1936 |      nan      |      nan      |      nan      |
| 4 guesses  |      36.2166 |      39.2802 |      42.0684 |      45.024  |      47.7222 |      50.5806 |      53.6094 |      56.4348 |      59.3676 |      62.2656 |       65.1144 |       64.5618 |       64.3428 |       63.9432 |       63.5514 |       62.8074 |       62.6148 |       62.2386 |       61.7904 |       61.2324 |       61.0266 |       59.91   |      nan      |      nan      |      nan      |      nan      |
| 5 guesses  |      36.144  |      38.9268 |      41.6526 |      44.7282 |      47.589  |      50.3628 |      53.1702 |      56.1558 |      59.0052 |      61.7688 |       64.8    |       64.4532 |       64.182  |       63.5928 |       63.1902 |       62.64   |       62.4858 |       61.9614 |       61.7118 |       61.1412 |       60.6384 |      nan      |      nan      |      nan      |      nan      |      nan      |
| 6 guesses  |      35.7336 |      38.7018 |      41.5086 |      44.3064 |      47.3352 |      49.9854 |      53.0052 |      55.9038 |      58.6134 |      61.4928 |       64.6716 |       64.3572 |       63.612  |       63.123  |       62.9418 |       62.6718 |       61.8708 |       61.7274 |       61.4118 |       60.8958 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 7 guesses  |      35.4666 |      38.2746 |      41.1774 |      44.019  |      46.9476 |      49.8318 |      52.6926 |      55.5198 |      58.4586 |      61.3236 |       64.266  |       63.7476 |       63.4656 |       63.0762 |       62.6016 |       62.3016 |       61.9044 |       61.2468 |       60.9762 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 8 guesses  |      35.1162 |      37.9452 |      40.833  |      43.6902 |      46.5582 |      49.4016 |      52.4238 |      55.2708 |      57.9324 |      61.0578 |       63.9762 |       63.492  |       63.063  |       62.6124 |       62.4828 |       61.7898 |       61.4766 |       60.675  |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 9 guesses  |      34.899  |      37.5864 |      40.4868 |      43.6158 |      46.3656 |      49.1676 |      52.1586 |      55.002  |      57.5838 |      60.555  |       63.7758 |       63.066  |       62.7786 |       62.196  |       62.0424 |       61.5726 |       61.1334 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 10 guesses |      34.4592 |      37.266  |      40.3236 |      43.3332 |      46.2192 |      48.7536 |      51.9024 |      54.6336 |      57.4596 |      60.4386 |       63.3504 |       63.015  |       62.4894 |       62.1396 |       61.7004 |       61.3254 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 11 guesses |      34.1994 |      37.0926 |      39.9144 |      42.9432 |      45.9744 |      48.7854 |      51.3666 |      54.3108 |      57.2892 |      60.3036 |       63.0948 |       62.3166 |       62.1912 |       61.902  |       61.3176 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 12 guesses |      33.9204 |      36.8058 |      39.7278 |      42.555  |      45.378  |      48.4008 |      51.2076 |      54.141  |      56.8032 |      59.7912 |       62.6964 |       62.1744 |       62.0664 |       61.5516 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 13 guesses |      33.6228 |      36.4548 |      39.3114 |      42.3882 |      44.9226 |      47.895  |      50.9028 |      53.8128 |      56.622  |      59.6628 |       62.6148 |       62.2452 |       61.5252 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 14 guesses |      33.4998 |      36.2268 |      39.0084 |      41.7624 |      44.736  |      47.8812 |      50.6814 |      53.4876 |      56.4144 |      59.4318 |       61.9896 |       61.677  |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 15 guesses |      33.015  |      35.7372 |      38.8308 |      41.5698 |      44.4942 |      47.3382 |      50.331  |      53.001  |      56.0226 |      58.803  |       61.9554 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 16 guesses |      32.6778 |      35.6802 |      38.6994 |      41.2842 |      44.1924 |      47.1732 |      50.1438 |      52.944  |      55.8258 |      58.5372 |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 17 guesses |      32.4396 |      35.3646 |      38.0622 |      40.9758 |      43.7166 |      47.0856 |      49.6224 |      52.5684 |      55.2504 |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 18 guesses |      32.1456 |      35.0964 |      37.8294 |      40.7904 |      43.491  |      46.7442 |      49.4934 |      52.2828 |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 19 guesses |      31.7448 |      34.7388 |      37.452  |      40.6212 |      43.1856 |      46.2036 |      49.113  |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 20 guesses |      31.533  |      34.4202 |      37.2012 |      40.224  |      43.0098 |      45.771  |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 21 guesses |      31.1442 |      34.1514 |      36.9744 |      40.0932 |      42.528  |     nan      |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 22 guesses |      30.879  |      33.78   |      36.7404 |      39.5262 |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 23 guesses |      30.5724 |      33.3912 |      36.441  |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 24 guesses |      30.456  |      33.1854 |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |
| 25 guesses |      29.9562 |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |     nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |      nan      |

AMC 12 AIME Qualification Rate (%) by Strategy

|            |   0 attempts |   1 attempts |   2 attempts |   3 attempts |   4 attempts |   5 attempts |   6 attempts |   7 attempts |   8 attempts |   9 attempts |   10 attempts |   11 attempts |   12 attempts |   13 attempts |   14 attempts |   15 attempts |   16 attempts |   17 attempts |   18 attempts |   19 attempts |   20 attempts |   21 attempts |   22 attempts |   23 attempts |   24 attempts |   25 attempts |
|------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|---------------|
| 0 guesses  |            0 |         0    |         0    |         0    |         0    |         0    |         0    |         0    |         0    |         0    |          0    |          1.37 |          2.77 |          0.75 |          1.58 |          2.92 |          4.25 |          1.43 |          2.36 |          3.54 |          4.85 |          1.52 |          1.93 |          2    |          2.42 |          0.82 |
| 1 guesses  |            0 |         0    |         0    |         0    |         0    |         0    |         0    |         0    |         0    |         0    |          1.69 |          2.89 |          0.72 |          1.57 |          2.89 |          4.09 |          1.64 |          2.19 |          3.18 |          5.06 |          2.06 |          2.3  |          2.71 |          2.91 |          1    |        nan    |
| 2 guesses  |            0 |         0    |         0    |         0    |         0    |         0    |         0    |         0    |         0    |         0.25 |          3.53 |          0.93 |          1.75 |          2.92 |          4.01 |          1.42 |          2.4  |          3.31 |          4.67 |          2.12 |          3.03 |          3.32 |          3.56 |          1.29 |        nan    |        nan    |
| 3 guesses  |            0 |         0    |         0    |         0    |         0    |         0    |         0    |         0    |         0.05 |         1.23 |          0.82 |          1.65 |          3.2  |          4.03 |          1.6  |          2.53 |          3.61 |          4.77 |          2.11 |          2.9  |          3.56 |          4.36 |          1.55 |        nan    |        nan    |        nan    |
| 4 guesses  |            0 |         0    |         0    |         0    |         0    |         0    |         0    |         0.02 |         0.32 |         0.25 |          2.01 |          2.81 |          4.66 |          1.45 |          2.38 |          3.25 |          4.73 |          2.02 |          2.97 |          4.03 |          5.24 |          1.8  |        nan    |        nan    |        nan    |        nan    |
| 5 guesses  |            0 |         0    |         0    |         0    |         0    |         0    |         0    |         0.09 |         0.12 |         0.69 |          2.82 |          4.68 |          1.66 |          2.43 |          3.53 |          4.5  |          2.32 |          3.16 |          4.01 |          5.11 |          2.31 |        nan    |        nan    |        nan    |        nan    |        nan    |
| 6 guesses  |            0 |         0    |         0    |         0    |         0    |         0    |         0.06 |         0.03 |         0.22 |         1.15 |          4.78 |          1.74 |          2.5  |          3.37 |          5.04 |          2.21 |          2.65 |          3.86 |          5.36 |          2.44 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 7 guesses  |            0 |         0    |         0    |         0    |         0    |         0.02 |         0    |         0.05 |         0.46 |         2.3  |          2.03 |          2.63 |          3.47 |          5.39 |          2.38 |          3.15 |          3.95 |          5.26 |          2.54 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 8 guesses  |            0 |         0    |         0    |         0    |         0    |         0    |         0.05 |         0.16 |         0.89 |         0.67 |          2.97 |          4.15 |          4.79 |          2.18 |          2.99 |          3.73 |          5.47 |          2.1  |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 9 guesses  |            0 |         0    |         0    |         0    |         0.01 |         0.02 |         0.06 |         0.33 |         0.26 |         1.21 |          3.82 |          4.88 |          2.28 |          3.03 |          4.19 |          5.4  |          2.52 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 10 guesses |            0 |         0    |         0    |         0    |         0    |         0    |         0.19 |         0.08 |         0.46 |         1.91 |          5.48 |          2.28 |          3.13 |          4.35 |          5.36 |          2.56 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 11 guesses |            0 |         0    |         0    |         0    |         0    |         0.06 |         0.05 |         0.21 |         0.92 |         3.16 |          2.43 |          3.27 |          4.51 |          5.43 |          2.48 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 12 guesses |            0 |         0.01 |         0    |         0    |         0.02 |         0.01 |         0.07 |         0.45 |         1.2  |         1.07 |          3.29 |          4.3  |          5.82 |          2.8  |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 13 guesses |            0 |         0    |         0    |         0.02 |         0.02 |         0.05 |         0.23 |         0.61 |         0.47 |         1.64 |          4.67 |          6.01 |          2.55 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 14 guesses |            0 |         0    |         0.01 |         0    |         0    |         0.05 |         0.34 |         0.22 |         0.82 |         2.63 |          5.84 |          2.91 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 15 guesses |            0 |         0.01 |         0    |         0.01 |         0.01 |         0.12 |         0.05 |         0.37 |         1.27 |         3.25 |          2.8  |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 16 guesses |            0 |         0    |         0    |         0    |         0.02 |         0.03 |         0.19 |         0.62 |         1.75 |         1.68 |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 17 guesses |            0 |         0    |         0    |         0.02 |         0.01 |         0.1  |         0.23 |         0.99 |         0.77 |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 18 guesses |            0 |         0    |         0    |         0.01 |         0.04 |         0.13 |         0.33 |         0.39 |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 19 guesses |            0 |         0    |         0    |         0.02 |         0.07 |         0.26 |         0.25 |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 20 guesses |            0 |         0.01 |         0.01 |         0.03 |         0.09 |         0.06 |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 21 guesses |            0 |         0    |         0.01 |         0.1  |         0    |       nan    |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 22 guesses |            0 |         0    |         0    |         0.03 |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 23 guesses |            0 |         0    |         0    |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 24 guesses |            0 |         0    |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |
| 25 guesses |            0 |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |       nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |        nan    |


## VI. Data Analysis

(This data is from this simulation run and may vary slightly across simulations)

Notice: AIME qual % much lower on AMC 12 => harder questions

- Slow decay of average AMC score on both the 10 and 12 for same attempt count when guesses increased
- Apparent streaks in the guessing heat map visualizations => represent areas where guessing benefits
- I call these "cliffs" (sharp vertical drop-offs where adding a single blind guess causes the AIME qualification rate to plummet, immediately after climbing steadily for 1 to 3 guesses)
- Cliffs have a level (generation) associated with them. Because trading 4 blanks for guesses lowers your blank score by $4 \times 1.5 = 6$ points (the exact value of 1 correct answer), cliffs repeat every 4 guesses down a column. Each time you cross a cliff, you enter the next level ($n = 0, 1, 2, \dots$), which requires $+1$ more correct answer to qualify.
- Rising cliff levels for underdogs (AMC 12, 11 attempts): For a capability 2.0 student on the AMC 12 (whose average score is far below the 85 cutoff), each successive cliff level peaks higher than the last before dropping off:
  - Level 0 peak (1 guess): 2.89% -> cliff at 2 guesses: 0.93% ($-1.96$ percentage points)
  - Level 1 peak (5 guesses): 4.68% -> cliff at 6 guesses: 1.74% ($-2.94$ percentage points)
  - Level 2 peak (9 guesses): 4.88% -> cliff at 10 guesses: 2.28% ($-2.60$ percentage points)
  - Level 3 peak (13 guesses): 6.01% (global max) -> cliff at 14 guesses: 2.91% ($-3.10$ percentage points)
- Why the diagonal streaks appear (and abruptly fade out): The bright diagonal streak across the AMC 12 heatmap follows the line $a + g = 24$ (leaving exactly 1 blank). With 1 blank, 14 correct scores $14(6) + 1(1.5) = 85.5$ (qualifies, hovering between 5.11% and 6.01% across 10 to 20 attempts), whereas 0 blanks ($a + g = 25$) scores 84.0 and collapses to 2.10% to 2.91%. These streaks eventually stop or fade out for three reasons:
  - Physical boundary ($a + g = 25$): You run out of questions on the test, ending the diagonal instantly.
  - Low-attempt collapse: Toward the left side of the table, hitting $k$ correct answers requires an extreme streak of lucky 1-in-5 guesses, pushing odds near 0%.
  - Monte Carlo noise floor: At 10,000 iterations per strategy, sampling noise visually washes out the sharp cliff lines.
- Signal vs. variance (AMC 10 vs. AMC 12 peak locations): Comparing the two heatmaps flips where the optimal strategy sits depending on how close your capability is to the cutoff:
  - Near the cutoff (AMC 10): A capability 2.0 student has a realistic shot at solving 16 to 20 problems, so their solve probability on late problems still beats a 20% blind guess. The highest qualification peaks sit on the right side near almost all questions attempted: 12.99% at 20 attempts, 2 guesses (average score 80.91) and 12.98% at 21 attempts, 1 guess (average score 80.52).
  - Far below the cutoff (AMC 12): A capability 2.0 student hits a difficulty wall much earlier (average score peaks at 10 attempts, 66.1998). Attempting problems 12 to 25 barely beats blind guessing and uses up attempts without injecting the variance needed to reach 85. As a result, the global peak jumps to the left/middle at 11 attempts, 13 guesses (6.01%).
- Highest average score $\neq$ highest AIME qualification rate:
  - Highest average score strategy (capability 2.0, AMC 12): Attempt 10, guess 0 (66.1998 avg score, 0.00% AIME qual rate)
  - Highest AIME qualification rate strategy: Attempt 11, guess 13 (62.2452 avg score, 6.01% AIME qual rate)
  - Despite a drop in average score, the AIME qual rate increases because when a student's expected score is far below the cutoff (66 vs. 85), sacrificing guaranteed blank points for higher variance is the only way to open up a realistic path to qualification.

## VII. Mathematical Explanation (and more on cliffs)

The Monte Carlo simulation quantifies when and how guessing affects qualification probability and scoring.

These 'cliffs' come from the AMC scoring formula:

$$\text{Score} = 6k + 1.5b$$

where $k$ is the number of correct answers and $b$ is the number of blanks.

For an AIME cutoff $C$ ($100$ for AMC 10, $85$ for AMC 12) and $a$ attempted questions:
1. Minimum correct answers needed to qualify with $0$ guesses:
   $$k = \left\lceil \frac{C - 1.5(25 - a)}{6} \right\rceil$$
2. Minimum blanks needed to stay at or above $C$ with $k$ correct:
   $$b_{\min} = \left\lceil \frac{C - 6k}{1.5} \right\rceil$$
3. Maximum blind guesses before crossing the cliff:
   $$g_{\max} = (25 - a) - b_{\min}$$

Because trading 4 blanks for guesses drops the score by $4 \times 1.5 = 6$ points, the exact value of 1 correct answer, the optimal guess count always cycles in the aforementioned 3-2-1-0 pattern (see VI. Data Analysis).

For example, at 15 attempts on the AMC 10 (all correct):
- 0 guesses, 10 blanks: $15(6) + 10(1.5) = 105.0$ (qualifies with no room to spare; any miss drops the score to 99.0 and fails to qualify)
- 3 guesses, 7 blanks: $15(6) + 7(1.5) = 100.5$ (qualifies, sitting right above the 100 cutoff)
- 4 guesses, 6 blanks: $15(6) + 6(1.5) = 99.0$ (misses cutoff and requires $16$ correct instead; dropping below the cutoff represents the 'cliff,' where you can no longer afford a single miss on your 15 attempts)

About cliffs:

The formula for $g_{\max}$ above only locates the first cliff (Level 0, $g_0$). Because trading 4 blanks for 4 blind guesses drops the blank score by $4(1.5) = 6$ points (the exact value of 1 correct answer), cliffs repeat periodically in levels (generations) $n = 0, 1, 2, \dots$:

$$g_n = g_0 + 4n \qquad \text{and} \qquad k_n = k_0 + n$$

(subject to the physical limit $g_n \le 25 - a$, since you cannot guess more questions than remain unattempted).

Crossing from $g_n$ to $g_n + 1$ pushes the score for $k_n$ correct answers just below the cutoff $C$, forcing the student to hit $k_{n+1} = k_n + 1$ correct answers instead:

- Before the cliff ($g_n$): $6k_n + 1.5(25 - a - g_n) \ge C$ (qualifies with $k_n$ correct)
- After the cliff ($g_n + 1$): $6k_n + 1.5(25 - a - g_n - 1) < C$ (misses cutoff; requires $k_n + 1$ correct)

Whether crossing a cliff hurts or helps your peak odds in the next level depends on distance from the cutoff and how your solve probability compares to a 20% blind guess:

- Near the cutoff (e.g., AMC 10, 19 to 21 attempts): Each level generally has a lower peak than the last, because trading 4 guaranteed blanks (6 points) for 4 blind guesses (expected value $4 \times 0.2 \times 6 = 4.8$ points) is a net loss when you already have a realistic shot at qualifying. For a student who can still beat 20% odds on late problems, maximizing attempts and stopping at the 3-2-1-0 cliff yields the highest qualification rate.
- Far below the cutoff (e.g., AMC 12, 11 attempts): Each level can peak higher than the last, because blank-point safety cannot reach the cutoff on its own. Once expected score drops well below $C$, additional guesses inject variance that lets the upper tail of the score distribution clear the threshold.

## More on Cliff Generations and Fading

Why generations exist (the blank-to-correct trade):

Each generation is separated by a trade of 4 blanks for 4 blind guesses. Dropping 4 blanks removes $4(1.5) = 6$ guaranteed points, which is the exact value of 1 correct answer. In the scoring equation $\text{Score} = 6k + 1.5b$, removing 4 blanks reduces $b$ by 4, forcing $k$ to increase by 1 to stay at or above the cutoff $C$:

$$6(k + 1) + 1.5(b - 4) = 6k + 6 + 1.5b - 6 = 6k + 1.5b$$

Because the net score is identical, the entire cutoff boundary repeats in exact periods of 4 guesses. Moving from generation $n$ to generation $n + 1$ shifts the cliff position by $+4$ guesses and increases the required number of correct answers by $+1$.

Comparing generations by distance from the cutoff:

Crossing a cliff trades 4 guaranteed blank points ($6$ points) for 4 blind guesses (expected value $4 \times 0.2 \times 6 = 4.8$ points), creating an average loss of $1.2$ points per cycle. Even though the average score drops with every generation, the qualification rate behaves in two distinct ways:

- Near the cutoff (e.g., AMC 10 at 19 attempts): The student is already close enough to qualify on skill alone. Trading guaranteed blank points for blind-guess variance is usually a bad deal, so each new generation tends to peak lower than the previous one.
- Far below the cutoff (e.g., AMC 12 at 11 attempts): The student's expected score is too low for blank-point safety to matter. Crossing into higher generations increases score variance, widening the upper tail of the distribution so that each successive generation can actually peak higher than the last (2.89% at 1 guess, 4.68% at 5 guesses, 4.88% at 9 guesses, 6.01% at 13 guesses).

Why the cliffs and diagonal streaks abruptly stop or fade:

Mathematically, the 4-guess cliff cycle never stops repeating. On the heatmap, however, the bright diagonal streaks (lines of constant blank count, $b = 25 - a - g$) eventually terminate or dissolve into noise for three reasons:

- The 25-question physical wall ($a + g = 25$): Because a student cannot guess more questions than remain unattempted, every column ends at $g = 25 - a$. Any diagonal streak of constant blanks stops immediately when it hits the boundary where 0 blanks remain.
- Probability collapse at low attempts: Moving left on the table means attempting fewer problems and relying on more blind guesses. Even though the 1.5-point cliff still exists mathematically, reaching the required $k$ correct answers demands an increasingly unlikely streak of 1-in-5 blind guesses. The binomial tail probability shrinks toward 0%, causing the bright streak to fade smoothly into the background.
- The Monte Carlo noise floor: With 100,000 iterations, each 0.01% corresponds to just 10 simulated students. Once qualification rates drop below roughly 0.5%, random sampling variance becomes comparable in size to the discrete drop at the cliff itself. At that point, the sharp cliff edges visually break apart into faint speckles rather than clean diagonal lines.

## VIII. Conclusion

Through building and running this Monte Carlo simulation, several quantitative insights about AMC 10/12 strategy emerged:

-The Value of Strategic Guessing: The simulation demonstrates that blind guessing can be a statistically sound strategy
even when raw expected values suggest otherwise. Because contest scores are quantized, taking calculated guesses near AIME 
qualification thresholds significantly shifts expected outcomes.

-Quantized Guessing Patterns: The model revealed predictable, repeating optimal guessing cycles relative to a student's
current correct count (if you are taking AMC 10/12, guess following the 3-2-1-0 cycle)

### -Student capability can influence optimal strategy!

Using reverse parameter optimization, the simulation successfully converged on score distributions for the selected statistics  that mirror official MAA data, confirming that logistic and Gaussian probability modeling can reproduce some contest behavior, though not necessarily being proven as a fool-proof emulator.

## IX. Limitations & Future Directions:

-Just an approximation, mainly for population-level patterns, not a forecast of scoring

-Questions treated as independent events, in reality, real contest anxiety can cause cascading and multiplying performance shifts

-Idealized simulation, of course there are many other influencing  (and not constant) variables

-AOPS difficulty ratings and math capability is not well-defined, and real ability distribution is not known to follow it well

-Time constraints and management/pacing is not considered

-Questions in same section have same difficulty => though it doesn't matter much because it will produce similar data to if the data just had that difficulty as the average

In the future, I may explore:

-Time allocation & decision theory

-Markov Decision Process and anxiety

-Explore statistical distribution differences more in depth (e.g., left tail discrepancies)

-Other statistical markers/metrics

## X. Explore further on my Desmos demonstration:

https://www.desmos.com/calculator/xbnczxi87t

Preview:

<img width="402" height="379" alt="image" src="https://github.com/user-attachments/assets/8a926d65-fb51-4dfa-bc9d-da57466feb06" />
