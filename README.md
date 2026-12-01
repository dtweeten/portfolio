# portfolio
Independent and academic data science projects: modeling, statistics, and AI.

**Projects**
***Claims Fraud Data Analysis***

Predicting whether an auto insurance claim is fraudulent, using 1,000 claims from Mendeley Data.

Methods: backward selection, logistic regression, SVM, decision trees, random forest, KNN, PCA, gradient boosting
Results: the stronger models reached a test AUC of 0.80 to 0.82. Gradient boosting had the highest fraud recall (0.51). For production, I'd stick with logistic regression on 18 features, since it performs about the same and is easier to explain.

***Claude Usage Data Analysis***

Where does AI save the most time? Using the Anthropic Economic Index (real Claude conversations mapped to O*NET work tasks), I modeled how much faster each task is with AI.

Methods: linear regression with interaction terms, ridge/lasso/elastic net, forward selection, PCR, PLSR, SVR, K-Means, hierarchical clustering, DBSCAN
Results: linear regression reached a test R² of 0.765. Clustering found that AI saved about half as much time on tasks that mostly give explanations or advice (4.3x faster) compared to other tasks (8.8x to 9.0x faster).

***Experimental Design and Causality***

Causal inference methods, several using simulated data built around coffee, football and baseball.

Methods: nearest-neighbor and Mahalanobis matching, bootstrapping, difference-in-differences, instrumental variables, regression discontinuity, confounders, multiple testing, propensity scores and inverse probability weighting
