# **i) Introduction**<br/>

by Tuyen Vu and Tarik Salay
Lab's repository [can be found here](https://github.com/tariksalay/deep-learning-with-python/tree/master/LAB-2)
and the brief video [can be found here](https://vimeo.com/378172282)

# **ii) Objectives**<br/>

**Tasks:**

1. Build a Sequential model using keras to implement Linear Regression with any data set of your choice except the datasets being discussed in the class or used before

a. Show the graph on TensorBoard
b. Plot the loss and then change the below parameter and report your view how the result changes in each case
a.	learning rate
b.	batch size
c.	optimizer
d.	activation function


2. Implement *Logistic Regression on following dataset https://www.kaggle.com/ronitf/heart-disease-uci .
               
               a. Normalize the data before feeding it to the model
b. Show the Loss on TensorBoard
c. Change three hyperparameter and report how the accuracy changes

*Logistic regression: for understanding the difference between Linear Regression and Logistic Regression refer to this link: https://stackoverflow.com/questions/12146914/what-is-the-difference-between-linear-regression-and-logistic-regression


3. Implement the image classification with CNN model on anyone of the following datasets 

     https://www.kaggle.com/slothkong/10-monkey-species
     
     https://www.kaggle.com/prasunroy/natural-images


4. Implement the text classification with CNN model on the following movie reviews dataset   https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data.

5. Implement the text classification with LSTM model on the following movie reviews dataset.
https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data

   
6. Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results. Tune the hyperparameters to attain good accuracy and show the results.

7. Apply Autoencoders on MNIST dataset and show the encoding and decoding on a particular image. Make sure you document each and every line of the code. 


# **iii) Approaches/Methods**<br/>

# **iv) Workflow**<br/>

**Task1**
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q1.1.JPG)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q1.2.JPG)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q1.3.JPG)

**Task2**
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q2.1.JPG)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q2.2.JPG)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q2.3.JPG)

**Task3**
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q3.JPG)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q3.1.JPG)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q3.2.png)

**Task4**
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q4.JPG)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q4.1.JPG)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q4.2.JPG)

**Task5**

Code has run and we forgot to save the model, and when we tried to run it again it took so long to run and computer froze

![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q5.JPG)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q5.23.JPG)


**Task6**

LSTM performed better than CNN but since it frozen at the second time we cannot provide the exact number.


**Task7**

![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q7.JPG)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q7.2.JPG)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q7.3.png)
![](https://github.com/tariksalay/deep-learning-with-python/blob/master/LAB-2/Documentation/q7.4.png)



# **v) Datasets**<br/>
Kaggle has been really helpful to us throughout this project. Datasets could be found at:

[Dataset1](https://www.kaggle.com/shivam2503/diamonds/data#)
[Dataset2](https://www.kaggle.com/zhaoyingzhu/heartcsv)
[Dataset3](https://www.kaggle.com/slothkong/10-monkey-species)


# **vi) Parameters**<br/>
None

# **vii) Evaluation & Conclusion**<br/>
While at some examples adding more epochs helped to increase the accuracy, some of them didn't, as adding more layers. We had some issues with ML libraries and their compatibility with each other, final versions used in this project are Keras 2.2.5 and Tensorflow 1.10, but at some tasks I needed to change it again. This lab is a good exercise for anyone to have a better understanding with especially Keras library.