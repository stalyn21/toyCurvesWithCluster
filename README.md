# toyCurvesWithCluster: K-means on a moving curve with noise

**[Versión en español](README.es.md)**

> **Archived.** A Machine Learning course practical from December 2020, kept as it was written. The scripts still run, but the Fisher's criterion values are computed incorrectly (see [Known issues](#known-issues)), so the J table and plot should not be read as results.

A 2-D curve that rises in an arc frame by frame (the *moving curve*) is generated, all frames are stacked into one data matrix, and K-means splits it into K clusters. The practical asked how noise on the Y coordinate and the number of clusters change the clusters, and to measure it with Fisher's criterion J. The full assignment is in [`PracticalsML_Moving_curve_toy_example.pdf`](PracticalsML_Moving_curve_toy_example.pdf).

![Moving curve split into clusters](images/wiithoutNormalize/clustering.png)

## The scripts

| File | What it does |
|---|---|
| [`toy_data_generation.m`](toy_data_generation.m) | Question 1: builds the frame matrix X for `Nf` frames of `N` samples and plots the frames one by one. No noise and no clustering |
| [`toy_data_generation_1.m`](toy_data_generation_1.m) | Questions 2 and 3: same curve plus noise `v` on Y, normalization of X, K-means with `K` clusters, Fisher's criterion J and the plot of the clusters |
| [`newkmeans.m`](newkmeans.m) | K-means with random initial centers and Euclidean distance, adapted from [a gist by eminaksehirli](https://gist.github.com/eminaksehirli/2fb6346b24ea16b6c121) |
| [`seed.m`](seed.m) | Sets the seed of `rand` and `randn` (Octave syntax) |

## Run it

The practical was done with Octave 5.2 on Arch Linux and MATLAB R2020a on Windows 10. From this folder, in Octave:

```matlab
X = toy_data_generation(5, 300);       % Nf = 5 frames, N = 300 samples per frame
X = toy_data_generation_1(5, 300, 3);  % same, clustered into K = 3
```

The noise level is not an argument: it is the variable `v` inside `toy_data_generation_1.m` (0 as committed). J is computed but neither printed nor returned; remove the `;` after `J = J_n / J_d` to see it.

## Results from 2020

File names give the number of frames Nf, the noise level ν and, in experiment 2, the number of clusters K (`experiment1_8_0.5_5c` is Nf = 8, ν = 0.5, K = 5). N = 300 in all of them.

**Experiment 1, the curve without clustering.** Rows: Nf = 5, 8, 13. Columns: ν = 0, 0.1, 0.5.

| ν = 0 | ν = 0.1 | ν = 0.5 |
|---|---|---|
| ![](images/wiithoutNormalize/experiment_1/experiment1_5_0.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_5_01.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_5_05.jpg) |
| ![](images/wiithoutNormalize/experiment_1/experiment1_8_0.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_8_01.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_8_05.jpg) |
| ![](images/wiithoutNormalize/experiment_1/experiment1_13_0.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_13_01.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_13_05.jpg) |

**Experiment 2, K-means.** With little noise the clusters are clearly separated bands of the arc; with ν = 0.5 they overlap more.

| Nf | ν = 0 | ν = 0.1 | ν = 0.5 |
|---|---|---|---|
| 5 | ![](images/wiithoutNormalize/experiment2/experiment1_5_0_3c.png) K = 3 | ![](images/wiithoutNormalize/experiment2/experiment1_5_0.1_3c.png) K = 3 | ![](images/wiithoutNormalize/experiment2/experiment1_5_0.5_3c.png) K = 3 |
| 8 | (not saved) | ![](images/wiithoutNormalize/experiment2/experiment1_8_0.1_5c.png) K = 5 | ![](images/wiithoutNormalize/experiment2/experiment1_8_0.5_5c.png) K = 5 |
| 13 | ![](images/wiithoutNormalize/experiment2/experiment1_13_0_5c.png) K = 5 | ![](images/wiithoutNormalize/experiment2/experiment1_13_0.1_7c.png) K = 7 | ![](images/wiithoutNormalize/experiment2/experiment1_13_0.5_7c.png) K = 7 |

There is also [Nf = 8, ν = 0.5, K = 3](images/wiithoutNormalize/experiment2/experiment1_8_0.5_3c.png).

**Experiment 3, Fisher's criterion.** The table and plot below are the 2020 output. Because of the first issue below they do not measure cluster separation, and the axis labels of the plot are swapped (K is on the horizontal axis).

<img src="images/tableJ.png" width="420" alt="Table of J for K = 3, 5, 7 and three noise levels"> <img src="images/plottingJ.jpg" width="420" alt="J against K for three noise levels">

## Known issues

Found when the repository was reviewed in 2026. The code and images were left as they were.

- **Fisher's criterion is computed wrong.** The assignment defines J = tr(Σₖ (x̄ₖ − x̄)(x̄ₖ − x̄)ᵀ) / tr(Σₖ Sₖ), with x̄ₖ the mean of cluster k and x̄ the mean of all the data. The code has two errors:
  - `X(idx==i)` uses a logical vector on an N × 2 matrix, so MATLAB and Octave index it linearly and return only the first column (the X coordinate). Y, where the noise is added, is never used.
  - The numerator adds every point minus the global mean, not each cluster mean minus the global mean. It grows with the number of points, which explains values of J around 10⁴.
- **The results are not reproducible.** The calls to `seed` are commented out in both scripts, so K-means starts from different random centers on every run. The noise, which the assignment defines as Gaussian, uses `rand` (uniform between 0 and ν).
- **The scripts do not regenerate the figures as they are.** Noise and normalization were switched on and off by editing the code: `toy_data_generation.m` adds no noise at all, and `toy_data_generation_1.m` always normalizes X, while the images in `wiithoutNormalize/` are not normalized.

## Authors

Developed by **Stalyn Chancay** and **Franklin Tenesaca** for the Machine Learning course taught by **Prof. Diego Peluffo** at Yachay Tech University ([course page](https://sites.google.com/site/yachaycoursesdp/machine-learning)), in 2020.

## Third-party material

| File | Origin | License |
|---|---|---|
| `PracticalsML_Moving_curve_toy_example.pdf` | Assignment written by Prof. Diego Peluffo (September 2019) | Not stated |
| `newkmeans.m` | [Gist by eminaksehirli](https://gist.github.com/eminaksehirli/2fb6346b24ea16b6c121), modified by the authors | Not stated |

Because part of the material has no stated license, this repository does not add one.
