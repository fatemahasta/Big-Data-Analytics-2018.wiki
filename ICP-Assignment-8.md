**Member 1 Name**: Fatema Hasta     
Class id: 4    

**Member 2 Name**: Mentey,Satya Venkata Ranga Janaki Sriram         
Class id: 12   

**ICP team ID**: 4-1   

**Contribution**: We both contributed equally towards this assignment.

**The Objective of the ICP Assignment 8 is**  
* Write a TensorFlow program for the following Task. Implement SoftMax Classification for MNIST Dataset and report its accuracy. Show the tensor board for the task.       
   
**Tensorflow**      
TensorFlow is an open-source software library for data flow programming across a range of tasks. It is a symbolic math library, and also used for machine learning applications such as neural networks.     

**Deep Learning**     
Deep learning is part of a broader family of machine learning methods based on learning data representations, as opposed to task-specific algorithms. Learning can be supervised, semi-supervised or unsupervised.      

**Comparison between Logistic and Softmax Regression**      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP8/Documentation/diff.png)      

**Explain placeholders and feed_dict**        

**Placeholders**    
A placeholder is simply a variable that we will assign data to at a later date. It allows us to create our operations and build our computation graph, without needing the data. In TensorFlow terminology, we then feed data into the graph through these placeholders.           
Placeholders can also have multiple dimensions, allowing for storing arrays. In the following example, we create a 3 by 2 matrix, and store some numbers in it. Example,     
x = tf.placeholder("float", [None, 3])     

**feed_dict**      
Lets understand feed_dict with an example.      

import tensorflow as tf       

x = tf.placeholder("float", None)      
y = x * 2      

with tf.Session() as session:      
    result = session.run(y, feed_dict={x: [1, 2, 3]})      
    print(result)      
First, we import tensorflow as normal. Then we create a placeholder called x, i.e. a place in memory where we will store value later on. Then, we create a tensor which is the operation of multiplying x by 2. We haven’t defined any initial values for x yet. We now have an operation 'y' defined, and can now run it in a session. We create a session object, and then run just the y variable. Running y requires knowledge about the values of x. We define these inside the feed_dict argument to run. We state here that the values of x are [1, 2, 3]. We run y, giving us the result of [2, 4, 6].        

**Input**     
We have taken MNIST data set which is a data set of handwritten digits.     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP8/Documentation/input.png)      
  
**Screenshot of Code Snippet of Linear Regression**: 
There are two python files: mnist_test.py and mnist_train.py. For training the data, we first load the data and perform softmax classification on this data i.e (w*x)+b and plot histograms and graphs for our model using tensorboard.    

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP8/Documentation/traincode.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP8/Documentation/testcode.png)   

**Output**      
The output shows the accuracy of the model which is 90.55% which is not that great but fair enough as comapared to 99.7% accuracy which is the highest obtained for MNIST data set.     
Accuracy: 90.55%      

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP8/Documentation/output.png)    

**Tensorboard**      
![Histogram](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP8/Documentation/histogram.png)      

![Graph](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP8/Documentation/Tensorboard.png)    

![Cross Entropy](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP8/Documentation/crossentropy.png)      

**Observations**      
The output shows the accuracy of the model which is 90.55% which is not that great but fair enough as comapared to 99.7% accuracy which is the highest obtained for MNIST data set.        

**Link to Source code**     
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/ICP8/Source              


