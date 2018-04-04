**Member 1 Name**: Fatema Hasta        
Class id: 4       

**Member 2 Name**: Mentey,Satya Venkata Ranga Janaki Sriram             
Class id: 12       

**ICP team ID**: 4-1        

**Contribution**: We both contributed equally towards this assignment.       

**The Objective of the LAB Assignment 5 is**  
* Write a TensorFlow program for the following Task.          
a. Use CNN for your project dataset.      
b. Use Inception Model on your dataset.      
c. Use FLASK for creating Web Application foryour dataset      
In the Wiki Page, include a brief description of your dataset and your approach/results for this task.      

**CNN MODEL**       
**Tensorflow**      
TensorFlow is an open-source software library for data flow programming across a range of tasks. It is a symbolic math library, and also used for machine learning applications such as neural networks.     

**Deep Learning**     
Deep learning is part of a broader family of machine learning methods based on learning data representations, as opposed to task-specific algorithms. Learning can be supervised, semi-supervised or unsupervised.      

**Convolutional Neural Network**      
A Convolutional Neural Network (CNN) is comprised of one or more convolutional layers (often with a subsampling step) and then followed by one or more fully connected layers as in a standard multilayer neural network.      

**Data Set**       
The data set used in this assignment is 5 classes of different emotional expressions. The classes are images of 5 different categories as follows: "angry","disgust","happy","sad","surprise". Each class contains about 300 images.          

**Input**     
We have taken 4 files of data of type ubyte.gz. Two of them are training data labels and images and two of them are testing data labels and images.          
We first had two folders of training and testing data and each folder has 5 classes of facial expressions. We then converted this data using a python code into the ubyte.gz format.      

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/CNN/input.png)     

**Screenshot of Code Snippet**: 
We have a CNN model with 2 convoluational layers and one fully connected output layer. We have taken 16 features as input in the first layer and 36 features as input in the second layer. These values are basically our filter values. They traverse the input image with a stride of 2 and a max pooling of 2. We have used AdamOptimizer to optimize our errors.               

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/CNN/code.png)     

**Output**      
We ran AdamOptimizer and checked its accuracy value.        
AdamOptimizer : 42.10% accuracy         

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/CNN/output.jpeg)           

**Observations**      
We observed that the accuracy value 42 is quite less and we should improve our dataset by segmenting our images.        

**Tensorboard**          

Graph: Here in the graph as you can see we have a number of nodes and some are hidden and some visible. We also have sub-nodes that is alpha, weights and biases. We also have some dependencies between nodes like data dependencies and control dependencies.        
![Graph](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/CNN/graph.png)         

Entropy: This cross entropy graph shows us a deteriorating nature of the model. If we can see the entropy graph has a negetive slope, one of the values increase when the other decreases.        
![Cross Entropy](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/CNN/entropy.png)         
Histogram: Gives you the frequency of values.       
![Histogram](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/CNN/hist.png)      

**INCEPTION MODEL**         

**Inception Model**        
Inception-v3 is trained for the ImageNet Large Visual Recognition Challenge using the data from 2012. This is a standard task in computer vision, where models try to classify entire images into 1000 classes.        

**Data Set**         
The data set used in this assignment is 5 classes of different emotional expressions. The classes are images of 5 different categories as follows: "angry","disgust","happy","sad","surprise". Each class contains about 300 images.           

**Input**          
We have taken our dataset mentioned above of facial expressions with 5 classes:"angry","disgust","happy","sad","surprise" under faces_train folder.          
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/input.png)          
  
**Screenshot of Code Snippet**         
We are basically only retraining the last layer of the GoogleNet with our dataset keeping the initial layers untouched to classify whether our test image is of the expression "angry","disgust","happy","sad","surprise" , the one with the highest score. We are retraining the model with 100 iterations.        
         
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/code1.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/code2.png)     
    
**Output**         
We have taken a test image of class "angry" to predict whether it is giving the highest prediction score for the test image or not.             
Rose: 30%        
It does classify the test image correctly with the highest score of 30%          

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/output1.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/output2.png)                 
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/output3.png)                 
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/output4.png)            
     
**Observations**         
We observe that class "angry" is giving the highest prediction score for the test image.             
Rose: 30%        
It does classify the test image correctly with the highest score of 30%           

**Tensorboard**           

**Graph**: Here in the graph as you can see we have a number of nodes and some are hidden and some visible. We also have sub-nodes that is alpha, weights and biases. We also have some dependencies between nodes like data dependencies and control dependencies. This shows the 9 inception layers and the rest other layers with 22 layers in total.         
![Graph](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/graph.png)           

**Entropy and Accuracy**: This cross entropy graph shows us a deteriorating nature of the model. If we can see the entropy graph has a negetive slope, one of the values increase when the other decreases.       
The accuracy shows an increasing trend.             
![Cross Entropy](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/acccross.png)             

**Activations**           
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/activations.png)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/activations1.png)             

**Histogram**          
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/trainingops3.png)            

**Training**         
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/trainingops.png)         
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/INCEPTION/trainingops1.png)          

**FLASK**       

**Flask**          
Flask is a Python web framework built with a small core and easy-to-extend philosophy.         

**Data Set**         
The data set used in this assignment is 5 classes of different emotional expressions. The classes are images of 5 different categories as follows: "angry","disgust","happy","sad","surprise". Each class contains about 300 images.           

**Input**          
We have taken our dataset mentioned above of facial expressions with 5 classes:"angry","disgust","happy","sad","surprise". We have taken a few images from these classes for our web application to give the class of our image along with its probability.           
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/FLASK/input.png)             
  
**Screenshot of Code Snippet**        
We are basically labelling our test image using flask by taking all the classes from a file named 'output_labels' and finding out the probability of our test image for all our classes and the one with the highest probability is the actual class of expression.          
         
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/FLASK/code.png)          

**Output**      
We have created a web application having images from every class. Here are outputs of 3 classes with success values. They are "Disgust", "happy", "surprise".               

The image which was actually a disgust image is predicted as disgust with the highest probability as 43%           
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/FLASK/disgust.png)         
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/FLASK/disgust1.png)         
  
The image which was actually a happy image is predicted as happy with the highest probability as 53%            
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/FLASK/happy1.png)                     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/FLASK/happy.png)       

The image which was actually a disgust image is predicted as disgust with the highest probability as 96%          
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/FLASK/surprise1.png)                     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB5/Documentation/FLASK/surprise.png)                         
              
**Observations**      
We observe that:        
The image which was actually a disgust image is predicted as disgust with the highest probability as 43%        
The image which was actually a happy image is predicted as happy with the highest probability as 53%              
The image which was actually a disgust image is predicted as disgust with the highest probability as 96%           

**Link to Source code**     
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/LAB5/Source              
