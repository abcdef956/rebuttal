---
title: 無標題

---

***Reviewer1***

**Response to W1, Q1, Q2 about 1D FFT, Parameter Ordering & 2D FFT.**

**Sensitivity Analysis:** Our analysis validates that SpecGradFilter relies on semantic locality, not noise regularization. Default 1D flattening follows the contiguous memory layout: **[Out, In, H, W] (indexed 0,1,2,3)**. 

We tested various arrangements on ResNet-20 ($\alpha=0.1$): random permutation destroys performance. FL drift is a macro-semantic, cross-channel discrepancy. **Orders (e.g., 0123, 0231)** place "Out" in the outermost loop, mapping cross-channel drift to low-frequencies while keeping intra-kernel spatial structures (H, W) in high-frequencies. Conversely, **placing "Out" last (e.g., 2310, 3210)** hides macro-drift in high-frequency oscillations, bypassing our high-pass filter and dropping performance below FedAvg.

**1D vs. 2D FFT:** We implemented per-kernel 2D FFT. While 2D FFT beats FedAvg on C10, it lags our 1D FFT, aligning with our hypothesis:
* **Mechanism Gap:** Drift is primarily a *cross-channel* phenomenon, not an *intra-kernel* anomaly. 2D FFT only smooths isolated $3\times3$ grids, missing inter-filter divergence. Our 1D flattening concatenates channels to capture and filter global cross-channel drift.
* **Efficiency:** Executing thousands of independent $3\times3$ 2D FFTs incurs severe memory/looping overhead. Our single 1D FFT on a contiguous array is significantly faster and more computationally efficient.

**Table1: Impact of flatten order on conv layers ([Out, In, H, W]). $\alpha = 0.1$.**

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

**Response to W1 about Theory Assumptions.**
We agree our assumptions formalize empirical evidence (Fig 1) rather than first principles. However, this bridges "Spectral Drift Bias" and rigorous convergence; unlike standard bounds assuming unstructured noise, we provide the  **spectral-aware FL theory**. Tying these bounds to data properties (e.g., $\alpha$ vs $\delta_{low}$) remains an open challenge, which we will explicitly discuss in an added "Limitations & Future Directions" section.

**Response to W2, Q3 about Performance in Near-IID.** Under a near-IID setting ($\alpha=100$), SpecGradFilter does not degrade performance; instead, it consistently improves accuracy (e.g., +8.46% on CIFAR-100 over FedAvg), outperforming baselines such as FedDyn and SCAFFOLD. Even with identical global label distributions, local stochasticity from mini-batch sampling induces variance across clients. Filtering low-frequency gradient components acts as an implicit regularizer, suppressing macro-level noise and promoting a more stable consensus trajectory. This demonstrates that SpecGradFilter is not limited to heterogeneity mitigation, but serves as a general plug-and-play optimizer that improves generalization in FL.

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

**Response to W2, Q4 about Metric Bias.** :We apologize for the Table 4 caption typo. We did not use FedAvg's peak as the stopping condition. As stated (p.8, L429), we used a fixed absolute target accuracy for all methods. Timing stopped exactly when each method reached this same threshold, ensuring fair speedup comparisons. 

**Response to W3 about Related Work**
We thank the reviewer for this suggestion. We note that server-side re-aggregation methods (e.g., FedAWA, FedDisco) were already discussed in the original manuscript (Page 2, Line 73). Following the reviewer’s advice, we further expand the comparison to additional paradigms:
(1) Gradient Projection and Denoising. Methods such as FedSOL mitigate client drift via adversarial perturbations and projection-like updates, often requiring auxiliary optimization or additional states. In contrast, SpecGradFilter is a lightweight, zero-memory operator that avoids explicit projection.
(2) Global State Filtering. Approaches like Mime address drift temporally by introducing server-side momentum across rounds. SpecGradFilter instead performs structural filtering within a single local update, directly suppressing cross-channel drift in the parameter space.
These additions clarify that SpecGradFilter fundamentally differs by addressing drift structurally, rather than via temporal correction or projection-based mechanisms.



***Reviewer2***
**Response to W1, Q1, Q2 about Fair Experimental Baseline Comparisons & Tuning Protocol.**
We sincerely thank the reviewer for pushing us toward a more rigorous evaluation standard. 

*(1) Clarification of Original Protocol:*
Our uniform system setup (participation, local epochs) is a standard protocol (FedAWA, FedLWS) to isolate algorithmic merit. As detailed in Appx D.4, we tuned method-specific hyperparameters (e.g., $\mu$, $\alpha$, $\rho$) to their recommended optima for fair comparison. Furthermore, Fig 3 demonstrates that SpecGradFilter's superiority is robust across diverse configurations, including varying total clients, local epochs, and active participation ratios.

*(2) New Equal-Budget Hyperparameter Tuning Protocol:* 
We completely agree that comparing optimal configurations is the gold standard. Following your advice, we have conducted a grid search all baselines. To ensure absolute fairness, we bounded the tuning budget to a maximum of **9 trial configurations** per method. For advanced baselines with specific structural or regularization terms, we performed a rigorous 2D Grid Search combining the base learning rate with their primary algorithm-specific hyperparameter. 

The exact search spaces are defined as follows:

**Tab 1: Hyperparameter search spaces for all methods.**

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
| FedAvg & SCAFFOLD |  $lr \in \{0.01, 0.03, 0.05, 0.07, 0.09, 0.11, 0.13, 0.15, 0.17\}$ |

Under this protocol, we selected the configuration that yielded the highest peak validation accuracy for each method. The peak performances are summarized in Tab 2.

**Tab 2: Peak test accuracy under optimal hyperparameter configurations.**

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

As results show, while exhaustive tuning raises baseline upper bounds, our method maintains a substantial lead even when competitors operate at their optimal peaks. This confirms our gains stem from spectral drift filtering, not suboptimal baseline tuning.

*(3) Extended Budget:*
Moreover，we extended the communication rounds from 300 to 800. As Tab 3 shows, nearly tripling the convergence time does not alter the performance hierarchy. SpecGradFilter still significantly outperforms all baselines, proving our gains stem from algorithmic superiority, not truncated budgets. SpecGradFilter is not a standalone competitor reliant on tuning. It is a lightweight, plug-and-play module that seamlessly integrates with existing optimizers to provide consistent, orthogonal improvements, regardless of their hyperparameter states.

**Tab3: Round=800 with $\alpha = 0.1$.**

| Method | CIFAR-10 | CIFAR-100 |
| :--- | :---: | :---: |
| FedAvg | 71.21 | 38.19 |
| FedCM | 79.00 | 38.29 |
| FedDyn | 75.28 | 38.64 |
| SCAFFOLD | 77.85 | 41.89 |
| FedAWA| 75.59 | 37.39 |
| Ours | 83.51 | 45.22 |

**Response to Q3 about Tuning Burden**
Regarding the practical tuning burden, SpecGradFilter is highly efficient. Baselines (FedDyn, FedProx, FedSAM) require costly co-tuning of the base learning rate and specific penalty scalars ($\alpha,\mu,\rho$). Conversely, our sole hyperparameter, the filtering ratio r, is remarkably robust. Fig 4 demonstrates substantial gains for r anywhere between 0.01 and 0.1 without exhaustive fine-tuning. Thus, SpecGradFilter achieves superior performance at a tuning cost comparable to standard FedAvg.

**Response to limitation section.**
1.In centralized settings, low-frequency signals are valid, not noise. Suppressing them degrades performance. It is an FL-specific tool, not a universal SGD replacement.
2.We currently apply a uniform frequency threshold. Since layers (shallow vs. deep) capture different abstractions and drift differently, adaptive layer-wise thresholding is a future research goal.




***Reviewer3***
**Response to W1 and Q2 about Evaluation protocol.**

We appreciate this valuable suggestion. We have re-run our main experiments using 3 different random seeds and will update the final tables to report the mean ± standard deviation. The new results (see table below) demonstrate:

**Robust Performance:** SpecGradFilter consistently achieves the highest mean accuracy, ruling out the influence of a "lucky" random seed.

**Algorithmic Stability:** Our method achieves notably low variance under heterogeneous settings, outperforming most baselines, with ±0.11 on CIFAR-10 ($\alpha=0.6$) and ±0.19 on Tiny-ImageNet ($\alpha=0.1$).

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

---

**Response to W2 about Incomplete Baselines on Additional Datasets.**

We have added comparisons against FedDyn on BloodMNIST and FEMNIST, although the limited rebuttal time precluded us from including the Yahoo dataset. SpecGradFilter consistently achieves the highest accuracy across the evaluated datasets, confirming its robust generalization beyond standard visual benchmarks.

| Method | BloodMNIST ($\alpha=0.6$) | BloodMNIST ($\alpha=0.1$) |
| :--- | :---: | :---: |
| FedAvg | 91.05 | 84.18 |
| SCAFFOLD | 90.91 | 81.99 |
| FedAWA | 91.49 | 83.83 |
| FedDyn | 93.80 | 89.36 |
| **Our Method** | **94.12** | **90.38** |


| Method | Active Ratio = 0.05 | Active Ratio = 0.1 |
| :--- | :---: | :---: |
| FedAvg | 78.95 | 78.02 |
| SCAFFOLD | 75.16 | 77.48 |
| FedAWA | 79.00 | 78.46 |
| FedDyn | 79.85 | 80.29 |
| **FedAvg + Our Method** | **81.58** | **82.56** |
---

**Response to Q1 about Generality beyond label shift.**

To validate our method under severe feature shifts, we conducted new experiments on CIFAR-10-C and CIFAR-100-C using ResNet20. We distributed data among 15 clients (each with one unique severity-3 corruption) and trained for 300 rounds with a 0.5 participation ratio. The results confirm that by filtering low-frequency components, SpecGradFilter removes client-specific corruption biases while preserving underlying semantic features.

| Method | CIFAR-10-C | CIFAR-100-C |
| :--- | :---: | :---: |
| FedAvg | 82.91 | 46.21 |
| FedDyn | 83.38 | 50.33 |
| FedCM | 83.46 | 33.23 |
| SCAFFOLD | 82.75 | 46.82 |
| **FedAVG + Our Method** | **83.89** | **50.48** |
| **SCAFFOLD + Our Method** | **83.83** | **50.88** |
---

**Response to Q3: When low-frequency suppression hurts.**

Following your suggestion, we evaluate centralized SGD as a heterogeneity-free reference. In centralized learning, gradients are unbiased, and low-frequency components encode valid global structure; suppressing them removes useful signal and slightly degrades performance.
In FL, however, local updates reshape this spectrum. Under Non-IID data, low frequencies are dominated by client-specific bias. Removing them mitigates drift while preserving shared high-frequency information. As shown in the table below, the $\Delta$ trend confirms that SpecGradFilter is not a general SGD replacement, but a targeted gradient preconditioner for reducing trajectory divergence in distributed optimization.

| Training Setting | CIFAR-10 Baseline | CIFAR-10 Ours | CIFAR-10 $\Delta$ | CIFAR-100 Baseline | CIFAR-100 Ours | CIFAR-100 $\Delta$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Centralized (IID)** | **92.87** | 92.22 | -0.65 | **68.66** | 67.09 | -1.57 |
| **FL Near-IID ($\alpha=100$)** | 81.28 | **86.74** | +5.46 | 40.90 | **49.36** | +8.46 |
| **FL Non-IID ($\alpha=5$)** | 79.58 | **86.77** | +7.19 | 38.81 | **48.60** | +9.79 |
| **FL Non-IID ($\alpha=0.6$)** | 76.72 | **85.26** | +8.54 | 36.09 | **46.66** | +10.57 |
| **FL Non-IID ($\alpha=0.1$)** | 57.09 | **78.67** | +21.58 | 29.15 | **40.87** | +11.72 |



***Reviewer 4***

**Response to W1, Q1 about Missing Sparsification Baselines.** 

We greatly appreciate the reviewer for directing us to [1, FedPE] and [2, FedCSPACK]. We completely agree that tackling data heterogeneity under severe resource constraints (e.g., communication bandwidth and system capacity) is a highly critical frontier in FL. In our camera-ready version, we will expand our Related Work to explicitly discuss these two excellent methods and clarify the conceptual boundary and synergy between them and SpecGradFilter:

Our work and the suggested baselines operate on two fundamentally different tracks. SpecGradFilter focuses purely on **dense optimization trajectory correction**. It assumes a standard dense communication pipeline and uses spectral filtering intra-client to maximize the performance ceiling of the global model. 

In contrast, both [1] and [2] are primarily **communication-efficient sparsification frameworks**. 
- **[1, FedPE]** utilizes adaptive pruning-expanding to search for personalized local subnets (Lottery Ticket Networks), saving bandwidth by transmitting different model footprints.
- **[2, FedCSPACK]** achieves communication efficiency by having clients flatten and share only a sparse subset of parameters (Top-k packages). The server then reconstructs a global model using a complex dual-weight mask aggregation.

Although their source code is publicly available, porting and adapting these intricate sparsification pipelines to our specific experimental framework within the stringent rebuttal window, while ensuring a perfectly fair, equal-budget hyperparameter alignment under identical data splits and network architectures remains practically difficult.

A hastily implemented and improperly tuned comparison would be academically unfair to both their methods and ours. Therefore, given the severe time constraints, we focus on highlighting our theoretical orthogonality and potential synergy, rather than forcing an apples-to-oranges numerical comparison.

Crucially, because SpecGradFilter acts as a localized gradient pre-conditioner without altering the network's architectural footprint or communication protocol, it is strictly orthogonal to model sparsification. A highly promising future direction is to apply SpecGradFilter to stabilize the local dense gradients *prior* to FedCSPACK's Top-k parameter packaging. This combination could yield a global model that is both highly robust to drift and extremely communication-efficient.

**Response to W2, Q2 about Algorithm Placement.**
We agree with this suggestion. In the final version, we will move Algorithm 1 from the Appendix into the main text to ensure clarity and completeness.

**Response to W3, Q3 about Clarifying "Low-Frequency" Terminology.** 
We appreciate the suggestion to rigorously define this core concept. We will add a dedicated subsection in the final version to formalize both the mathematical and physical interpretations:

*(1) Mathematical Definition:* Applying a 1D FFT to a flattened gradient vector transforms spatial sequential data into the frequency domain. Here, "low-frequency" components represent global macro-statistical trends, such as mean shifts and large-scale moving averages. Suppressing them mathematically equates to a global statistical detrending operation. 

*(2) Physical Interpretation:* In the standard contiguous memory layout `[Out_channels, In_channels, Height, Width]`, the outer dimensions (e.g., `Out_channels`) change the slowest when flattened. Thus, low frequencies physically capture macro-level, cross-channel, and inter-filter weight variations. Client drift under general distributional shifts (e.g., label skew or feature corruptions) is fundamentally a macro-statistical and macro-semantic disagreement, which naturally concentrates in this low-frequency spectrum. (We have also empirically validated this structural mapping through extensive permutation sensitivity experiments; please refer to our response to Weakness 1 of Reviewer Sikn for detailed results.) 

*(3) High-Frequency Contrast:* Conversely, the innermost dimensions (`Height`, `Width`) change the fastest. High-frequency components encode micro-level, intra-kernel spatial structures (e.g., universal edge detectors). Since these are universally shared across clients, they represent the optimization consensus.
