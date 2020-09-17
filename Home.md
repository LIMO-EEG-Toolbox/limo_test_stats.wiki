These pages give you a little insight into how the statistics in LIMO MEEG work. These are not tutorials, but instead, expose the code and results used to test the various statistical functions.

# General Linear Model stuff

- [limo_test_glm.m](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/limo_test_glm.m) tests that all the 'basic' stats using Ordinary Least Squares (OLS) work; any change to the base code [limo_glm.m](https://github.com/LIMO-EEG-Toolbox/limo_tools/blob/master/limo_glm.m) is tested against this. 
- [limo_test_irls.m](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/limo_test_irls.m) validates the weighting schemes against matlab robust fit, [revealing even better performances](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/wiki/IRLS-testing).  
- [limo_test_wglm.m](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/limo_test_wglm.m) validates weighting schemes compared to OLS, that is the Weighted Least Squares (WLS) and Iterative Reweighted Least Squares (IRLS) return the same error rates given null Gaussian data as input
- [limo_test_glmboot.m](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/limo_test_glmboot.m) validates the null results by computing the cell-wise error rate; given some LIMO processed data provided as input, it checks the corresponding null. Note that this is not a validation of the FWER per see, which necessitates generating null data (say 1000 of them) and for each get the corresponding null distribution (say from 1000 bootstraps) - here the function tells that alpha is correct cell-wise and thus maxima used for multiple comparison correction (values/cluster/tfce) will be correct too.

Extensive simulations were performed showing that weighting schemes provide good control over the type 1 error rate (see [Weighting Scheme Comparison
](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/wiki/Weighting-Scheme-Comparison) and [Bootstrapping under the null](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/wiki/Bootstrapping-under-the-null))


# Robust statistics

Second-level analyses are performed using robust approaches. Here, those functions are tested against ground truth examples - see [limo_test_robuststats.m](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/limo_test_robuststats.m).



