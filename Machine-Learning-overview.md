### Python ML Libraries

Useful python packages:

* [scikit-learn](https://scikit-learn.org/stable/) with lots of [hands-on examples](https://scikit-learn.org/stable/auto_examples/index.html)
* [pytorch](https://pytorch.org/) (60-minute crash-course [introduction](https://docs.pytorch.org/tutorials/beginner/deep_learning_60min_blitz.html))
* [tensorflow](https://www.tensorflow.org/) with begginer [tutorial](https://www.tensorflow.org/tutorials/quickstart/beginner)

### Gradient Descent

Minimization / gradient descent are key components of Machine Learning packages

As an example, suppose you have a dataset $`x_i`$, $y_i$ that you want to fit to a straight line. You can find the best fit slope/intercept by minimizing the error on your guess using gradient descent.

```math
J(m,b) = \frac{1}{N}\sum^N_{i=1}\left(y_i - \left(mx_i+b\right)\right)^2
```

Where $J(m,b)$ represents your loss function.

Gradient descent updates the values of $m$ and $b$ following the slope of the function $J$:

```math
m \rightarrow m - \alpha \frac{dJ}{dm} 
```
```math
b \rightarrow b - \alpha \frac{dJ}{db} 
```
Where $\alpha$ represents the "learning rate", how quickly you update your parameters.


### Logistic Regression

A classification model that computes $z = w \dot x + b$ and passes the output through a sigmoid function:

```math
\sigma(z) = \frac{1}{1+e^{-z}}
```
<p align="center"><img src="https://github.com/davidc1/129L/blob/main/images/sigmoid.png" width="400"></p>

The model outputs
```math
P(y=1 | x) = \sigma(w \dot x+b)
```

And the output is interpreted as: output ~1: class 1. output ~0: class 0.

The function being minimized in logistic regression is the log-loss (aka cross-entropy).

```math
J(w,b) = -\frac{1}{N}\sum^N_{i=1}\left[\ y_i \log(p_i) + (1-y_i)\log(1-p_i) \right]
```
Which achieves two things: it punishes wrong predictions that have high confidence ($p_i$) heavily, and rewards correct probabilities, not just correct classification.

<p align="center"><img src="https://github.com/davidc1/129L/blob/main/images/J-regression.png" width="400"></p>

Then, as usual, you minimize by finding the gradient of $J(w,b)$:

```math
w \rightarrow w - \alpha \nabla \cdot J(w)
```

What you are doing in this way is finding the 2D line that separates a population of points. 

And one thing that makes this method attractive is that the gradients are rather simple:

```math
\frac{dJ}{dw} = \frac{1}{N}X^T(p-y)
```
```math
\frac{dJ}{db} = \frac{1}{N}(p-y)
```

You can test this out with the example below:

```
from sklearn.datasets import make_classification
from sklearn.linear_model import LogisticRegression
import matplotlib.pyplot as plt

# Simple 2D dataset
X, y = make_classification(n_features=2, n_redundant=0, n_informative=2,
                           n_clusters_per_class=1, random_state=42)

model = LogisticRegression()
model.fit(X, y)

# Plot points
plt.scatter(X[:,0], X[:,1], c=y)

# Plot decision boundary
import numpy as np
x_vals = np.linspace(X[:,0].min(), X[:,0].max(), 100)
y_vals = -(model.coef_[0][0]*x_vals + model.intercept_[0]) / model.coef_[0][1]

plt.plot(x_vals, y_vals)
plt.show()
```

### Python Conda environment

```
conda create -n aiml python=3.11
conda activate aiml
conda install scipy
conda install numpy
conda install matplotlib
conda install jupyter
conda install -c conda-forge xgboost
conda install pandas
conda install pytorch
conda install torchvision
conda install tensorflow
```

Example where to find a public dataset for a BDT based classification:
[MAGIC gamma-ray data](https://archive.ics.uci.edu/dataset/159/magic+gamma+telescope)

Example Pi0 data from MicroBooNE neutrino detector

* [pi0_events.csv](http://hep.ucsb.edu/people/dcaratelli/images/pi0_events.csv)
* [Pi0 data variable description](https://github.com/davidc1/129L/wiki/Data-Analysis-%E2%80%90-Boosted-Decision-Trees)