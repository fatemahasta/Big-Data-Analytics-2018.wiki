Member 1 Name: Fatema Hasta     
Class id: 4    

Member 2 Name: Mentey,Satya Venkata Ranga Janaki Sriram         
Class id: 12   

ICP team ID: 4-1   

Contribution: We both contributed equally towards this assignment.

The Objective of the ICP Assignment 2 is:  
* To write a spark program to group the words in a given text file based on their starting letters      

Spark Transformations and Actions:     
Transformations is a function that produces new RDD from the existing RDDs. It takes RDD as input and produces one or more RDD as output.    

Actions are performed that does not change the RDD data. It performs action on the data without changing the data.    

FlatMap() is a transformation function where we have many elements in an output RDD. It splits each input string into words. It flattens the data.     
groupBy() is a transformation function where the data is shuffled according to the key value K in another RDD.    
  
Input:    
The input in the program is an input file with a few words as follows:    
Fatema Hasta     
Hasta Ali     
Yusuf Ali        

Output:     
The output of the program is an output file as follows:
(A,(Ali, Ali))       
(Y,(Yusuf))      
(H,(Hasta, Hasta))     
(F,(Fatema))      

**Screenshots**    
Input: The input here are 3 lines as follows:    
Fatema Hasta     
Hasta Ali     
Yusuf Ali   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP2/Documentation/input.png)    

Output: The output here is the grouping of all the words based on thier starting alphabet. The output is in the output folder in the files part-00000 and part-00001.     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP2/Documentation/output1.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP2/Documentation/output2.png)    
(A,(Ali, Ali))       
(Y,(Yusuf))      
(H,(Hasta, Hasta))         
(F,(Fatema))      
    
Screenshot of Code Snippet: The code is in the file SparkWordCount.scala where we need to first load the input file and use flatMap operation to flatten the input data by splitting it. And then we find out the first character of each word and group words based on the first character of the word. So all the words starting with the same alphabet are grouped together. The output is saved in the output folder in the part-00001 and part-00000 files.      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP2/Documentation/code.png)    
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP2/Documentation/code1.png)   

References: https://data-flair.training/blogs/spark-rdd-operations-transformations-actions/        

Link to Source code: https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/ICP2        


