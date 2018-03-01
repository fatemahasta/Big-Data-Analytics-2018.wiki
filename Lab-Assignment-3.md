Member 1 Name: Fatema Hasta    
Class id: 4     

Member 2 Name: Mentey,Satya Venkata Ranga Janaki Sriram    
Class id: 12    

ICP team ID: 4-1   

**Contribution:**     
 We both contributed equally towards this assignment.       

**The Objective of the Lab Assignment 3 is:**      
* Write a spark program for the following Machine Learning Task. Use   the   project   dataset   for   Image   Classification/Object   Detection   Problem.   Handle   fuzzy classification/object  detection  task  using  at  least  two  classification  algorithms  (e.g.,  Decision  Tree, Random Forest, Naive Bayes). Report the accuracy and confusion matrix obtained.In the Wiki Page, include a brief description of your dataset and your approach and results for image classification.       

* Write an Android application        
1. Image classification/object detection using Clarifei API https://www.clarifai.com/api     
2. Image classification (fuzzy) and object detection through the Spark API      

**Spark Programming**

**Random Forest**     
Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. Random decision forests correct for decision trees' habit of overfitting to their training set.   

**Decision Trees**    
A decision tree is a decision support tool that uses a tree-like graph or model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility. It is one way to display an algorithm that only contains conditional control statements.      

**Naive Bayes**      
In machine learning, naive Bayes classifiers are a family of simple probabilistic classifiers based on applying Bayes' theorem with strong (naive) independence assumptions between the features.     

**Fuzzy Classification**     
Fuzzy classification is the process of grouping elements into a fuzzy set whose membership function is defined by the truth value of a fuzzy propositional function. The membership function is computed the percentage (confidence rate) of matched features of images compared with features of each category. The confidence rate tells if a image belongs to a particular category.      

**ScreenShots**    

1. **Input**      
Feature Extraction: For Object detection, we have taken our project dataset showing faces with different expressions with different emotions. We are creating a bounding box around the images based on 3 reference images based on 3 expression classes that is: 'angry', 'contempt', 'disgust'.         
For test image feature extraction, we create 10 text file of features for 10 expressions (10 classes in data set) of happy, sad, angry, contempt, disgust, excited, fear, neutral, scared, surprise. Now our training and test data is ready.   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/input.png)       
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/train.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/test.png)      


Image Classification: For image classification we are giving the test and training data in the two text files in Test and train folders.      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/input.png)       
      
2. **Code**     
For Object detection, we have taken our project dataset showing faces with different expressions with different emotions. We are creating a bounding box around the images based on 3 reference images based on 3 expression classes that is: 'angry', 'contempt', 'disgust'.         

For test image feature extraction, we create 10 text file of features for 10 expressions (10 classes in data set) of happy, sad, angry, contempt, disgust, excited, fear, neutral, scared, surprise. Now our training and test data is ready.     
We are then using decision tree, random forest, and naive bayes to classify our test image.
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/code1.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/code2.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/codeD.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/codeR.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/codeN.png)      


3. **All the Outputs**     
We have the accuracy values of the classes and also the confusion matrix for both decision tree and random forest and naive bayes models.     

Bounding Box:       
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/boundingbox.png)       

Decision Tree:      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/output1.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/outputD.png) 

Random Forest:      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/output2.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/outputR.png)     

Naive Bayes:      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/output3.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/outputN.png)     

**Observation**
We observed that the classes disgust and happy have more number of images being classified with accuracy 71.2% and 69.3% for Decision tree model.     
We observed that the classes happy and sad have more number of images being classified with accuracy 88% and 84% for Random forest model.      
We observed that the classes happy and angry have more number of images being classified with accuracy 38% and 36% for Naive bayes model.     

According to this, we can observe that Random Forest performs best. We then have Decision tree and then naive bayes at the  later stage.     
            
**Android application**        
**1. Image classification/object detection using Clarifei API https://www.clarifai.com/api     **

I have used Clarifai API to identify details of the image.   
https://clarifai.com/developer/docs/    

**Web Applications:**    
**Web Application for Home Page:** Here the user will have two options to choose from: Either he can select camera to click a photograph or he can use Gallery to upload a photograph from his phone gallery. Once he chooses this the photo will appear on the page.    
![Application for Home Page](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/HomePage.png)   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/Camera.png)

**Web Application for Item**     
Here the name of the item will be displayed depending on the highest percentage prediction result.   
![Application for Identification of item](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/ItemIdentify.png)   

**Web Application for ItemFound:**   
Once we click on the Identify Item button, all the different image names captured by clarifai api will be displayed with their probable percentage prediction values.   
![Application for Values for items identified](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/ItemValues.png)  

2. **Image classification (fuzzy) and object detection through the Spark API**  

**ScreenShots**    

1. **Input**      
Here we have an image as an input either clicked by camera or chosen from photo-gallery. We have selected a flower image from the gallery.      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/SPARKANDROID/input.png)     

2. **Code**     
Here we are using fuzzy classification to detect possible values for the object that is fuzzy possible values along with predictions. We have predicted values for the flower image.     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/SPARKANDROID/code.png)      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/SPARKANDROID/code1.png)     

3. **Output**     
Here we get the fuzzy values for the the image chosen using spark API. It is correctly detected as a flower with 98% accuracy. The other possible predictions are color, nature, flaura.       
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/SPARKANDROID/output1.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/SPARKANDROID/output2.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/SPARKANDROID/output3.png)     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB3/Documentation/SPARKANDROID/output4.png)     

**Link to Source Code**      
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/LAB3         






