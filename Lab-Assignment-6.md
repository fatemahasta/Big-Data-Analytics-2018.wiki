**Member 1 Name**: Fatema Hasta        
Class id: 4       

**Member 2 Name**: Mentey,Satya Venkata Ranga Janaki Sriram             
Class id: 12       

**ICP team ID**: 4-1        

**Contribution**: We both contributed equally towards this assignment.       

**The Objective of the LAB Assignment 5 is**  
* Create the Following Android Applications:
1. Image classification (fuzzy) and object detection through the Spark API(the same as Lab 3 assignment)
2. TensorFlow Server REST API & Web Client
3. Image Classification using Tensorflow Lite

**CNN MODEL**       
**Tensorflow**      
TensorFlow is an open-source software library for data flow programming across a range of tasks. It is a symbolic math library, and also used for machine learning applications such as neural networks.     

**Deep Learning**     
Deep learning is part of a broader family of machine learning methods based on learning data representations, as opposed to task-specific algorithms. Learning can be supervised, semi-supervised or unsupervised.      

**Convolutional Neural Network**      
A Convolutional Neural Network (CNN) is comprised of one or more convolutional layers (often with a subsampling step) and then followed by one or more fully connected layers as in a standard multilayer neural network.      

**Data Set**       
The data set used in this assignment is 5 classes of different emotional expressions. The classes are images of 5 different categories as follows: "angry","disgust","happy","sad","surprise". Each class contains about 300 images.          

**SPARK**
**Data Set**         
The data set used in this assignment is 5 classes of different emotional expressions. The classes are images of 5 different categories as follows: "angry","disgust","happy","sad","surprise". Each class contains about 300 images.      

We have taken our dataset mentioned above of facial expressions with 5 classes:"angry","disgust","happy","sad","surprise". We have taken a few images from these classes for our android application to give the class of our image along with its probability.           
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/Spark/input.png) 
            
  
**Screenshot of Code Snippet**        
We are basically using spark API to classify our image among one of the classes. It also gives the probability or accuracy value of the class it predicted.                 
         
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/Spark/code.png)             

**Output**      
We have created an android application having images from every class. Here are outputs of 3 classes with success values. They are "Disgust", "happy", "surprise".               

The image which was actually a disgust image is predicted as disgust with the highest probability as 93%           
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/Spark/Disgust.jpg)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/Spark/Surprise1.jpg)             
              

The image which was actually a happy image is predicted as happy with the highest probability as 94%            
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/Spark/Happy.jpg)       
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/Spark/Happy1.jpg)                   
              

The image which was actually a surprise image is predicted as surprise with the highest probability as 91%          

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/Spark/Surprise.jpg)             ![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/Spark/Disgust1.jpg)             
                        
              
**Observations**      
We observe that:        
The image which was actually a disgust image is predicted as disgust with the highest probability as 93%        
The image which was actually a happy image is predicted as happy with the highest probability as 94%              
The image which was actually a surprise image is predicted as surprise with the highest probability as 91%           

                
**FLASK**       

**Flask**          
Flask is a Python web framework built with a small core and easy-to-extend philosophy.         

**Data Set**         
The data set used in this assignment is 5 classes of different emotional expressions. The classes are images of 5 different categories as follows: "angry","disgust","happy","sad","surprise". Each class contains about 300 images.           

**Input**          
We have taken our dataset mentioned above of facial expressions with 5 classes:"angry","disgust","happy","sad","surprise". We have taken a few images from these classes for our android application to give the class of our image along with its probability.           
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-cnn-web/input.png)             
  
**Screenshot of Code Snippet**        
We are basically labeling our test image using flask by taking all the classes from a file named 'output_labels' and finding out the probability of our test image for all our classes and the one with the highest probability is the actual class of expression.          
         
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-cnn-web/code.png)             

**Output**      
We have created an android application having images from every class. Here are outputs of 3 classes with success values. They are "Disgust", "happy", "surprise".               

The image which was actually a disgust image is predicted as disgust with the highest probability as 43.6%           
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-cnn-web/Disgust.jpg)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-cnn-web/Surprise1.jpg)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-cnn-web/disgust.png)               

The image which was actually a happy image is predicted as happy with the highest probability as 53.6%            
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-cnn-web/Happy.jpg)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-cnn-web/Happy1.jpg)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-cnn-web/happy.png)               

The image which was actually a surprise image is predicted as surprise with the highest probability as 96.07%          
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-cnn-web/Surprise.jpg)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-cnn-web/Disgust1.jpg)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-cnn-web/surprise.png)                        
              
**Observations**      
We observe that:        
The image which was actually a disgust image is predicted as disgust with the highest probability as 43.6%        
The image which was actually a happy image is predicted as happy with the highest probability as 53.6%              
The image which was actually a disgust image is predicted as disgust with the highest probability as 96.07%           

**Tensorflow Lite**

**Input**          
We have taken our dataset mentioned above of facial expressions with 5 classes:"angry","disgust","happy","sad","surprise" in a text file that is labels.txt       
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-lite/input.png)             
  
**Screenshot of Code Snippet**        
We are basically using our labels.txt file to dynamically identify faces in real time to predict what they are giving highest predictions for the facial expressions detected.         
         
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-lite/code1.png)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-lite/code2.png)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-lite/code3.png)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-lite/code4.png)             

**Output**      

Predictions of three expressions are given below:      

The image which was actually a happy face image is predicted as happy with the highest probability as 93.3%           
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-lite/happy.jpeg)             
 
The image which was actually a sad face image is predicted as sad with the highest probability as 13.7%            
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-lite/sad.jpeg)             
    
The image which was actually a angry face image is predicted as angry with the highest probability as 9.8%          
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB6/Documentation/tensorflow-lite/angry.jpeg)              
              
**Observations**      
We observe that:        
The image which was actually a happy image is predicted as happy with the highest probability as 93.3%        
The image which was actually a sad image is predicted as sad with the highest probability as 13.7%              
The image which was actually a angry image is predicted as angry with the highest probability as 9.8%           

Comparison between the three:      

For Spark Client Web server:      

We observe that:        
The image which was actually a disgust image is predicted as disgust with the highest probability as 93%        
The image which was actually a happy image is predicted as happy with the highest probability as 94%              
The image which was actually a surprise image is predicted as surprise with the highest probability as 91%      
   
For Flask Client Web server:

We observe that:        
The image which was actually a disgust image is predicted as disgust with the highest probability as 43.6%        
The image which was actually a happy image is predicted as happy with the highest probability as 53.6%              
The image which was actually a disgust image is predicted as disgust with the highest probability as 96.07%           

For Tensorflow Lite model:

We observe that:        
The image which was actually a happy image is predicted as happy with the highest probability as 93.3%        
The image which was actually a sad image is predicted as sad with the highest probability as 13.7%              
The image which was actually a angry image is predicted as angry with the highest probability as 9.8%           

Hence For both the common class taken is Happy. So Tensorflow lite moel gives us a better accuracy of 93.3% than Flask model which gives us an accuracy value of 53.6%. But spark gives the best accuracy with 94%.           

**Link to Source code**     
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/LAB6/Source              

