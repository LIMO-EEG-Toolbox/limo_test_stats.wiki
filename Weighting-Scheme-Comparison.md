Two different analyses were performed to ensure using WLS or IRLS gives you the right inferential results.

# [limo_test_wglm.m](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/limo_test_wglm.m)  

This function computes the type 1 error rate for a single channel (120 trials * 100 frames) using random Gaussian data - repeated 10000 times. Results show p-values are along the main diagonal and the average type 1 error is close to the nominal level with weighted solutions a little on the conservative side (which is typical).

![Figure 1. 10000 Monte Carlo simulations for an ANOVA design (1 channel 120 trials * 100 frames)](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/figures/ANOVA_ols_wls_irls.jpg)

![Figure 2. 10000 Monte Carlo simulations for an ANCOVA design (1 channel 120 trials * 100 frames)](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/figures/ANCOVA_ols_wls_irls.jpg)
# [limo_test_null.m]

This 
