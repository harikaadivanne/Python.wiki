				DEEP LEARNING

			         LAB ASSIGNMNET – 2
NAME: HARIKA ADIVANNE

CLASS ID: 02

INTRODUCTION:

In this assignment the main focus to implement text classification with CNN model and plotting the graph in tensor board to observe the results of changed parameters.

Objective:

The key objective here is to implement text classification with CNN model and plotting the graph in tensor board to observe the results of changed parameters and analyze the accuracy and loss based on the iterations.

METHODS:

Here I have implement CNN model by considering the data with different classes. Firstly created a class textcnn and declared placeholders for input, output and drop out so that it can be tracked for 12 regularization loss. Created convolutional and max pool layer for an each filter size, in this I applied non-linearity and combined all pool features ad finalized all the predictions to calculate loss accuracy for taken dataset.

	For the training data I declared all the parameters such as model, training and misc parameters and loaded the data to build vocabulary and after shuffling data is splitted into training and testing, plotted summaries by declaring all the variables for accuracy and loss.
WORKFLOW

•	Installed required packages

•	Applied convolution and max pooling

•	Initialized variables

•	Divided into training and testing

•	Used parameters for prediction

•	Calculated loss

•	Calculated accuracy

DATASETS:

Data set is used to implement the CNN model. This dataset has five different classes in it to predict the accuracy and loss.

PARAMETERS:

Embedding size

Filter size

EVALUATION:

Source code:
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/1.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/2.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/3.jpeg)
Graph:
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/4.jpeg)
Training Model:
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/2.1.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/2.2.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/2.3.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/2.4.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/2.5.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/2.6.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/2.7.jpeg)
Output:
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/output%202.1.1.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/output%202.1.2.jpeg)
Graphs:
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/o1.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/o2.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/o3.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/o4.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/o5.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/o6.jpeg)
![](https://github.com/harikaadivanne/Python/blob/master/DL%202/DOCUMENTATION/o7.jpeg)

CONCLUSION:

Here in this model there are many iterations so in each increase in iteration there is increase in accuracy and there is a decrease in loss.

