Deep Learning
Lab Assignment – 2


Introduction:

Here we are implementing CNN with the help of a few datasets named “battles.csv, characterdeaths.
csv, character-predictions.csv” for text classification in which the data is about all the
battles in Game of Thrones. Basically CNN consists of multiple convolutional layers. The CNN is
designed to analyze 2D structure of an input image. The CNN is better to train as they have
many fewer parameters than fully connected networks which comes as an advantage here.


Objectives:

Here we are using Game of thrones datasets for implementation of text classification on CNN
through which the graphs are plotted using tensor flow and then we also need to evaluate the
changes by modifying some hyper parameters and find out the accuracy and loss.


Approaches/Methods:

• Consider the following datasets namely “battles.csv, character-deaths.csv, characterpredictions.
csv
• We are using Adam optimizer in order to construct the model
• Initially the data from the dataset is read and build model
• Then the data is converted into json format and create placeholders for X,Y
• Then split the data into two parts train data and test data
• The train data and test data need to be in the ratio 20:80
• Now store the summary of the data session into a folder

Workflow:

• Consider the datasets through which we perform the text classification over CNN.
• Modify some of the hyper parameters and identify the accuracy and loss
The workflow is as follows

Configuration:

• PyCharm Editor 3.4
• Tensor Board


DataSets:

We considered Game of Thrones dataset which has different csv files.
Parameters:
We considered the parameters no.of epochs, learning rate and so on in order identify the
accuracy and loss.
Evaluation and Discussion:
The built model using CNN can be viewed using the tensor board by considering the user data.
Then by using an python file named eval.py we can use the data that is only needed and we can
exclude the remaining data


Conclusion:

By using this training set we obtained better results. But we can observe better accuracy results
by using RNN than CNN.

![](https://github.com/srinivas40687/Deep_Learning/blob/master/Lab2/Documentation/Accuracy_Max.png)
![](https://github.com/srinivas40687/Deep_Learning/blob/master/Lab2/Documentation/Accuracy_min.png)
![](https://github.com/srinivas40687/Deep_Learning/blob/master/Lab2/Documentation/Accuracy_stddev.png)
