**Member 1 Name**: Fatema Hasta     
Class id: 4    

**Member 2 Name**: Mentey,Satya Venkata Ranga Janaki Sriram         
Class id: 12   

**ICP team ID**: 4-1   

**Contribution**: We both contributed equally towards this assignment.

**The Objective of the ICP Assignment 9 is**  
* Write a Tensor Flow program for the following Task.        
Implement CNN model for the given MNIST data.       
1. Train CNN model using different optimizers and compare their results.      
2. Change the configuration of the CNN model. Use filter size 16,36 and 128 . Report the results.      
3. Show the tensor board of the tasks.   
   
**Tensorflow**      
TensorFlow is an open-source software library for data flow programming across a range of tasks. It is a symbolic math library, and also used for machine learning applications such as neural networks.     

**Deep Learning**     
Deep learning is part of a broader family of machine learning methods based on learning data representations, as opposed to task-specific algorithms. Learning can be supervised, semi-supervised or unsupervised.      

**Convolutional Neural Network**      
A Convolutional Neural Network (CNN) is comprised of one or more convolutional layers (often with a subsampling step) and then followed by one or more fully connected layers as in a standard multilayer neural network.      

**Input**     
We have taken MNIST data set which is a data set of handwritten digits.     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP9/Documentation/input.png)      
  
**Screenshot of Code Snippet of Linear Regression**: 
We have a CNN model with 2 convoluational layers and one fully connected output layer. We have taken 16 features as input in the first layer and 36 features as input in the second layer. These values are basically our filter values. They traverse the input image with a stride of 2 and a max pooling of 2. We have used both AdamOptimizer and Adagradoptimizer.         

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP9/Documentation/code.png)     

**Output**      
Initially we ran AdamOptimizer and checked its accuracy values. We then ran AdaGradoptimizer and compared the accuracy values of both.      
AdamOptimizer : 93% accuracy     
AdaGradoptimizer: 47% accuracy      

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP9/Documentation/adamopt.png)    
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP9/Documentation/adagradopt.png)      

We then changed the filter values to 16, 36 and 128 and compared both the optimizers and observed their accuracy values.           
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP9/Documentation/adamfilter.png)    
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP9/Documentation/adafilter.png)      
AdamOptimizer : 89% accuracy     
AdaGradoptimizer: 18% accuracy         

**Observations**      
Comparing the accuracy of both the optimizers, we can conclude that Adamoptimizer has performed really well as it has great and high accuracy values before and after changing filters as compared to AdaGradoptimizer.       

**Tensorboard**        

Graph: Here in the graph as you can see we have a number of nodes and some are hidden and some visible. We also have sub-nodes that is alpha, weights and biases. We also have some dependencies between nodes like data dependencies and control dependencies.     
![Graph](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP9/Documentation/tensorboard.png)         

Entropy: This cross entropy graph shows us a deteriorating nature of the model. If we can see the entropy graph has a negetive slope, one of the values increase when the other decreases.     
![Cross Entropy](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP9/Documentation/crossentropy.png)      
 
![Histogram](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP9/Documentation/histogram.png)      


**Link to Source code**     
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/ICP9/Source              


