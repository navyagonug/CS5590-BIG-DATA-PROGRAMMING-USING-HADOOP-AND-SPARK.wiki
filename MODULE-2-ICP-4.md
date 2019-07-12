# PROBLEM STATEMENT
1. Spark Streaming using log file generator.
2. Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket. 

# FEATURES
For this in-class programming, PySpark, A collaboration of Apache Spark and Python is used. Netcat is installed. Environmnet variables( System Variables) are set and 'nc' is typed in the command prompt to make sure netcat runs successfully. Pycharm IDE is used for the purpose of running the codes. 

# CONFIGURATIONS
1. Python(Version 2.7) has been installed and variables are set.
2. Spark is installed and environment variables has been configured.
3. winutils is installed and is setup.
4. Finally, pip is installed and all the necessary packages are configured in Pycharm IDE. 

# APPROACH
1. Spark Streaming using log file generator.
To perform data stream using log file generator, Two python codes are written and executed. One is to generate log files dynamically and the other one to perform actual streaming of data. Following screenshot depicts the code written for dynamic log file generator as well the output which results in a series of log files.
SS
The approach used here is very simple. A text file(In this case, The given file lorem.txt) is considered and is read. Now, the contents of this data is dynamically written into 30 log files that are generated upon the execution of the code. New log file is generated every five seconds. A writefile() function is used for writing the data of lorem.txt text file into dynamically generated log files.

Right after file.py is executed, Another python File, streaming.py needs to be executed. The following screenshots depicts the code as well as the output resulted upon running this streaming.py code. 
SS

In this streaming code, environment variables paths of Spark and winutils are specified. A streamingcontext is used and a numerical number is specified which illustrates the time duration in which streaming is done. Directory name(In this case, log) is specified on which streaming needs to be performed. Finally, Map and reducebykey operations are performed. These map function splits the input data into a set of words and with reducebykey operation, WordCount is also performed on the log files that are already generated.

2. Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket. 


