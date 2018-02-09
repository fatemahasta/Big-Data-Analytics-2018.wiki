Member 1 Name: Fatema Hasta     
Class id: 4    

Member 2 Name: Mentey,Satya Venkata Ranga Janaki Sriram         
Class id: 12   

ICP team ID: 4-1   

Contribution: We both contributed equally towards this assignment.

The Objective of the ICP Assignment 3 is:  
* We have a test dataset of 10 records with expected outcomes and a set of predictions. Calculate the Confusion Matrix for the below data(using code).    

Confusion Matrix:         
A confusion matrix is a table that is often used to describe the performance of a classification model (or "classifier") on a set of test data for which the true values are known.      
     
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP4/Documentation/matrix.png)    

There are some basic terms to understand in a confusion matrix. They are,    
True Positive (TP): These are cases in which we predicted yes, and it is actually true.    
True Negatives (TN): We predicted no, and it is actually negative.     
False Positive (FP): It is falsely predicted as positive.     
False Negative (FN): It is falsely classified as negative.      

Using this we were supposed to calculate the rates. Lets understand each of them.

Accuracy: The accuracy (AC) is the proportion of the total number of predictions that were correct. It is determined using the equation:          
                                                  (TP+TN)/total      
True Positive Rate: The recall or true positive rate (TP) is the proportion of positive cases that were correctly identified, as calculated using the equation:        
                                                  TP/actual yes     
False Positive Rate: The false positive rate (FP) is the proportion of negatives cases that were incorrectly classified as positive, as calculated usingthe equation:      
                                                  FP/actual no      
Specificity: Specificity is defined as the proportion of negatives cases that were classified correctly, as calculated using the equation:      
                                                  TN/actual no     
Precision: Precision is the proportion of the predicted positive cases that were correct, as calculated using the equation:         
                                                  TP/predicted yes     
Prevalence: Prevalence is how often does the yes condition actually occur in our sample     
                                                   actual yes/total     
     
Input:    
The input in the program is a test dataset of 10 records with expected outcomes and a set of predictions.            
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP4/Documentation/input.png) 
    
       
Screenshot of Code Snippet: In this code we are first converting the string input data into binary data that is ones and zeros. We are considering man as 1.0 and women as 0.0 and converting the input into binary format. We then use the confusionMetrics function to create the confusion matrix for this data and hence calculate the evaluation metrics.     
  
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP4/Documentation/code1.png)    
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP4/Documentation/code2.png)   

Output:     
The output of the program is the values for he evaluation metrics discussed above.  
![](https://github.com/fatemahasta/Big-Data-Analytics-2018/blob/master/ICP4/Documentation/output.png)   

References:    
http://www.dataschool.io/simple-guide-to-confusion-matrix-terminology/           

Link to Source code:     
https://github.com/fatemahasta/Big-Data-Analytics-2018/tree/master/ICP4/Source              


