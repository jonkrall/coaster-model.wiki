# Overall Discussion
## Improvements & Further Exploration
One area we could explored was Principle Component Analysis (PCA) of our dataset. We could have used PCA to reduce the dimensionality of the data, eliminating correlation between the features (e.g. Top speed and height). This would have helped in both the modeling for the K-means clustering and the Gradient Boosting predictions.

However, a PCA analysis would have also reduced in the interpretability of our results, which is important when we work with a supplier in order to specify the requirements for a ride.

# K-means Discussion
## Was K-means a good choice?
The K-means method worked well for finding our relationships and for ease of interpretability. This was key for our project as these were the two factors we truly needed for our presentation. We were also able to find interesting results because of the clustering, like how the family/child coasters remain a mainstay of many amusement parks because of their appeal to a large selection of customers. 

# Gradient Boosting Discussion
## Was Gradient Boosting a good choice?
Ultimately, the gradient boosting model was fairly successful when it came to predicting the rating of a ride. However, it may not have been the most efficient way to build a predictive model for this data.

Looking at the variable importance, much of the rating was explained by a few variables, such as top speed. A linear regression may have been just as effective, at providing an accurate rating, while also still giving us the same level of interpretability of the input features.

## Improvements & Further Exploration
For gradient boosting, there could have been other techniques to arrive at the set of hyperparameters in an efficient manner. One technique is gradient descent, looking at how each parameter affects the result MSE and moving in the best possible direction to minimize error. This would be another way to efficiently find a local minimum of the hyperparameter space. However, it still would not solve the issue of finding the global minimum.

