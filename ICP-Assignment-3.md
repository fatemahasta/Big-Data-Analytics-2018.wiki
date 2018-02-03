Member 1 Name: Fatema Hasta     
Class id: 4    

Member 2 Name: Mentey,Satya Venkata Ranga Janaki Sriram         
Class id: 12   

ICP team ID: 4-1   

Contribution: We both contributed equally towards this assignment.

The Objective of the ICP Assignment 3 is:  
* Implement Linear Regression Model on provided 3D Road Network (North Jutland, Denmark) Data Set.       
* Implement K-Mean Clustering on provided 3D Road Network (North Jutland, Denmark) Data Set.          

Linear Regression:      
Linear regression is a linear approach for modeling the relationship between a scalar dependent variable y and one or more independent variables denoted as X. The case of one independant variable is called simple linear regression.      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/Linear%20Regression.png)

K-means Clustering
k-means Clustering is a popular data mining algorithm. k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space. 
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/KMeans.png)       
  
Input (Linear Regression and K-means Clustering):    
The input in the program is an input file with 3D Road Network (North Jutland, Denmark) data. The screenshot of the input has been given below. The input file is named as 'input'. 
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/Input.png)    
    
       
Screenshot of Code Snippet of Linear Regression: The code is in the file LinearRegressionwithSGD.scala where we need to first load the input file and then divide the data set into training and test data set and then we train the model using the training data set and calculate the training mean square error. We then evaluate the model using the test data set and then compute the test mean square error. We then save and load the model for further future use.  

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/L-Reg%20Snipp.png)

Screenshot of Code Snippet of K-Means Clustering: The code is in the file kMeansClustering.scala where we need to first load the input file and then set the number of clusters and iterations. We have taken 3 and 4 clusters and ten evaluated our model. We then train our model and calculate the Within Set Sum of Squared Errors and then we display the clustering of points on the training data. We have calculated the clusters for 3 and 4 number of clusters.     

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/K-Means%20Snipp.png)
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/K%3D3%20code%20sNIP.png)
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/K%3D4%20Code%20Snipp.png)


Output(Linear Regression):     
The output of the program is an output folder named data which has LinearRegressionWithSGDModel folder with two folders data and metadata. We have taken the screenshots of the output displayed on the console and the values and results of Training mean square error and Test mean square error as follows:    

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/L-Reg%20O:p.png)
  

Output(K-Means Clustering):     
The output of the program is an output folder named data which has KMeansModel folder with two folders data and metadata. We have taken the screenshots of the output displayed on the console and the values and results of Within Set Sum of Squared Errors and the Clusters with no of clusters as 3 and 4 as follows:

**Number of Cluster=3**
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/Output%20K%3D3.png)
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/K%3D3.png)
**Number of Cluster=4**
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/Output%20K%3D4.png)
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/k%3D4.png)
     
Comparison Table:

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP3/Documentation/Comparsion.png)
   
    

References:    
http://www.stat.yale.edu/Courses/1997-98/101/linreg.htm    
http://stanford.edu/~cpiech/cs221/handouts/kmeans.html      
       

Link to Source code:     
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/ICP3/Source              


