Member 1 Name: Fatema Hasta    
Class id: 4     

Member 2 Name: Mentey,Satya Venkata Ranga Janaki Sriram    
Class id: 12    

ICP team ID: 4-1   

**Contribution:**     
 We both contributed equally towards this assignment.       

**The Objective of the Lab Assignment 1 is:**      
* Build a simple application to give the summary of a video(choose threevideosrelated to your project)by using Clarifai API. Using OpenImg Library to the key-frame images from the clarifai API.      

* Classify the images collected from videos or dataset(for your project) using classification algorithms     

**Video Annotation**     

**Clarifai API**       
Automatically tag your images and video by content. Search and analyze your visual data without relying on additional text descriptions. They can rip through lengthy videos much faster than real-time and get more detailed time-series tags than any human could provide.      

**OpenIMAJ**    
OpenIMAJ is a set of libraries and tools for multimedia content analysis and content generation. OpenIMAJ is very broad and contains everything from state-of-the-art computer vision (e.g. SIFT descriptors, salient region detection, face detection, etc.) and advanced data clustering, through to software that performs analysis on the content, layout and structure of webpages.     
   
**ScreenShots**    

1. **Input Videos**      
We have given three videos as input based on facial expressions. They are:   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/I:p.png)
          
2. **Code**     
We have taken 3 emotional expression related videos and we have used OpenImag library and clarifai api to create frames and mainframes. The mainframes are tagged using Clarifai API.      
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/Keyframe.png)
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/Imageannot.png)
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/clarifai.png)    

3. **All the Outputs**     
There are two folders in this project named frames and mainframes and they are in their respective folders. Below are the screenshots of the mainframes for the three input videos.   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/o:p%2011.png)
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/o:p%201.png)
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/o:p%202.png)
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/O:p%20main%20frames.png)
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/frames.png)  
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/Screen%20Shot%202018-02-14%20at%206.27.52%20PM.png)
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/Screen%20Shot%202018-02-14%20at%206.30.28%20PM.png)
**Image Classification**      
**Naïve Bayes**    
The Naive Bayes Classifier technique is based on the so-called Bayesian theorem and is particularly suited when the dimensionality of the inputs is high. Despite its simplicity, Naive Bayes can often outperform more sophisticated classification methods. Naive Bayes classifiers are a family of simple probabilistic classifiers based on applying Bayes' theorem with strong (naive) independence assumptions between the features.     

**Random Forest**     
Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. Random decision forests correct for decision trees' habit of overfitting to their training set.   

**Decision Trees**     
A decision tree is a decision support tool that uses a tree-like graph or model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility.          

**ScreenShots**     

1. **Input Images**:       
We have training and test data images in train and test data folders. The data is about images of ten different categories as follows: "angry", "contempt", "disgust", "excited", "fear", "happy", "neutral", "sad", "scared", "surprise"         

![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/input.png)   
  
          
2. **Code**     
Here we are using 3 algorithms to classify the test dataset by training the model using the train data set.     

Naïve Bayes code:     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/naivebayes.png)     

Random Forest code:   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/randomforest.png)     

Decision Trees:    
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/decisiontrees.png)    

3. **All the Outputs**     
There are three folders in this project named nbmodel, rfmodel, dcmodel and they are in their respective folders Naive Bayes, Random Forest and Decision trees. Below are the screenshots of the mainframes for the confusion matrix of the 3 algorithms. 

Naïve Bayes output:     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/outputnaivebayes.png)     

Random Forest output:   
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/outputdecisiontree.png)     

Decision Trees output:    
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/outputrandomforest.png)    
   

The accuracies of  each algorithm is:     
Naïve Bayes: 44%     
Random Forest: 33.6%        
Decision Trees: 36.2%      

**Conclusion:**
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/LAB2/Documentation/table.png)    

We can therefore conclude that naivebayes performed better than random forest and decision trees but when we compare random forest and decision tree, decision tree performed better.    

**References**:    
https://www.clarifai.com/developer/        
http://openimaj.org/               

**Link to Source Code:**
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/LAB2
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/LAB2              



