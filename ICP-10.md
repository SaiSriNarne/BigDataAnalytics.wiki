# Image Classification-
        It is the process of taking an input (like a picture) and outputting a class (like “cat”) or a probability that the input is a particular class (“there’s a 90% probability that this input is a cat”).The task of assigning an input image one label from a fixed set of categories. This is one of the core problems in Computer Vision that, despite its simplicity, has a large variety of practical applications. A good image classification model must be invariant to the cross product of all these variations, while simultaneously retaining sensitivity to the inter-class variations.

# Classification Techniques- 
         • Naïve Bayes
         • Decision Tree
         • Random Forest
         • Support Vector Machine (SVM)
**Naïve Bayes-** Naive Bayes is a simple, yet effective and commonly-used, machine learning classifier. It is a probabilistic classifier that makes classifications. It can also be represented using a very simple Bayesian network. Naive Bayes classifiers have been especially popular for text classification, and are a traditional solution for problems such as spam detection.

**Decision Tree- ** Decision tress often mimic the human level thinking so its so simple to understand the data and make some good interpretations. Decision trees actually make you see the logic for the data to interpret(not like black box algorithms like SVM,NN,etc..)

**Random Forest-** Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks that operates by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes or mean prediction of the individual trees.

**Support Vector Machine(SVM)-** A Support Vector Machine (SVM) is a discriminative classifier formally defined by a separating hyperplane. In other words, given labeled training data (supervised learning), the algorithm outputs an optimal hyperplane which categorizes new examples. In two dimensional space this hyperplane is a line dividing a plane in two parts where in each class lay in either side.

Data Considered- Bridge, Bench, Kite, Frisbee
Train and Test Images- 
Keywords- Bench, Bridge, Kite, Frisbee
Images per keyword(train)-15
Images per keyword(test)-5
Model Used in Code- Random Forest
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP10/RandomForest.JPG)
Key descriptors are generated for all the images in train and test.
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP10/keyDescriptors.JPG)

Confusion Matrix- It represents a table often classifying the data items knowing the true and predicted values.
Factors Affecting the Confusion Matrix:
* Domain based  Feature Selection
* RGB 
* Color Histogram
* SIFT / SURF
* Edge Detection
* Ambiguity between  Categories
* Different  Sources of Data for Training and Testing
* Social Media Data has a lot of diverse  as well noisy data 
* Size of Data
* Choice of Classification Algorithm
* Preprocessing  data in terms of size, noise data reduction  etc.
**Confusion Matrix for an image is-**
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP10/ConfusionMatrix.JPG)
Histogram of an image-
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP10/Histogram.JPG)

Final accuracy is measured to be accuracy
0.19047619047619047
Final Confusion Matrix-
 |=================== Confusion matrix ==========================
0.0  2.0  0.0  3.0  
0.0  1.0  2.0  2.0  
0.0  3.0  0.0  3.0  
0.0  1.0  1.0  3.0  
![](https://github.com/SaiSriNarne/BigDataAnalytics/blob/master/ICP10/final_output.PNG)

[Link to code](https://github.com/SaiSriNarne/BigDataAnalytics/tree/master/ICP10)

