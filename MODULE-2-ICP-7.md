# PROBLEM STATEMENT
**1.Classification:**
**a.Naïve Bayes**
**b.Decision Tree**
**c.Random Forest**
**2.Clustering:**
**a.KMeans**
**3.Regression:**
**a.Linear Regression**
**b.Logistic Regression**

# FEATURES
For this in-class programming, PySpark, A collaboration of Apache Spark and Python is used. Apache Spark offers a Machine Learning API called MLlib. PySpark has this machine learning API in Python as well. In this in-class programming, MLlib is used to execute various machine learning algorithms. 

# CONFIGURATIONS
1. Python(Version 2.7) has been installed and variables are set.
2. Spark is installed and environment variables has been configured.
3. winutils is installed and is setup.
4. Finally, pip is installed and all the necessary packages are configured in Pycharm IDE.

# APPROACH 
## 1. NAIVE BAYES
This algorithm is based on Naive-Bayes theorem. A dataset is already given on which Naive Bayes was asked to perform. Here an adult.csv file is taken and an RDD is created on it. This RDD is of a labeled point is given as input and NaivBayesModel is generated as output. The below snippet shows how the code works followed by the output. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/naive1.PNG)

As it can be seen from the above code, age which is one field in csv file is renamed as label and particular columns such as hours-per-week etc are selected. In the next step, Data is split to perform both training and testing. Finally, The model is fit and the accuracy is generated. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/naive2.PNG)

As it can be seen, the accuracy is finally generated as an output. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/naiveop.PNG)

## 2. DECISION TREES 
Decision trees are greedy algorithms that performs recursive binary partitioning. Each partition is chosen greedily by selecting the best split from a set of possible splits, in order to maximize the information gain at a tree node. As mentioned above, the RDD is given as input, DecisionTreeClassifier is run and accuracy is generated as an output.

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/decision1.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/decision2.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/decisionop.PNG)

## RANDOM FOREST 
Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks that operates by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes or mean prediction of the individual trees.
# CLUSTERING
## K-MEANS
k-means is one of the most commonly used clustering algorithms that clusters the data points into a predefined number of clusters. As it can be seen from the code below, A CSV file on diabetics is loaded and an RDD is created. A vector is created for the sake of feature columns. Training is done and the model is fitted. Finally, Predictions are made and the cluster centers are displayed as shown. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/kmeans1.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/kmeans2.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/kmenasop.PNG)

# REGRESSION
1. Linear Regression
In this code, Linear Regression is performed on a given CSV file. The number of maximum iterations are given(In this case, It is 10) and transformation is performed on data. The data is fit and the LinearRegression is run The generated output files include, number of iterations that took place, Residuals, RMSE(Root Mean Squared Error).

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/linear1.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/linear2.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/linearregop1.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/linearregop2.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/linearregop3.PNG)

## LOGISTIC REGRESSION
Logistic regression is a statistical model that in its basic form uses a logistic function to model a binary dependent variable, although many more complex extensions exist. With respect to code, LogisticRegression is run on a fitted data. The data is taken from a CSV file that is already given. The output of this code delivers co-efficients, multi-nomial coefficients, and multi-nomial intercepts. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/logistic1.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/logistic2.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-7/DOCUMENTATION/logisticop.PNG)

# REFERENCES 
1. https://www.tutorialspoint.com/pyspark/pyspark_mllib
2. https://towardsdatascience.com/building-a-linear-regression-with-pyspark-and-mllib-d065c3ba246a
3. https://intellipaat.com/tutorial/spark-tutorial/machine-learning-with-pyspark-tutorial/