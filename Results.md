# K-means clustering results
## Good results
Through the K-means method we were able to find four types of coasters to include in our amusement park. The different types were family/child (orange), high inversion (blue), midsize wooden (purple), and hyper coasters (green). As seen in the plot below, the features leverages were top speed and inversions, which gave us the clearest division between the clusters. These features were used because of their low correlation, and was one of the first tests performed due to how important the features can be for a roller coaster.

The types of coasters in the plot below:
| Type | Color |
| ------ | ------ |
| Family/Child | Orange |
| High inversion | Blue |
| Midsize Wooden | Purple |
| Hyper | Green |

<img src="https://github.com/jonkrall/coaster-model/blob/dev/k_means_git.png?raw=true" alt="K-means Clustering" width="400">

## Bad results

Some of our tests performed poorly, such as when leveraging top speed and height. The features are already highly correlated, which gives the resulting plot a linear plotted line. We utilized three clusters for this test, as plotting a fourth would not have given us any additional insight into any relaitonships. We can try to stratify the family/child cluster (teal), and the hyper coasters (purple) but the clusters have a lot of variation and do not accurately show the relationships like the previous plot.

<img src="https://github.com/jonkrall/coaster-model/blob/dev/K_means_linear.png?raw=true" alt="K-means Clustering" width="400">

## Other findings

Through this method we were also able to find the count of different coasters types at amusement parks. Despite family/child coasters having low stats and relatively low overall ratings, they still come out to be the most utilized type of coaster, due to the customer base that amusement parks have, being that of families with young children.

# Gradient Boosting results
### Final hyperparameters
For our final GBM model after the converging grid, we arrived at the hyperparameters:
| Hyperparameter | Value |
| ------ | ------ |
| Number of estimators | 73 |
| Learning rate | 0.1485 |
| Max Depth | 6 |
| Minimum samples per leaf | 6 |
| Subsample ratio | 0.8587 |

### Model Evaluation
The metrics for the model evaluated on the test data are
| Metric | Value |
| - | - |
|MSE | 0.223 |
| R^2 | 0.7397 |

This fairly high R^2 value indicates that our model is able to explain quite a large portion of the variance in the rating of a roller coaster.

Looking at a lift chart for the test data:

<img width="567" height="454" alt="image" src="https://github.com/user-attachments/assets/3a20116d-c611-4f5f-a086-c0d77dca4dcc" />

The actual matches with the predicted rather well, with a total spread of approximately ~2.75 across the predicted and actual.
These results mean that this model is fairly reliable at predicting the rating of a coaster given only the input parameters.

### Variable Importance
We can use the splits that the GBM used to reduce the MSE in order to create a percentage of MSE reduction explained per variable, which gives a rating of variables importance. 

<img width="705" height="454" alt="image" src="https://github.com/user-attachments/assets/c2e2339f-df35-4d4b-bee0-0ea6856041f0" />

This chart indicates that the top speed of a roller coaster is the most important variable when it comes to its overall rating. Other variables like length manufacturer popularity, and height also play a lesser, but still significant role.
The coaster type and whether it is launched or not do not play a large part in explaining the rating of a roller coaster.

### Evaluation of Tuning

We can use a double lift chart in order to evaluate whether the hyperparameter tuning method we used was effective at creating a more accurate model. Comparing our tuned model to the basic model used to get a baseline for the number of trees:

<img width="567" height="454" alt="image" src="https://github.com/user-attachments/assets/9eee83de-e62a-4aab-bf5e-22746bb4fc93" />

We see that our tuned model has a systemic advantage over the untuned model, especially when it comes to evaluating lower-rated rides.