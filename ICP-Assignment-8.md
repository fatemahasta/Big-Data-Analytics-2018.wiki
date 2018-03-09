**Member 1 Name**: Fatema Hasta     
Class id: 4    

**Member 2 Name**: Mentey,Satya Venkata Ranga Janaki Sriram         
Class id: 12   

**ICP team ID**: 4-1   

**Contribution**: We both contributed equally towards this assignment.

**The Objective of the ICP Assignment 3 is**  
* Write a Tensor Flow program for the following Task.     
Implement Linear Regression for the given data     
trX = np.linespace(0,10,100)     
trY = 4*trX+6     
and report its     
a. Training cost     
b. Testing cost      
c. Absolute Mean Square Loss Difference.     

**Linear Regression**     
Linear regression is a linear approach for modeling the relationship between a scalar dependent variable y and one or more independent variables denoted as X. The case of one independant variable is called simple linear regression.    : 
   
**Tensorflow**      
TensorFlow is an open-source software library for data flow programming across a range of tasks. It is a symbolic math library, and also used for machine learning applications such as neural networks.     

**Deep Learning**     
Deep learning is part of a broader family of machine learning methods based on learning data representations, as opposed to task-specific algorithms. Learning can be supervised, semi-supervised or unsupervised.      
  
**Screenshot of Code Snippet of Linear Regression**: 
The code is in the file LinearRegression.py where we are applying tensorflow to a linear regression equation. Linspace in python returns the number of spaces evenly w.r.t the interval. Similar to arranging data but instead of step it uses sample number.     
We are using Gradient Descent Optimizer to minimize the cost and fit the line to our data. We the calculate the training cost. We then run our testing equation on our model and calculate the testing cost and Absolute mean square loss difference.     

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP7/Documentation/code.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP7/Documentation/code1.png)   

We even added some noise in the training data by using the function np.normal.random which creates a random number and disrupts the input data which creates noise.     

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP7/Documentation/code2.png)  

**Output**       

Here we display the:      
Training cost before noise: 6.84     
Testing cost before noise: 0.54     
Absolute mean square loss difference before noise: 0.54      

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP7/Documentation/output.png)  

Training cost after noise: 6.66     
Testing cost after noise: 8.37     
Absolute mean square loss difference cost after noise: 1.66    
  
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP7/Documentation/ouput1.png)  

**Observations**      
What we observed is that once the noise was added in the training data, the testing cost increased and the Absolute mean square loss difference cost also increased which shows noise was added and it disrupted  the training data.     

**Link to Source code**     
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/ICP7/Source              


