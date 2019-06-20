## PROBLEM STATEMENT
Execute 5 queries each on the following two data sets. Bonus question includes performing Fuzzy search,proximity search and partial match.

## FEATURES
Solr is used for full-text search and real-time indexing. Cores and collections are created, followed by running queries on the given datasets. These datasets are in CSV format and are loaded into Solr by performing modifications to schema.xml file.

## CONFIGURATIONS
The following is the schema.xml file(for Films dataset) for which modifications has been performed. Fiels has been added for directed_by and the rest of them as follows

![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/XML.PNG)

## QUESTION(QUERIES ON BOOKS DATASET)
1. List all the rows whose genre is 'fantasy'
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/BOOKS-1.PNG)

2. List all the rows whose prices ranges from 5.99 to 7.99 and the books written by author "Steven Brust"
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/BOOKS-2.PNG)

3.List the rows with author name that includes Alexander 
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/BOOKS-3.PNG)

4.Proximity search query with a distance value given as 2.
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/BOOKS-4.PNG)

5.List the rows with author George R.R.Martin books which are fantasy but not scifi genre
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/BOOKS-5.PNG)

## QUERIES ON FILM DATASET
6. List all the rows with Romance genre
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/FILMS-1.PNG)

7. List all the rows(films) that were released between 2004-12-11 to 2005-12-11
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/FILMS-2.PNG)

8. List all the movies directed by Lennon
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/FILMS-3.PNG)

9.List all the movies that were released on one particular date(2002-02-13)
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/FILMS-4.PNG)

10.A promixity search with value 1 on directed_by field is applied.
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/FILMS-5.PNG)

## BONUS
1) For proximity
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/BOOKS-4.PNG)

2) For fuzzy search, 0.7(70% of matching) is matched in the query below
![](https://github.com/navyagonug/CS5590-BIG-DATA-PROGRAMMING-USING-HADOOP-AND-SPARK/blob/master/ICP-6/DOCUMENTATION/BONUS-1.PNG)

## REFERENCES
1. https://www.tutorialspoint.com/apache_solr/apache_solr_basic_commands.htm
2. https://lucene.apache.org/solr/guide/8_1/solr-tutorial.html

