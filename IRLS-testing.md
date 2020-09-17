Because the Iterative Reweighted Least Squares (IRLS) is the Best Linear Unbiased Estimator (BLUE) when residuals are not independent and identically distributed - it is a method of choice do deal with subjects outliers. 

# [limo_test_irls.m](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/limo_test_irls.m) 

This function compares the quality of the fit of [limo_irls.m](https://github.com/LIMO-EEG-Toolbox/limo_tools/blob/master/limo_IRLS.m) for a regression and an ANCOVA versus Matlab robustfit function.  

Both are using a bisquare function and the same tuning, which makes the comparison fair. Results show a similar profile for the data fit, which indicates that our function does what robustfit does but the RMSE is a little lower, which means limo_IRLS performs better.  
  


![Fig 1](https://github.com/LIMO-EEG-Toolbox/limo_unit_testing/blob/master/figures/IRLS_test.jpg)
Figure 1: Average distances between the data and the model (a.k.a. RMSE)  

