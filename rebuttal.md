***For Reviewer Sikn***

**Response to W1, Q1, Q2 about 1D FFT, Parameter Ordering & 2D FFT.**

**Table1: Impact of flatten order on conv layers ([Out, In, H, W]), $\alpha = 0.1$.**

| Method | CIFAR-10 | CIFAR-100 |
| :--- | :---: | :---: |
| FedAvg | 57.09 | 29.15 |
| 0123 (ours) | 78.67 | 40.87 |
| 0231 | 76.39 | 39.92 |
| 0312 | 75.75 | 39.10 |
| 3210 | 56.18 | 26.39 |
| 1230 | 57.17 | 26.22 |
| 2130 | 56.69 | 26.28 |
| 2310 | 56.98 | 25.82 |
| 2d fft | 74.93 | 31.96 |
| Random after flatten | 58.18 | 28.35 |

**Response to W2, Q3 about Performance in Near-IID.**
**Table2: Test accuracy (%) on three datasets under near-IID ($\alpha=100$) setting.**

| Method | CIFAR-10 | CIFAR-100 | Tiny-ImageNet |
| :--- | :---: | :---: | :---: |
| FedAvg | 81.28 | 40.90 | 34.00 |
| FedProx | 81.62 | 40.56 | 33.73 |
| FedDyn | 85.42 | 46.45 | 37.69 |
| SCAFFOLD | 83.22 | 43.31 | 37.18 |
| FedCM | 86.36 | 43.86 | 23.56 |
| FedSAM | 81.42 | 39.50 | 34.23 |
| FedDisco | 81.30 | 40.00 | 33.25 |
| FedAWA | 81.51 | 40.32 | 33.93 |
| FedLWS | 81.52 | 39.73 | 34.75 |
| Our Method | 86.74 | 49.36 | 38.29 |


***For Reviewer k2oH***

**Table 3: Hyperparameter search spaces for all methods.**
| **Method** | **Hyperparameter(s) / Search Space** |
| :--- | :--- |
| Common|  $lr \in \{0.01, 0.05, 0.1\}$ |
| FedProx | $\mu \in \{0.001, 0.01, 0.1\}$ |
| FedDyn |  $\alpha \in \{0.001, 0.01, 0.1\}$ |
| FedCM | $\alpha \in \{0.01, 0.05, 0.1\}$ |
| FedSAM | $\rho \in \{0.01, 0.05, 0.1\}$ |
| FedAWA | Server epoch $\in \{1, 3, 5\}$ |
| FedLWS | $\beta \in \{0.01, 0.03, 0.05\}$ |
| FedDisco |  $disco-a \in \{0.4, 0.5, 0.6\}$|
| Ours| $r \in \{0.03, 0.05, 0.07\}$ |
| FedAvg & SCAFFOLD |  $lr \in \{0.01, 0.03, 0.05, 0.07, 0.09, 0.1, 0.11, 0.13, 0.15\}$ |

**Table 4: Peak test accuracy under optimal hyperparameter configurations.**
| Method | CIFAR-10 Best Params (LR / Specific) | CIFAR-10 Acc (%) | CIFAR-100 Best Params (LR / Specific) | CIFAR-100 Acc (%) |
| :--- | :---: | :---: | :---: | :---: |
| FedAvg | 0.05 / - | 59.29 | 0.1 / - | 29.15 |
| FedProx | 0.1 / 0.001 | 59.44 | 0.1 / 0.001 | 28.54 |
| FedDyn | 0.05 / 0.1 | 71.92 | 0.05 / 0.1 | 38.01 |
| SCAFFOLD | 0.05 / - | 59.85 | 0.07 / - | 29.87 |
| FedCM | 0.05 / 0.1 | 70.85 | 0.1 / 0.1 | 27.98 |
| FedSAM | 0.05 / 0.01 | 58.21 | 0.1 / 0.01 | 31.17 |
| FedAWA | 0.1 / 5 | 59.66 | 0.1 / 1 | 28.90 |
| FedLWS | 0.05 / 0.01 | 60.17 | 0.1 / 0.01 | 28.29 |
| FedDisco | 0.05 / 0.5 | 59.67 | 0.1 / 0.6 | 29.44 |
| **Ours** | **0.1 / 0.05** | **78.67** | **0.1 / 0.07** | **42.49** |


**Table 5: Round=800 with $\alpha = 0.1$.**
| Method | CIFAR-10 | CIFAR-100 |
| :--- | :---: | :---: |
| FedAvg | 71.21 | 38.19 |
| FedCM | 79.00 | 38.29 |
| FedDyn | 75.28 | 38.64 |
| SCAFFOLD | 77.85 | 41.89 |
| FedAWA| 75.59 | 37.39 |
| Ours | 83.51 | 45.22 |

***For Reviewer Fvwm***

**Response to W1 and Q2 about Evaluation protocol.**

**Table 6: Results over three runs with different random seeds. Accuracy (mean ± std) is reported for CIFAR-10, CIFAR-100, and Tiny-ImageNet under different data heterogeneity settings ($\alpha$).**

| Method | CIFAR-10 ($\alpha=0.6$) | CIFAR-10 ($\alpha=0.1$) | CIFAR-100 ($\alpha=0.6$) | CIFAR-100 ($\alpha=0.1$) | Tiny-ImageNet ($\alpha=0.6$) | Tiny-ImageNet ($\alpha=0.1$) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| FedAvg | 77.02 ± 0.79 | 58.40 ± 1.30 | 35.37 ± 0.89 | 28.88 ± 0.42 | 31.22 ± 0.24 | 25.82 ± 0.74 |
| FedProx | 77.01 ± 0.36 | 58.29 ± 0.85 | 36.60 ± 1.81 | 28.29 ± 0.72 | 31.94 ± 0.74 | 25.47 ± 0.76 |
| FedDyn | 82.18 ± 0.22 | 69.34 ± 1.62 | 42.78 ± 1.47 | 34.54 ± 1.46 | 35.14 ± 0.12 | 30.32 ± 0.34 |
| SCAFFOLD | 78.23 ± 0.66 | 56.00 ± 2.40 | 40.04 ± 0.67 | 28.83 ± 0.63 | 34.87 ± 0.62 | 27.18 ± 0.49 |
| FedCM | 84.03 ± 0.21 | 66.55 ± 1.73 | 38.25 ± 2.92 | 28.24 ± 0.92 | 22.59 ± 0.52 | 14.33 ± 1.44 |
| FedSAM | 75.88 ± 0.13 | 57.05 ± 0.51 | 35.59 ± 0.49 | 27.52 ± 0.39 | 29.56 ± 2.44 | 25.56 ± 0.11 |
| FedDisco | 76.71 ± 0.66 | 58.40 ± 0.92 | 36.27 ± 1.25 | 27.87 ± 0.58 | 32.30 ± 1.24 | 25.76 ± 0.42 |
| FedAWA | 76.49 ± 0.55 | 58.11 ± 1.14 | 36.10 ± 1.05 | 28.12 ± 0.46 | 31.94 ± 0.91 | 25.65 ± 0.30 |
| FedLWS | 76.77 ± 0.80 | 58.29 ± 0.55 | 36.33 ± 1.28 | 27.84 ± 0.38 | 31.64 ± 0.06 | 25.73 ± 0.19 |
| **Ours** | **85.11 ± 0.11** | **78.05 ± 1.88** | **45.99 ± 1.12** | **40.16 ± 0.64** | **36.73 ± 0.38** | **31.55 ± 0.19** |

**Response to W2 about Incomplete Baselines on Additional Datasets.**

**Table 7: Results on BloodMNIST**

| Method | BloodMNIST ($\alpha=0.6$) | BloodMNIST ($\alpha=0.1$) |
| :--- | :---: | :---: |
| FedAvg | 91.05 | 84.18 |
| SCAFFOLD | 90.91 | 81.99 |
| FedAWA | 91.49 | 83.83 |
| FedDyn | 93.80 | 89.36 |
| **Our Method** | **94.12** | **90.38** |


**Table 8: Results on FEMNIST with client active ratio = 0.05 and 0.1**

| Method | Active Ratio = 0.05 | Active Ratio = 0.1 |
| :--- | :---: | :---: |
| FedAvg | 78.95 | 78.02 |
| SCAFFOLD | 75.16 | 77.48 |
| FedAWA | 79.00 | 78.46 |
| FedDyn | 79.85 | 80.29 |
| **FedAvg + Our Method** | **81.58** | **82.56** |


**Table 9: Results on CIFAR-10-C and CIFAR-100-C using ResNet-20 with 15 clients. The corruption severity is set to 3 and the client active ratio is 0.5.**
| Method | CIFAR-10-C | CIFAR-100-C |
| :--- | :---: | :---: |
| FedAvg | 82.91 | 46.21 |
| FedDyn | 83.38 | 50.33 |
| FedCM | 83.46 | 33.23 |
| SCAFFOLD | 82.75 | 46.82 |
| **FedAVG + Our Method** | **83.89** | **50.48** |
| **SCAFFOLD + Our Method** | **83.83** | **50.88** |


**Table 10: Performance comparison across the spectrum of data decentralization and heterogeneity. In Centralized learning, the baseline is standard SGD; in Federated learning, the baseline is FedAvg. While our spectral filtering slightly degrades performance in standard centralized training (where gradients are unbiased), it provides increasingly massive gains as data becomes more decentralized and heterogeneous.**
| Training Setting | CIFAR-10 Baseline | CIFAR-10 Ours | CIFAR-10 $\Delta$ | CIFAR-100 Baseline | CIFAR-100 Ours | CIFAR-100 $\Delta$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Centralized (IID)** | **92.87** | 92.22 | -0.65 | **68.66** | 67.09 | -1.57 |
| **FL Near-IID ($\alpha=100$)** | 81.28 | **86.74** | +5.46 | 40.90 | **49.36** | +8.46 |
| **FL Non-IID ($\alpha=5$)** | 79.58 | **86.77** | +7.19 | 38.81 | **48.60** | +9.79 |
| **FL Non-IID ($\alpha=0.6$)** | 76.72 | **85.26** | +8.54 | 36.09 | **46.66** | +10.57 |
| **FL Non-IID ($\alpha=0.1$)** | 57.09 | **78.67** | +21.58 | 29.15 | **40.87** | +11.72 |




### Table 11:Grid search results for FedDyn hyper-parameters 

| $\mathrm{lr} \setminus \alpha$ | 0.001 | 0.01 | 0.1 | 0.15 | 0.2 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| ***CIFAR-10*** | | | | | |
| 0.01 | 61.81 | 62.36 | 65.67 | 68.04 | 68.99 |
| 0.05 | 68.76 | 70.31 | **73.05** | 71.38 | 69.11 |
| 0.1  | 70.12 | 71.36 | 71.05 | 64.14 | 61.19 |
| 0.15 | 70.95 | 69.95 | 62.24 | 56.78 | 51.14 |
| 0.2  | 69.21 | ---   | ---   | ---   | ---   |
| ***CIFAR-100***| | | | | |
| 0.01 | 27.15 | 27.33 | 30.52 | 31.51 | 31.79 |
| 0.05 | 35.22 | 35.90 | **38.75** | 37.32 | 35.32 |
| 0.1  | 36.39 | 35.90 | 35.87 | 33.67 | 30.81 |
| 0.15 | 36.75 | 36.19 | 33.36 | 28.81 | 25.61 |
| 0.2  | 35.26 | ---   | ---   | ---   | ---   |
