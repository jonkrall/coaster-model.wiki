# K-means clustering results
## Good results
Through the K-means method we were able to find four types of coasters to include in our amusement park. The different types were family/child (orange), high inversion (blue), midsize wooden (purple), and hyper coasters (green). As seen in the plot below, the features leverages were top speed and inversions, which gave us the clearest division between the clusters.

<img src="https://github.com/jonkrall/coaster-model/blob/dev/k_means_git.png?raw=true" alt="K-means Clustering" width="400">

## Bad results

Some of our tests performed poorly, such as when leveraging top speed and height. The features are already highly correlated, which gives the resulting plot a linear plotted line. We utilized three clusters for this test, as plotting a fourth would not have given us any additional insight into any relaitonships. We can try to stratify the family/child cluster (teal), and the hyper coasters (purple) but the clusters have a lot of variation and do not accurately show the relationships like the previous plot.

<img src="https://github.com/jonkrall/coaster-model/blob/dev/K_means_linear.png?raw=true" alt="K-means Clustering" width="400">

## Other findings

Through this method we were also able to find the count of different coasters types at amusement parks. Despite family/child coasters having low stats and relatively low overall ratings, they still come out to be the most utilized type of coaster, due to the customer base that amusement parks have, being that of families with young children.

