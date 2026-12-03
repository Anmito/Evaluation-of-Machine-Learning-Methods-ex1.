# This is based on a course assignment. My analysis is in READ.md
# Water Quality Prediction with KNN

## Objective

The objective is to predict total metal concentration (`c_total`),
cadmium concentration (`Cd`) and lead concentration (`Pb`) using
K-Nearest Neighbor regression.

The model was implemented using scikit-learn's
[KNeighborsRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsRegressor.html).

The cross-validation methods were implemented using
[LeaveOneOut](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.LeaveOneOut.html)
and
[LeaveOneGroupOut](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.LeaveOneGroupOut.html).

The C-index was calculated from
[Somers' D statistic](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.somersd.html).

## Dataset

The dataset contains 243 observations and six variables.

- Inputs: `Mod1`, `Mod2`, `Mod3`
- Outputs: `c_total`, `Cd`, `Pb`

## Method

# K-Nearest Neighbors Regression
K-Nearest Neighbors Regression (KNN regression) is a supervised machine learning method that predicts a continuous output based on the most similar observations
in the training data.

KNN regression was evaluated using `k = 1, 3, 5, 7` and Euclidean
distance. The evaluation metric was the C-index. 
The model was implemented using scikit-learn's



For each test observation, KNN regression performs the following steps:

### It calculates the Euclidean distance between the test observation and every observation in the training data.
### It selects the (k) training observations with the shortest distances.
### It predicts each output by calculating the average output value of these (k) nearest neighbors.

The Euclidean distance between observations $x$ and $z$ is defined as:

$$
d(x,z) = \sqrt{\sum_{j=1}^{p}(x_j-z_j)^2}
$$

where $p$ is the number of input variables.

Two cross-validation methods were used:

# Leave-One-Out Cross-Validation 
Leace-One-Out Cross validation (LOOCV) uses one observation as the test set and all remaining observations as the training set. This process
is repeated until every observation has been used once for testing

In this dataset, several observations may be replicas of the same mixture. -> When one replica is udes for testing, the other replicas of the same mixture
can remain in the training data. So because these replicas are highly similar -> The KNN model may easily find a nearly identical observation among its nearest neighbors.

That's why LOOCV can produce an overly optimistic estimate of the model's ability to predict unseen mixtures.

# Leave-Replicas-Out Cross-Validation
Leave-Replicas-Out Cross-Validation (LROCV) treats all replicas of the same mixture as one group. During each iteration, the entire replica group is used as the test set while all observations belonging to that mixture are excluded from training set.

Therefore, the model cannot use another replica of the test mixture as one of its nearest neighbors. In this task, LROCV provides a more realistic estimate of how well the model can generalize to a previously unseen mixture.

## Results

![KNN C-index results](knn_cindex_results.png)

## Conclusion

As you can see, 
LOOCV produced higher C-index values than LROCV because replicas of the test mixture could remain in the LOOCV training data. This makes the LOOCV results more optimistic.
LROCV excludes every replica of the test mixture from the training data and therefore provides a stricter and more realistic estimate of model performance on previously unseen mixtures.

## References

### Scikit-learn developers. KNeighborsRegressor documentation.
### Scikit-learn developers. Nearest Neighbors user guide.
### Scikit-learn developers. LeaveOneOut documentation.
### Scikit-learn developers. LeaveOneGroupOut documentation.
