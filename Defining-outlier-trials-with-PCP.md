When applied to MEEG data, mass-univariate WLS entails obtaining weights for each trial, not only at each channel but also at each frequency and/or time frame. We propose here that a trial should not be considered an outlier for a few frequencies or time frames only and that, consequently, a single weight per channel and/or frequency should be derived for statistical analyzes, i.e. trials weights should be based on the whole temporal or spectral profile. There is considerable evidence that stimulus-evoked activity is linked to ongoing activity and therefore trial to trial variability is more likely to reflect changes in ongoing activity rather than large changes in the stimulus-evoked response (e.g. Fiser et al., 2004; Shew et al., 2009), and even so, single time frames are unlikely to be 'real' outliers independently of its’ direct neighbours. LIMO tools compute weights per trial using the [Principal Component Projection method - Filzmoser et al., 2008](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.332.7176&rep=rep1&type=pdf). 

# PCP in a nutshell

1 - do a PCA and retain eigenvectors such as the subspace spanned explain 99% variance (typically will remove a bunch of redundant time or frequency dimensions).  
2 - compute weights for each trial using both the Euclidean norm and the kurtosis weighted Euclidean norm between data points projected into the PCA (reduced) subspace.  
3 - use these weights into the GLM.  

# Classifying trials

While the PCP method is used in the GLM to obtain weights and not to directly remove outliers, simulations were use to see how good it can detect outliers on ERP, ie those trials that will be weighted down in the GLM. Results show:  
- good performance for white noise, alpha and gamma oscillations, i.e. classification stays on the top left hand corner of the [Receive Operating Characteritic](https://en.wikipedia.org/wiki/Receiver_operating_characteristic) space (figure 1).  
- random classification for poink noise and N1 outliers (figures 1, 2) i.e. PCP cannot detect time courses which have the same feature as the ground truth ERP.  

![Fig1](https://github.com/LIMO-EEG-Toolbox/limo_test_stats/blob/master/figures/PCP_noise_roc.jpg)  
Figure 1. Classifiation of outlier trials for different coloured noisy trials (colouring indicates the percentage of outliers from 10% (blue) to 50% (purple)).

![Fig2](https://github.com/LIMO-EEG-Toolbox/limo_test_stats/blob/master/figures/PCP_N1_roc.jpg)  
Figure 2. Classification of outlier trials with lower (OSR = 0.5, 0.8) or higher (OST = 1.2, 1.5) N1 amplitudes than the ground truth.

# Robustness

We characterized outlier influence in the GLM using [Pearson correlations](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient) relative to the 'clean' ERP (i.e. how much the weighted ERP correlated to the ground truth) and using the [Kolmogorov-Smirnov distance](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test) (the average distance between the weighted ERP correlated to the ground truth).  

Results show that WLS approach attenuates the influence of trials with different time courses and thus the WLS ERP mean is affected at every time point, even if the detection concerns a small part of the time course, leading to higher KS distances than OLS or IRLS even with a small amount of outliers. Conversely, the WLS ERP gets closer to the ground truth when the number of outliers is high (while noise, apha, gamma oscillations up to 40%) or stay constant independently of the number of outliers (pink noise, N1 amplitude outliers - figures 3-4)
 
![Fig3](https://github.com/LIMO-EEG-Toolbox/limo_test_stats/blob/master/figures/PCP_robustness1.jpg)
![Fig4](https://github.com/LIMO-EEG-Toolbox/limo_test_stats/blob/master/figures/PCP_robustness3.jpg)
Figure 3. Person correlations of [Ordinary Least Squares](https://en.wikipedia.org/wiki/Ordinary_least_squares) (no weights - in blue), [Weighted Least Squares](https://en.wikipedia.org/wiki/Weighted_least_squares) (one weight per trial - in purple) and [Iterative Reweighted Least Squares](https://en.wikipedia.org/wiki/Iteratively_reweighted_least_squares) (weights for every data points - in red) ERPS relative to the ground truth.  

![Fig5](https://github.com/LIMO-EEG-Toolbox/limo_test_stats/blob/master/figures/PCP_robustness2.jpg)
![Fig6](https://github.com/LIMO-EEG-Toolbox/limo_test_stats/blob/master/figures/PCP_robustness4.jpg)
Figure 3. Kolmogorov-Smirnov distances of [Ordinary Least Squares](https://en.wikipedia.org/wiki/Ordinary_least_squares) (no weights - in blue), [Weighted Least Squares](https://en.wikipedia.org/wiki/Weighted_least_squares) (one weight per trial - in purple) and [Iterative Reweighted Least Squares](https://en.wikipedia.org/wiki/Iteratively_reweighted_least_squares) (weights for every data points - in red) ERPS relative to the ground truth.

# Optimizing the experiment: trials vs. sampling rate

Because WLS relies on a PCA, it is recommended to have more trials than data point - it is also a necessity when it comes to statistical power, as a high number of trials will increase the accuracy of parameter estimates and, if a true effect exists across subjects, should decrease inter-subjects variance.

Simulation show 1) more trials than time or frequency frames is better 2) downsampling gives good, even maybe even better, results 3) low sampling rate and a high percentage of outliers do not perform well. This has led us to have downsampling by 2 as default behaviour if there are not enough trials - and if that not enough, to use PCA on ill-conditioned data.

![Fig6](https://github.com/LIMO-EEG-Toolbox/limo_test_stats/blob/master/figures/PCP_limits.jpg)
Figure 4. Effects of the number of trials (xaxis: number of trials / number of time frames) and sampling (1000Hz blue, 500Hz pink, 250Hz orange) on MCC


