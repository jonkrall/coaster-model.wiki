# K-means
## Why was K-means clustering selected?
We believed K-means clustering would be effective method of finding the coaster relationships we were looking for, using an unsupervised learning model. The 2D plots that we created through clustering clearly showed us the four kinds of roller coasters to include in our park. The clustering results are also easily interpreted, which works well in a presentation format. K-means handles the numerical features of the data set well, with our main features leveraged being top speed (MPH), height (ft), and inversions. We can also validate our clusters using Within Cluster Variation (WCV) to ensure that the clustering captures the true relationships and not random noise.

### Feature selection
Many tests were performed with different features to find relationships. Feature combinations were based on low correlation, and how important certain features are with roller coasters. The combination of top speed and inversions was one of the first that was tested due to its low correlation and feature importance. We tested around ten different combinations of features, with many giving meager results that did not show clear relationships due to high correlation, or when comparing two features with a large difference in numerical range and variance.


# Gradient Boosting
## Why was Gradient Boosting chosen?
For supervised learning regression models, we first had to decided between linear regression and tree-based models. Out of these two, tree based models seemed better for this application, since the data is expected to be fairly nonlinear due to many of the features being converted from categorical variables.

Out of the two tree based models, gradient boosting was chosen because there were only ~10 features that we could utilize in our dataset. For a random forest model, generally a subset of sqrt(n) features are used for each tree, which would have been 3 per tree. This seemed like it would not have been enough features to achieve the complexity of the data, so gradient boosted was used instead.
## Methods
### Training/Test Split
The data was split into training and test sets at a ratio of 2/3 training data, 1/3 test data

### Number of trees
To get an estimate for the number of trees that should be used in the GBM, a singular model was created to evaluate the MSE as the number of estimators increased.

<img width="567" height="454" alt="image" src="https://github.com/user-attachments/assets/67d716d8-1d12-4cc1-b649-947acc9b3e5e" />

According to the chart, the test set evaluation reaches its minimum value at approximately n = 30 trees, which gives a base point to start from when testing many more combinations of hyperparameters.

### Training evaluation
In order to not overfit on the test data, when tuning hyperparameters a 5-fold cross-validation was used to evaluate how well a model performed without using the test data.

### Hyperparameter tuning
One of the biggest challenges when building a gradient boosting model is tuning the hyperparameters. One way to do this is with a grid search, iterating through every combination of parameters in lists supplied by the modeler. However, we thought we could further improve of this technique by using a converging grid approach

### Converging Grid
The converging grid process is as follow:
1. Perform a grid search
2. Choose the best model's hyperparameters out of that grid search
3. Create a new, denser grid of hyperparameters centered around the best model's hyperparameters (and eliminate duplicates for integer-valued parameters)
4. Repeat for a number of iterations

The advantage that this process has over a single standard grid search is that it allows for a much denser search, while still retaining a large initial search space. Although it is a greedy approach and is likely not to find the global minimum error of the search space, the converging nature means that it will find a good local minimum for the error.

For our GBM, we tuned 5 hyperparameters with 4 options for each parameters with 5 converging iterations, leading to a total of 2,096 points in the parameter space checked.