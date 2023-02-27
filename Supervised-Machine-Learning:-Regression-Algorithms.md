
## Supervised Machine Learning Algorithms

### Scikit-learn: Regression Algorithms.

[Scikit-learn](https://scikit-learn.org/stable/index.html) is a very popular open-source machine-learning library based on Python. It supports a variety of [supervised learning](https://en.wikipedia.org/wiki/Supervised_learning) (regression and classification) and [unsupervised learning](https://en.wikipedia.org/wiki/Unsupervised_learning) models.

<p><img src="https://miro.medium.com/v2/resize:fit:720/format:webp/1*589X2eXJJkatGRG-z-s_oA.png" width=640>

<p><img src="https://miro.medium.com/v2/resize:fit:720/format:webp/1*SS51laVNAHEXIcJDyHk3iw.png" width=640>

[Image credits: Jorge Leonel. Medium](https://medium.com/@jorgesleonel/supervised-learning-c16823b00c13)


One list of 10 [regression algorithms](https://en.wikipedia.org/wiki/Regression_analysis) from [Scikit-Learn](https://scikit-learn.org/stable/index.html), that we need to consider.

1. [Linear Regression(Ordinary Least Squares)](https://en.wikipedia.org/wiki/Linear_regression)
```
from sklearn.linear_model import LinearRegression
```

2. [Stochastic Gradient Descent Regressor](https://en.wikipedia.org/wiki/Stochastic_gradient_descent)
```
from sklearn.linear_model import SGDRegressor
```


3. [Polynomial Regression](https://en.wikipedia.org/wiki/Polynomial_regression)
```
from sklearn.preprocessing import PolynomialFeatures
```


4. [Ridge Regression](https://en.wikipedia.org/wiki/Ridge_regression)
```
from sklearn.linear_model import Ridge
```


5. [Lasso Regression](https://en.wikipedia.org/wiki/Lasso_(statistics))
```
from sklearn import.linear_model import Lasso
```


6. [Elastic Net](https://en.wikipedia.org/wiki/Elastic_net_regularization)
```
from sklearn.linear_model import ElasticNet
```


7. [Logistic Regression](https://en.wikipedia.org/wiki/Logistic_regression)
```
from sklearn.linear_model import LogisticRegression
```


8. [Support Vector Machine Regression](https://en.wikipedia.org/wiki/Support_vector_machine)
```
from sklearn.svm import SVR
```

9. [Decision Tree Learning](https://en.wikipedia.org/wiki/Decision_tree_learning)
```
from sklearn.tree import DecisionTreeRegressor()
```

10. [Random Decision Forest](https://en.wikipedia.org/wiki/Random_forest)
```
from sklearn.ensemble import RandomForestRegressor
```

11. [KNN (k-nearest neighbor)](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm)
```
from sklearn.neighbors import KNeighborsRegressor
```

****

**Regression**. [Regression](https://en.wikipedia.org/wiki/Regression_analysis) is predicting a continuous-valued attribute associated with an object.
Some examples of [Regression algorithms](https://scikit-learn.org/stable/supervised_learning.html#supervised-learning) included in [Scikit-Learn](https://scikit-learn.org/stable/index.html): <br>
- [Linear Regression (Ordinary Least Squares)](https://scikit-learn.org/stable/modules/linear_model.html#ordinary-least-squares)
- [Stochastic Gradient Descent](https://scikit-learn.org/stable/modules/sgd.html#regression) <br>
- [Polynomial Regression](https://scikit-learn.org/stable/modules/linear_model.html#polynomial-regression-extending-linear-models-with-basis-functions) <br>
- [Ridge Regression](https://scikit-learn.org/stable/modules/linear_model.html#ridge-regression-and-classification) <br>
- [Lasso Regression](https://scikit-learn.org/stable/modules/linear_model.html#lasso) <br>
- [Elastic Net](https://scikit-learn.org/stable/modules/linear_model.html#elastic-net) <br>
- [Logistic Regression](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression) <br>
- []() <br>
- []() <br>


- [Support Vector Machines](https://scikit-learn.org/stable/modules/svm.html#support-vector-machines) <br>
-  [Naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html#naive-bayes)  <br>

- [K-Nearest Neighbors Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html) <br>
- [Decision Tree Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html) <br>
- [Random Decision Forest Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [Gradient Boosting Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingClassifier.html)
- [LightGBM Classifier (Microsoft)](https://github.com/Microsoft/LightGBM)
- [XGBoost Classifier](https://xgboost.readthedocs.io/en/stable/)




<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b5/Svm_separating_hyperplanes_%28SVG%29.svg/555px-Svm_separating_hyperplanes_%28SVG%29.svg.png", width=480>


***

#### Supervised Learning Evaluation

<p><img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/MLProcess.png" width=840>

**Classifier evaluation metrics**:
* [Precision and Recall](https://en.wikipedia.org/wiki/Precision_and_recall). 
 * Precision = TP/(TP + FP), is the ratio of the correctly identified positive cases to all the predicted positive cases. 
 * Recall = TP/(TP + FN), also known as sensitivity, is the ratio of the correctly identified positive cases to all the actual positive cases.
* [Accuracy](https://en.wikipedia.org/wiki/Evaluation_of_binary_classifiers#Single_metrics).  Accuracy is a statistical measure that is defined as the quotient of correct predictions (both True positives (TP) and True negatives (TN)) made by a classifier divided by the sum of all predictions made by the classifier, including False positives (FP) and False negatives (FN). Accuracy = (TP + TN)/(TP + TN + FP + FN).
* [F1-score](https://en.wikipedia.org/wiki/F-score). F1 = 2(Precision * Recall)/(Precision + Recall) = 2TP/(2TP + FP + FN).
* [Area under the curve - AUC](https://en.wikipedia.org/wiki/Receiver_operating_characteristic#Area_under_the_curve)  
* The [Confusion Matrix](https://en.wikipedia.org/wiki/Confusion_matrix), is a specific table layout that allows visualization of the performance of an algorithm

<p><img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/ConfusionMatrix.png?raw=true", width=480>

## Sklearn.metrics

The _scikit-learn_ library includes a [large collection of classification metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics) that can be used for measuring the performance of the algorithms. 

* [sklearn.metrics.PrecisionRecallDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.PrecisionRecallDisplay.html)
* [sklearn.metrics.precision_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_score.html)
* [sklearn.metrics.recall_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.recall_score.html)
* [sklearn.metrics.accuracy_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.accuracy_score.html)
* [sklearn.metrics.f1_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html)
* [sklearn.metrics.roc_auc_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html)
* [sklearn.metrics.ConfusionMatrixDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.ConfusionMatrixDisplay.html)
 
***

### Jupyter Notebook Example

Please open this [Notebook in Google Colab](https://github.com/clizarraga-UAD7/ML-Notebooks/blob/main/MLClassificationAlgorithms.ipynb).

***

## References

* [Scikit-learn cheat sheet: methods for classification & regression](https://www.educative.io/blog/scikit-learn-cheat-sheet-classification-regression-methods). Aman Anand.
* [10 Classification Methods from Scikit-learn we should know](https://cprosenjit.medium.com/10-classification-methods-from-scikit-learn-we-should-know-40c03ab8b077). Prosenjit Chakraborty.
* [Top 6 Machine Learning Algorithms for Classification](https://towardsdatascience.com/top-machine-learning-algorithms-for-classification-2197870ff501). Destin Gong. Towards Data Science, Medium.

***

Created: 02/09/2023 (C. Lizárraga); 
Last update: 02/21/2023 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
