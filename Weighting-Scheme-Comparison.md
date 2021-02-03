Two different analyses were performed to ensure using WLS or IRLS gives you the right inferential results.

# [limo_test_wglm.m](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/limo_test_wglm.m)  

This function computes the type 1 error rate for a single channel (120 trials * 100 frames) using random ERP or Gaussian data - repeated 10000 times. Results show p-values are along the main diagonal and the average type 1 error is close to the nominal level with weighted solutions a little on the conservative side (which is typical).

![Figure 1. 10000 Monte Carlo simulations for an ANOVA design (1 channel 120 trials * 100 frames)](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/figures/ANOVA_ols_wls_irls.jpg)  
Figure 1. 10000 Monte Carlo simulations for an ANOVA design (1 channel 120 trials * 100 frames)  

![Figure 2. 10000 Monte Carlo simulations for an ANCOVA design (1 channel 120 trials * 100 frames)](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/figures/ANCOVA_ols_wls_irls.jpg)  
Figure 2. 10000 Monte Carlo simulations for an ANCOVA design (1 channel 120 trials * 100 frames)  


# [limo_test_glmboot.m](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/limo_test_glmboot.m)

This functions takes H0 limo generated folder in and check the type 1 error cell-wise of the data in, returning avg and binomial ci, and making figures of density and convergence rate. Running this function on Wakeman and Henson (2015) data for OLS, WLS, and IRLS showed again that weighting schemes are a little conservative. This also allowed to confirm that subject-wise, 800 bootstraps are enough.
 
![Figure 3. Type 1 error using OLS for H0 Wakeman and Henson 2015 data](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/figures/H0_ols.jpg)  
Figure 3. Type 1 error using OLS for H0 Wakeman and Henson 2015 data

![Figure 4. Type 1 error using WLS for H0 Wakeman and Henson 2015 data](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/figures/H0_wls.jpg)  
Figure 4. Type 1 error using WLS for H0 Wakeman and Henson 2015 data

XXX
Figure 5. Type 1 error using IRLS for H0 Wakeman and Henson 2015 data
