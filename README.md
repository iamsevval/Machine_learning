# Diabetes Prediction & KMeans Clustering Projects

## 1. Diabetes Prediction – Decision Tree Classifier

This project uses a **Decision Tree Classifier** to predict diabetes based on selected medical features.

### Dataset

- **File:** `diabetes.csv`  
- **Features:** `Glucose`, `Insulin`, `BMI`, `Age`  
- **Target:** `Outcome` (0 = Healthy, 1 = Diabetic)

### Steps

#### 1. Data Preprocessing

- Categorical values (`Yes`/`No`) are converted to numeric values (1/0).  
- Selected features: `Glucose`, `Insulin`, `BMI`, `Age`  
- Target variable: `Outcome`

#### 2. Splitting Training and Test Data

- The dataset is split into 50% training and 50% test (`train_test_split`, `random_state=42`)

#### 3. Model Training

- A Decision Tree Classifier is created with the parameter `max_depth=100`  
- The model is trained on the training data

#### 4. Visualization

- The decision tree is plotted with `matplotlib`  
- Nodes are labeled with feature and class names:
  - `0`: Healthy  
  - `1`: Diabetic

#### 5. Evaluation

- **Accuracy:** 71%  
- **Confusion Matrix:**
- [[197 54]
[ 57 76]]
- **F1 Score:** 0.578  
- **Classification Report:** Precision, recall, and F1 score for each class

> **Note:** The model performs quite well at predicting healthy patients, but its performance is lower for diabetic patients. Model performance can be improved through feature selection and hyperparameter optimization.

![Decision Tree](decision_tree_plot.png)

---

## 2. KMeans Clustering Example

This project aims to analyze and visualize randomly generated data clusters using the KMeans algorithm.

### Steps

#### 1. Data Generation

- A random dataset of 560 samples with 4 centers is generated using the `make_blobs` function  
- `x`: Features, `y`: True labels

#### 2. KMeans Model

- KMeans is defined with `n_clusters=10`  
- The model is fit on the data and each data point is assigned to a cluster (`labels`)

#### 3. Cluster Centers

- Found via `cluster_centers_` and shown as red X marks in the visualization

#### 4. Visualization

- Data points and clusters are shown in different colors using `matplotlib`  
- Cluster centers are highlighted and explained with a legend.

![KMeans Clustering](kmeans_plot.png)

---

## 3. Diabetes Prediction – Decision Tree + Hyperparameter Optimization

This project involves predicting diabetes using a **Decision Tree Classifier** and includes **hyperparameter optimization** to improve model performance.

### Additional Steps

#### 1. Cross-Validation

- The overall accuracy of the model is measured using 3-fold cross-validation

#### 2. Hyperparameter Optimization (GridSearchCV)

- The following values are tried for `max_depth`: `[3, 5, 7, None, 15]`  
- The best hyperparameter is selected using 5-fold cross-validation  
- The model is re-tested with the best parameter and the performance is reported

![Decision Tree](decision_tree_plot.png)

---

## Technologies Used

- Python 3.x  
- pandas, numpy  
- scikit-learn  
- matplotlib, seaborn
