## PROBLEM STATEMENT
Create a Map-Reduce Program to perform the task of matrix multiplication.

## FEATURES 
Technologies used are Intellij IDE(Maven), Cloudera, Virtual Box, Java. This in-class programming includes performing a matrix multiplication on two matrices stored as individual files. The result is finally stored in a different file. Input and output format of files are shown below in screenshots. 

## CONFIGURATIONS

The **pom.xml ** file is modified in Intellij IDE. The xml file is as follows.

4.0.0

<groupId>gid</groupId>
<artifactId>aid</artifactId>
<version>1.0-SNAPSHOT</version>

<repositories>
    <repository>
        <id>apache</id>
        <url>http://maven.apache.org</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>org.apache.hadoop</groupId>
        <artifactId>hadoop-core</artifactId>
        <version>1.2.1</version>
    </dependency>
    <dependency>
        <groupId>org.apache.hadoop</groupId>
        <artifactId>hadoop-common</artifactId>
        <version>3.2.0</version>
    </dependency>
</dependencies>

## APPROACH 
The input files given are two(The names of files are m.txt and n.txt.) The screenshots for this are as follows
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-3/DOCUMENTATION/input%20m.PNG)

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-3/DOCUMENTATION/input%20n.PNG)

The matrices are m and n present in given input files. The matrix m tuples are (i,j,mij) and the matrix n tuples are (j,k,njk). In Mapper phase key value pairs are formed as (i,k),(m,j,mij). These key-value pairs are passed to Reducer phase wherein this phase processes each key at a time. For each key it divides the values in two separate lists for m and n.

The output file is as follows
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-3/DOCUMENTATION/output.PNG)

## REFERENCES
1. https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/
2. https://stackoverflow.com/questions/9708427/hadoop-matrix-multiplication