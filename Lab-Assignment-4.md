**Member 1 Name**: Fatema Hasta     
Class id: 4    

**Member 2 Name**: Mentey,Satya Venkata Ranga Janaki Sriram         
Class id: 12   

**ICP team ID**: 4-1   

**Contribution**: We both contributed equally towards this assignment.

**The Objective of the Lab Assignment  is**  
* Write a TensorFlow program for the following Task:       
a.Implement linear regression for your project dataset       
b.Plot training cost using Matplotlib in python.        
c.Implement cross-validation (Optional)      
d.Implement SoftMax Classification for your project Dataset. Report accuracy.
e.Visualizations (Tensor Board): training and testing both.      

**Linear Regression**     
Linear regression is a linear approach for modeling the relationship between a scalar dependent variable y and one or more independent variables denoted as X. The case of one independant variable is called simple linear regression.    : 
   
**Tensorflow**      
TensorFlow is an open-source software library for data flow programming across a range of tasks. It is a symbolic math library, and also used for machine learning applications such as neural networks.     

**Deep Learning**     
Deep learning is part of a broader family of machine learning methods based on learning data representations, as opposed to task-specific algorithms. Learning can be supervised, semi-supervised or unsupervised.      

**Softmax Classification function**       
Softmax function calculates the probabilities distribution of the event over ‘n’ different events. In general way of saying, this function will calculate the probabilities of each target class over all possible target classes. Later the calculated probabilities will be helpful for determining the target class for the given inputs.       


**Linear Regression**      

**Data Set**     
The data set used in this assignment is 10 classes of different emotional expressions. The classes are images of ten different categories as follows: "angry", "contempt", "disgust", "excited", "fear", "happy", "neutral", "sad", "scared", "surprise". Each class contains about 50 images for testing and training both.       

**Input**      
We  have taken two text files as input. One file has our training features of our dataset (features1.txt) and the other file has the test features (testfeatures1.txt) of our dataset. These files contains the features extracted from the images using Image Classification done in previous lab assignments.      

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/LinearRegression/input.png)     

**Screenshot of Code Snippet of Linear Regression**: 
The code is in the file LinearRegression.py where we are applying tensorflow to our input training file. We are reading the training and testing file. We are then setting trX and trY values as the emotion categories and their frequency respectively.          
We are using Gradient Descent Optimizer to minimize the cost and fit the line to our data. We the calculate the training cost. We then run our testing equation on our model and calculate the testing cost and Absolute mean square loss difference.     

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/LinearRegression/code.png)   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/LinearRegression/code1.png)   

**Output**       

Here we display the:      
Training cost: 70.65        
Testing cost: 1.75          
Absolute mean square loss difference: 68.86           

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/LinearRegression/LinearR.png)   

**Plot**      
We have created a x-y axis of the measured and predicted values.      

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/LinearRegression/plot.png)   

**Observations**      
What we observed is that the training cost is too high and so it will be very expensive to train such data with 10 classes. The testing cost is comparatively low so that is a good sign. Also the Absolute mean square loss difference is relatively high and so we can observe that we have a high loss.      

Looking at the plot there is hardly any correlation between the dataset. Although there are equal data points above and below the line.       

**Softmax Classification**      

**Data Set**     
The data set used in this assignment is 10 classes of different emotional expressions. The classes are images of ten different categories as follows: "angry", "contempt", "disgust", "excited", "fear", "happy", "neutral", "sad", "scared", "surprise". Each class contains about 50 images for testing and training both.       

**Input**      
We have taken 4 files of data of type ubyte.gz. Two of them are training data labels and images and two of them are testing data labels and images.          
We first had two folders of training and testing data and each folder has 10 classes of facial expressions. We then converted this data using a python code into the ubute.gz format.      

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/Softmax/input.png)     

**Screenshot of Code Snippet of Softmax classification**: 
The code has two files training and testing files. Using our dataset we train our model using softmax classification and calculate summaries for visualization on tensorboard. In the test file we are testing our data and calculating the accuracy.      

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/Softmax/train.png)   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/Softmax/test.png)   

**Output**       

Accuracy value: 90.65%   
The output shows the accuracy of the model which is 90.65% which is not that great but fair enough.         
            
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/Softmax/output.png)   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/Softmax/output1.png)   

**Tensorboard**      
We are displaying the histogram, graph and cross-entropy visualization for our model.     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/Softmax/histogram.png)   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/Softmax/graph.png)   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB4/Documentation/Softmax/entropy.png)   

**Observations**      
The output shows the accuracy of the model which is 90.65% which is not that great but fair enough.        

Graph: Here in the graph as you can see we have a number of nodes and some are hidden and some visible. We also have sub-nodes that is alpha, weights and biases. We also have some dependencies between nodes like data dependencies and control dependencies.          

Entropy: This cross entropy graph shows us a deteriorating nature of the model. If we can see the entropy graph has a negetive slope, one of the values increase when the other decreases.     
 
**Link to Source code**     
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/LAB4/Source              


