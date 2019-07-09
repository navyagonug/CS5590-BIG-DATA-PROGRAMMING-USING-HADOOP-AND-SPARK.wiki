# PROBLEM STATEMENT
Part–1:
1.Import the dataset and create data frames directly on import. 
2.Save data to file.
3.Check for Duplicate records in the dataset.
4.Apply Union operation on the dataset and order the output by CountryName alphabetically. 
5.Use Groupby Query based on treatment

Part-2: 
1.Apply the basic queries related to Joins and aggregate functions (at least 2)
2.Write a query to fetch 13th Row in the dataset. 

# FEATURES
Intellij IDE with Scala plugin is used in order to execute SQL Context queries. Various queries using joins,group by operations and many more are performed. 

# APPROACH
## PART-1 
### 1. A dataset(survey.csv) that is provided is used and data frame is created. The following snippet depicts how the data frame is created and is loaded.

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/loading.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/saving.PNG)

### 2. The loaded file is saved(The CSV file) into the local system by using save() function.

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/saving.PNG)

The file is successfully loaded into the folder 'saved' in the local machine

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/savedfile.PNG)

### 3. Duplicates can be identified by using count(*) > 1 in the having clause. Following is the query screenshot along with output. Fortunately, There are no duplicate records in the data set.
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/duplicates.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/duplicates%20op.PNG)


### 4. A union operation is performed by initially dividing the data into two sets, One with care_options 'yes' and the other with care_options 'no'. Later a union operation is performed and the dataset is arranged based on country's name. The following shows the snippet of query used. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/groupby%20and%20union.PNG)

The following is the screenshot of the output generated. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/union%20op.PNG) 

### 5. The following is a query used to perform group by operation by using treatment column.

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/groupby%20and%20union.PNG)

The following is the output that is generated. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/group%20by%20op.PNG)

## PART-2
### 1. To perform join operation, I have imported the same dataset twice. Now, Choosing one column from each table, join operation is performed based on the country column. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/join.PNG)

The following is the output generated. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/join%20op.PNG)

Two aggregate functions(Count and Sum) are used on the Age which is a numeric column. The following screenshots portrays queries as well as their outputs.

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/aggregate.PNG)

### OUTPUTS

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/count%20op.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/sum%20op.PNG)

### 2. To get one particular row(13), take() function can be used by specifying the number of the row from which the data needs to be fetched. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/row.PNG)

The following is the output generated.

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/row%20op.PNG)

# CONFIGURATIONS
Few modifications has been performed on build.sbt file. Library dependencies have been added. The reason for this is to enable smooth loading and saving of data. 

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/MODULE-2/ICP-3/DOCUMENTATION/build.sbt.PNG)

# REFERENCES
1. https://docs.datastax.com/en/dse/5.1/dse-dev/datastax_enterprise/spark/sparkSqlScala.html
2. https://stackoverflow.com/questions/34387889/how-to-create-sqlcontext-in-spark-using-scala
3. https://spark.apache.org/docs/1.6.1/sql-programming-guide.html

