**ICP 2**

**PROBLEM STATEMENT **
1.Counting the frequency of words in the given input with MapReduce algorithm.
2.Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm.
(BONUS POINT) 3.Using use case 1 Count the frequency of characters in the given input with MapReduce algorithm.

**FEATURES**
Technologies used are Intellij IDE(Maven), Cloudera, Virtual Box, Java. This in-class programming includes performing word count on a file, identifying the even and odd numbers along with their count. The bonus question involves counting each and every character in the given input file.

**CONFIGURATIONS**

The **pom.xml ** file is modified in Intellij IDE. The xml file is as follows. 


<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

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

</project>

**Question: Counting the frequency of words in the given input with MapReduce algorithm.**
**Input: **The input given is as follows in the given screenshot
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-2/DOCUMENTATION/input%201.png)
****Output****
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-2/DOCUMENTATION/output-1.PNG)

Question:Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm.
**Input**
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-2/DOCUMENTATION/input%202.png)


**Output**
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-2/DOCUMENTATION/output%202.PNG)

Question:Using use case 1 Count the frequency of characters in the given input with MapReduce algorithm.
**Input**

https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-2/DOCUMENTATION/input%203.png

**Output**
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-2/DOCUMENTATION/output-3.PNG)



