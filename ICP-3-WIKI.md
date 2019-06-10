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
