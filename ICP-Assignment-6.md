Member 1 Name: Fatema Hasta    
Class id: 4     

Member 2 Name: Mentey,Satya Venkata Ranga Janaki Sriram    
Class id: 12    

ICP team ID: 4-1   

**Contribution:**     
 We both contributed equally towards this assignment.       

**The Objective of the Lab Assignment 2 is:**      
* Use the video key frames from previous assignment for Image Classification/Object Detection Problem. Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.      

**Random Forest**     
Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. Random decision forests correct for decision trees' habit of overfitting to their training set.   

**Decision Trees**    
A decision tree is a decision support tool that uses a tree-like graph or model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility. It is one way to display an algorithm that only contains conditional control statements.    

**Fuzzy Classification**     
Fuzzy classification is the process of grouping elements into a fuzzy set whose membership function is defined by the truth value of a fuzzy propositional function. The membership function is computed the percentage (confidence rate) of matched features of images compared with features of each category. The confidence rate tells if a image belongs to a particular category.      


**ScreenShots**    

1. **Input**      
Feature Extraction: For Object detection, we have taken a video 'videoplayback.mkv' showing faces with different emotions. We are creating keyframes of this video and we are creating a bounding box around the images based on 3 reference images that is: 'happy.png', 'sad.png', 'angry.png'.        
For test image feature extraction, we create 3 text file of features  for 3 images of happy, sad and angry faces. Now our training and test data is ready.     

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP6/Documentation/input.png)      
Image Classification: For image classification we are giving the test and training data in the two text files in Test and train folders.      

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP6/Documentation/input1.png)      

          
2. **Code**     
For Object detection, we have taken a video 'videoplayback.mkv' showing faces with different emotions. We are creating keyframes of this video and we are creating a bounding box around the images based on 3 reference images that is: 'happy.png', 'sad.png', 'angry.png'.        
For test image feature extraction, we create 3 text file of features  for 3 images of happy, sad and angry faces. Now our training and test data is ready.      
We are then using decision tree and random forest to classify our test image.
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP6/Documentation/code1.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP6/Documentation/code2.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP6/Documentation/codeD.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP6/Documentation/codeR.png)      

3. **All the Outputs**     
We have the accuracy values of the three classes that is 'happy', 'sad', 'angry' and also the confusion matrix for both decision tree and random forest models.     

Bounding Box:       
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP6/Documentation/bouding%20box.png)     

Decision Tree:      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP6/Documentation/output1.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP6/Documentation/outputD.png) 

Random Forest:      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP6/Documentation/output2.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP6/Documentation/outputR.png)     
            
**Link to Source Code:**
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/ICP6


