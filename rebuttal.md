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

**Table 11:Grid search results for FedDyn hyper-parameters.** 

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

**Table 12:Grid search results for FedCM hyper-parameters.**

| $\mathrm{lr} \setminus \alpha$ | 0.01 | 0.05 | 0.1 | 0.15 | 0.2 | 0.25 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| ***CIFAR-10*** | | | | | | |
| 0.01 | 34.42 | 68.50 | 68.75 | 66.53 | 66.78 | ---   |
| 0.05 | 32.62 | 61.96 | 70.97 | **71.24** | 70.28 | 68.79 |
| 0.1  | 30.04 | 55.21 | 67.46 | 69.58 | 69.72 | ---   |
| 0.15 | 28.24 | 51.46 | 60.76 | 66.10 | 66.79 | ---   |
| ***CIFAR-100***| | | | | | |
| 0.01 | 2.27  | 23.15 | 26.46 | 26.92 | 27.71 | ---   |
| 0.05 | 2.88  | 24.39 | 33.62 | **35.31** | 35.25 | 34.18 |
| 0.1  | 2.70  | 23.73 | 28.81 | 31.40 | 31.45 | ---   |
| 0.15 | 3.67  | 18.14 | 23.95 | 26.67 | 29.75 | ---   |

**Table13:Grid search results for FedAWA hyper-parameters.**

| $\mathrm{lr} \setminus \text{server-epoch}$ | 1 | 3 | 5 | 6 | 7 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| ***CIFAR-10*** | | | | | |
| 0.01 | 58.74 | 58.59 | 58.40 | 58.54 | 58.39 |
| 0.05 | 59.35 | 58.56 | 58.60 | 58.07 | 58.91 |
| 0.1  | 58.05 | 58.19 | **59.68** | 58.51 | 58.65 |
| 0.15 | 54.90 | 55.42 | 58.58 | 56.84 | 57.53 |
| ***CIFAR-100***| | | | | |
| 0.01 | 22.98 | 22.73 | 22.57 | 22.53 | 22.45 |
| 0.05 | 28.42 | 28.34 | 28.00 | 28.84 | 28.39 |
| 0.1  | 28.12 | 29.18 | 28.76 | 28.65 | 28.42 |
| 0.15 | 28.89 | **29.49** | 28.85 | 29.23 | 28.27 |
| 0.2  | 28.14 | 28.28 | ---   | ---   | ---   |



**Table14:Grid search results for FedProx hyper-parameters.**

| $\mathrm{lr} \setminus \mu$ | 0.0003 | 0.0005 | 0.001 | 0.005 | 0.01 | 0.1 | 0.2 | 0.5 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ***CIFAR-10*** | | | | | | | | |
| 0.01 | ---   | 58.87 | 58.97 | 59.05 | 58.99 | 58.92 | ---   | ---   |
| 0.05 | ---   | 58.67 | 58.83 | 59.18 | 58.89 | **59.25** | 58.25 | 55.43 |
| 0.1  | ---   | 57.72 | 58.13 | 58.34 | 58.00 | 57.57 | ---   | ---   |
| 0.15 | ---   | 56.75 | 58.41 | 55.10 | 57.39 | 54.67 | ---   | ---   |
| ***CIFAR-100***| | | | | | | | |
| 0.01 | ---   | 22.80 | 22.83 | 22.99 | 22.89 | 22.71 | ---   | ---   |
| 0.05 | ---   | 29.07 | 28.63 | 28.38 | 28.84 | 26.64 | ---   | ---   |
| 0.1  | 28.77 | **29.21** | 28.75 | 28.58 | 28.53 | 27.83 | ---   | ---   |
| 0.15 | ---   | 28.37 | 29.01 | 28.06 | 28.61 | 26.83 | ---   | ---   |



**Table15:Grid search results for FedLWS hyper-parameters.**

| $\mathrm{lr} \setminus \beta$ | 0.001 | 0.005 | 0.01 | 0.1 | 0.3 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| ***CIFAR-10*** | | | | | |
| 0.01 | 58.32 | 58.12 | 59.22 | 59.05 | 57.61 |
| 0.05 | 59.15 | 58.32 | **59.71** | 58.39 | 58.30 |
| 0.1  | 58.94 | 57.45 | 58.69 | 58.57 | 57.91 |
| 0.15 | 57.62 | 57.24 | 57.68 | 57.12 | 57.14 |
| ***CIFAR-100***| | | | | |
| 0.01 | 21.23 | 22.96 | 23.47 | 23.34 | 22.96 |
| 0.05 | 28.60 | 28.66 | 29.34 | 28.70 | 27.81 |
| 0.1  | 28.78 | 28.81 | **29.65** | 29.12 | 29.00 |
| 0.15 | 28.14 | 28.31 | 29.11 | 28.76 | 28.62 |



**Table16:Grid search results for FedSAM hyper-parameters.**

| $\mathrm{lr} \setminus \rho$ | 0.0005 | 0.001 | 0.005 | 0.01 | 0.05 | 0.1 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| ***CIFAR-10*** | | | | | | |
| 0.01 | ---   | 58.42 | 56.98 | 55.88 | 44.88 | 37.80 |
| 0.05 | 58.78 | **59.18** | 57.81 | 58.27 | 52.00 | 44.39 |
| 0.1  | ---   | 57.43 | 57.62 | 57.33 | 52.30 | 47.18 |
| 0.15 | ---   | 57.93 | 57.17 | 56.15 | 50.90 | 45.26 |
| ***CIFAR-100***| | | | | | |
| 0.01 | ---   | 22.59 | 21.59 | 21.12 | 14.21 | 11.22 |
| 0.05 | ---   | 28.60 | 27.00 | 26.47 | 22.99 | 19.84 |
| 0.1  | 28.65 | **28.84** | 28.60 | 28.80 | 26.69 | 23.19 |
| 0.15 | ---   | 25.35 | 23.17 | 21.08 | 20.30 | 18.25 |


**Table17:Grid search results for FedDisco hyper-parameters.**

| $\mathrm{lr} \setminus \text{disco-a}$ | 0.4 | 0.5 | 0.55 | 0.6 | 0.7 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| ***CIFAR-10*** | | | | | |
| 0.01 | 59.14 | 59.03 | 59.08 | 59.18 | 59.08 |
| 0.05 | 59.02 | 59.26 | 59.28 | 59.05 | 58.78 |
| 0.1  | 58.17 | 59.25 | **59.64** | 59.16 | 59.11 |
| 0.15 | 57.30 | 58.72 | 58.76 | 58.19 | 57.62 |
| ***CIFAR-100***| | | | | |
| 0.01 | 22.88 | 23.04 | 23.13 | 22.96 | 22.81 |
| 0.05 | 28.55 | 28.62 | 28.82 | 28.59 | 28.33 |
| 0.1  | 28.48 | **28.94** | 28.11 | 28.78 | 27.98 |
| 0.15 | 28.36 | 28.48 | 28.38 | 28.87 | 28.16 |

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




