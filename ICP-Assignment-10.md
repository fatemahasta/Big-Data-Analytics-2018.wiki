**Member 1 Name**: Fatema Hasta     
Class id: 4    

**Member 2 Name**: Mentey,Satya Venkata Ranga Janaki Sriram         
Class id: 12   

**ICP team ID**: 4-1   

**Contribution**: We both contributed equally towards this assignment.

**The Objective of the ICP Assignment 10 is**  
* Train the given dataset(given in source code) for 100 iterations using the inception model and report accuracy. Provide Tensor Board visualizations for Training, weights, loss etc. and validation.        
   
**Inception Model**      
Inception-v3 is trained for the ImageNet Large Visual Recognition Challenge using the data from 2012. This is a standard task in computer vision, where models try to classify entire images into 1000 classes.       

**Input**     
We have taken a dataset of flowers with 3 classes: roses, tulips and sunflower.     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/input.png)      
  
**Screenshot of Code Snippet**    
We are basically only retraining the last layer of the GoogleNet with our dataset keeping the initial layers untouched to classify whether our test image is a rose, tulip or sunflower, the one with the highest score. We are retraining the model with 100 iterations.  
         
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/code1.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/code2.png)     

**Output**      
We have taken a test image of class rose to predict whether it is giving the highest prediction score for the test image or not.           
Rose: 67%      
It does classify the test image correctly with the highest score of 67%       

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/output1.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/output2.png)                 
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/output3.png)                 

**Observations**      
We observe that class rose is giving the highest prediction score for the test image.           
Rose: 67%      
It does classify the test image correctly with the highest score of 67%       

**Tensorboard**        

Graph: Here in the graph as you can see we have a number of nodes and some are hidden and some visible. We also have sub-nodes that is alpha, weights and biases. We also have some dependencies between nodes like data dependencies and control dependencies. This shows the 9 inception layers and the rest other layers with 22 layers in total.         
![Graph](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/graph.png)         

Entropy and Accuracy: This cross entropy graph shows us a deteriorating nature of the model. If we can see the entropy graph has a negetive slope, one of the values increase when the other decreases.       
The accuracy shows an increasing trend.           
![Cross Entropy](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/acccross.png)          

Activations       
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/activations.png)             
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/activations1.png)          

Histogram      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/histo.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/histo1.png)       

Training      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/trainingops.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP10/Documentation/trainingops1.png)      

**Link to Source code**     
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/ICP10/Source              


