Member 1 Name: Fatema Hasta
Class id: 4

Member 2 Name: Mentey,Satya Venkata Ranga Janaki Sriram
Class id: 12

ICP team ID: 4-1

The Objective of the Lab Assignment 1 is:

Spark Programming
Download the movielens dataset from the following link -https://grouplens.org/datasets/movielens/100k/Please use the u.data file in the dataset as your input file.The input file contains 100000 movie ratings by 943 users on 1682 items. The data is randomly ordered. This is a tab separated list of "user id | item id | rating | timestamp". Write Spark Transformations and Actions to find the users who have rated more than 25 items.Input: u.data file from the movielens dataset.Output: List of (userid of the user who has rated more than 25 items, Number of items that he has rated)

ScreenShots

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
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Output25.png)
We have taken the Sorted_userid and took all the userid which have rated a movie more than 25 times and saved in the test3 output.

2) Create 2 (Source and Documentation) directories in local GitHub.Put the source code of question (1)under Source directory in the local windowsGithuband sync it to remote Github.Include the documentation in the wiki page.

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Saving%20in%20Github%20Remote.png)

Created LAB1 as Github upload Folder.

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Github%20Remote.png)
Added Source and Documentation.

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Source.png)
All the code have been uploaded to the Source folder

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Output%20in%20Github.png)
All the output folders are uploaded to the Documentation folder.

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB1/Documentation/Github%20remote%20push.png)
Pushed all the file to origin file destination. 



