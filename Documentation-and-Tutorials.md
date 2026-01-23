Welcome to the **sarlib** wiki!

**sarlib** is a Python library that implements *Statistical Agnostic Regression* (SAR)—a methodology for validating machine learning (ML) regression models without relying on strong parametric assumptions. The library provides tools for statistical analysis, regression modeling, sample size exploration, and visualization. It includes:

- Ordinary Least Squares (OLS) regression with permutation-based significance testing and power analysis  
- Statistical Agnostic Regression (SAR) with Bayesian, Vapnik, and IGP upper bounds  
- Utilities for data preprocessing, cleaning, and visualization  
- Sample size analysis to study how dataset size impacts model performance

The **SAR test** is a non-parametric statistical method designed to assess the significance of linear regression models, especially in ML scenarios where classical assumptions—such as normality or homoscedasticity—may not hold. Instead of relying on parametric distributions, SAR evaluates significance using the empirical risk, an upper-bound correction term to approximate the expected risk in worst-case conditions, and a permutation-based testing framework.

The SAR methodology integrates several components: training a Support Vector Regression (SVR) model, estimating a flatness threshold, and performing a hypothesis test based on expected risk. It also incorporates resampling iterations without replacement (randomization analysis) for each configuration. Results can be further analyzed as a function of sample size to quantify how data availability affects model performance.

Additionally, the library includes a classical p-value based validation for the OLS method, enabling a direct comparison with SAR and showing the more conservative nature of SAR-based inference.

**sarlib** features an intuitive, user-friendly graphical interface supported by robust data visualization tools, making it highly accessible for users with minimal or no coding experience. At the same time, it offers a wide range of high- and low-level routines, allowing advanced users to validate and analyze their own ML models efficiently and transparently.

