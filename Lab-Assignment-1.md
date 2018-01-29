Member 1 Name: Fatema Hasta    
Class id: 4     

Member 2 Name: Mentey,Satya Venkata Ranga Janaki Sriram    
Class id: 12    

ICP team ID: 4-1   

**Contribution:** We both contributed equally towards this assignment.       

**The Objective of the Lab Assignment 1 is: **  
* Write Spark Transformations and Actions to find the users who have rated more than 25 items.    
* Create GitHub Account    
* CreateZenHubTool Account

**Spark Transformations and Actions: **    
Transformations is a function that produces new RDD from the existing RDDs. It takes RDD as input and produces one or more RDD as output.

Actions are performed that does not change the RDD data. It performs action on the data without changing the data.

ReduceByKey() : When called on a dataset of (K, V) pairs, returns a dataset of (K, V) pairs where the values for each key are aggregated using the given reduce function func, which must be of type (V,V) => V.     

sortByKey(): When called on a dataset of (K, V) pairs where K implements Ordered, returns a dataset of (K, V) pairs sorted by keys in ascending or descending order, as specified in the boolean ascending argument.      

filter(): Returns a new dataset formed by selecting those elements of the source on which func returns true     
  
**ScreenShots**     

1. Input movielens dataset     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Input.png)     

In the give programming assignment, we have taken the movie lens where the users provided ratings for movie along it got itemid and timestamp. With the above information, We need to find the user who has rated movies more than 25 times.     

2.Code     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Code.png)    
1) We have created a spark program with above movie dataset as input. We have read the input as the textfile and then we split the userid based on the columns and reduced the userid by reduceByKey making them distinct userids.     
2) We have sorted the distinct userid based on the number of times they have appeared in the dataset     

3.All the Outputs     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Output.png)     
We have performed the actions and transformation. The actions are saved in the outputs test3 and Sorted_userid     

4. Required Output     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/output1.png)        
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/output2.png) 
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/output3.png) 
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/output4.png) 
We have taken the Sorted_userid and took all the userid which have rated a movie more than 25 times and saved in the test3 output.     

Github: GitHub is a Git repository hosting service, but it adds many of its own features. While Git is a command line tool, GitHub provides a Web-based graphical interface. It also provides access control and several collaboration features, such as wikis and basic task management tools for every project.     

Below are the screenshots for creation of github.    

Creation of Github remote repository:     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/repoCreation.png)   

Cloning of Github repo:     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/repoClone.png)     
  
Created LAB1 as Github upload Folder.    
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Saving%20in%20Github%20Remote.png)    

Added Source and Documentation.:      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Github%20Remote.png)     

All the code have been uploaded to the Source folder     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Source.png)     

All the screenshots folders are uploaded to the Documentation folder.     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Output%20in%20Github.png)    

Pushed all the data to remote github repository.    
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Github%20remote%20push.png)     


Zenhub: ZenHub extension interacts with GitHub in two ways: by fetching metadata from the API – like Issue titles, Milestones, and Pull Request titles – and then “injecting” project management features into the GitHub interface on the front end. Your code is never touched.     

The first issue is Duplicate values.    

The second issue is Variable mismatch.    

The third issue is input out of bounds.    

The fourth issue is sorting of input data.    

The fifth issue is creating new users and check their number of ratings for movies.    

![Issue 1](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/issue1.png)    

![Issue 2](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/issue2.png)    

![Issue 3](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/issue3.png)    

![Issue 4](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/issue4.png)    

![Issue 5](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/issue5.png)   

Milestones: Thress milestones are created which are Increment1, increment2 and increment3.    
![Milestone 1](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/milestone1.png)    
![Milestone 2](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/milestone2.png)    
![Milestone 3](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/milestone3.png)    

Board Creation: Board with different issues and pipelines.    
![board](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/board.png)   

Analytics graph: Here we have the burndown charts for all the 3 increments.    
![Burndown chart for increment 1](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/increment1BurndownChart.png)    
![Burndown chart for increment 2](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/increment2BurndownChart.png)       
![Burndown chart for increment 3](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/increment3BurndownChart.png)     

References:    
https://www.zenhub.com/    
https://github.com/     
https://data-flair.training/blogs/spark-rdd-operations-transformations-actions/     

Link to Source Code:
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/LAB1     



