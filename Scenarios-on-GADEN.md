# Scenarios on GADEN

### 1. 10x6 Maze
<img width="612" height="397" alt="resim" src="https://github.com/user-attachments/assets/bb437337-feb0-45d8-8753-65d61ff0036e" />

### 2. 10x6 Snake
<img width="601" height="405" alt="resim" src="https://github.com/user-attachments/assets/94229e8c-7673-4449-bc7b-f33f661c13b6" />

### 3. Outdoors
<img width="635" height="320" alt="resim" src="https://github.com/user-attachments/assets/7fb91409-37b1-4302-9ec6-580d47af1d05" />

### 4. 10x6 Central Obstacle
<img width="637" height="393" alt="resim" src="https://github.com/user-attachments/assets/d6e05dbb-75ba-4bc3-b267-263baccc2acc" />

<hr>

### Reported runtimes on similar studios

The runtimes are brought from the paper **An Evaluation of Gas Source Localization Algorithms for Mobile Robots**. The paper can be assessed from [here](https://dl.acm.org/doi/10.1145/3378184.3378220)

**Results on Outdoors**

| Algorithm | Success rate | Average time ± stdev (s) | Average distance ± stdev (m) |
| :--- | :---: | :---: | :---: |
| Surge-Cast | 5/5 | 114.40 ± 43.17 | 18.19 ± 7.75 |
| Spiral | 3/5 | 203.90 ± 34.65 | 14.91 ± 3.64 |
| Surge-Spiral | 5/5 | 50.50 ± 7.21 | 8.87 ± 1.33 |
| Particle Filter | 5/5 | 75.42 ± 49.95 | 13.75 ± 8.30 |

<br>

**Results on 10x6 central obstacle.**

| Algorithm | Success rate | Average time ± stdev (s) | Average distance ± stdev (m) |
| :--- | :---: | :---: | :---: |
| Surge-Cast | 5/5 | 77.76 ± 17.65 | 13.93 ± 3.30 |
| Spiral | 0/5 | - | - |
| Surge-Spiral | 5/5 | 83.88 ± 21.15 | 18.73 ± 4.74 |
| Particle Filter | 5/5 | 112.52 ± 5.23 | 17.51 ± 1.27 |

<br>

**Results on 10x6 snake.**

| Algorithm | Success rate | Average time ± stdev (s) | Average distance ± stdev (m) |
| :--- | :---: | :---: | :---: |
| Surge-Cast | 5/5 | 182.42 ± 55.64 | 21.45 ± 1.74 |
| Spiral | 0/5 | - | - |
| Surge-Spiral | 5/5 | 194.98 ± 23.52 | 26.59 ± 3.52 |
| Particle Filter | 5/5 | 229.30 ± 27.65 | 28.55 ± 2.39 |