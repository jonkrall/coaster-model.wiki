# Overall Discussion
## Improvements & Further Exploration
One area we could explored was Principle Component Analysis (PCA) of our dataset. Utilizing PCA would have allowed us to reduce the dimensionality of the data, eliminating correlation between the features (e.g. Top speed and height). This would have aided in both the modeling for the K-means clustering and the Gradient Boosting predictions.

However, a PCA analysis would have also reduced the interpretability of our results, which is important when we work with a supplier in order to specify the requirements for a ride.

# K-means Discussion
## Was K-means a good choice?
The K-means method facilitated the extrapolation of relationships between features and improved interpretability. This was key for our project as these were two factors we needed for our presentation. 

We also found interesting results through clustering, like how the family/child coasters remain a mainstay of many amusement parks because of their appeal to a large selection of customers.

## Future Feature selection
Features were selected for our testing based on low combination correlation. Many tests were conducted to find the best feature combinations. In the future it may be more appealing to use K-means across multiple selections of features to find combinations with low cluster variance. Post clustering feature importance could be included to check which features drove seperation in clustering results.

# Gradient Boosting Discussion
## Was Gradient Boosting a good choice?
Ultimately, the gradient boosting model was fairly successful when it came to predicting the rating of a ride. However, it may not have been the most efficient way to build a predictive model for this data.

Looking at the variable importance, much of the rating was explained by a few variables, such as top speed. A linear regression may have been just as effective, at providing an accurate rating, while also still giving us the same level of interpretability of the input features.

## Improvements & Further Exploration
For gradient boosting, there could have been other techniques to arrive at the set of hyperparameters in an efficient manner. One technique is gradient descent, looking at how each parameter affects the result MSE and moving in the best possible direction to minimize error. This would be another way to efficiently find a local minimum of the hyperparameter space. However, it still would not solve the issue of finding the global minimum.

