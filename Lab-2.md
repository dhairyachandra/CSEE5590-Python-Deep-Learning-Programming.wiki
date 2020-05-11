# LAB 2 REPORT 
## (CS5590 APLS -Deep Learning Programming)

## Team Members:
* Dhairya Chandra (6)
* Tanvi Jain (22)

## OBJECTIVE
1. Build a Sequential model using keras to implement Linear Regression
2. Implement Logistic Regression on Heart Dataset
3. Image classification with CNN model on 10 monkey species dataset
4. Text classification with CNN model on movie review dataset
5. Text classification with LSTM model on movie review dataset
6. Compare the results of CNN and LSTM models
7. Apply Autoencoders on MNIST dataset and show the encoding and decoding

## Question 1
Build a Sequential model using keras to implement Linear Regression
### APPROACH
* Dataset used is boston housing dataset.
* Data frame has 506 rows and 14 columns.
* Constructed a Keras sequential model.
* We added two layers with activation functions 'relu'.
* The optimizer we used is SGD() with learning rate 0.1
* We took epochs as 50 and batch size as 64.

### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%201/1.png)

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%201/1g.png)

### Changing the learning rate from 0.1 to 0.01 - Loss has been decreased
### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%201/1b-a.png)
### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%201/Screenshot%202020-05-10%20at%205.33.15%20PM.png)

### Changing the Batch Size from 64 to 256 - Loss has been decreased
### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%201/Screenshot%202020-05-10%20at%205.33.28%20PM.png)
### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%201/Screenshot%202020-05-10%20at%205.33.48%20PM.png)

### Changing the optimizer from SGD to ADAM - Loss has been Increased 
### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%201/Screenshot%202020-05-10%20at%205.33.57%20PM.png)
### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%201/Screenshot%202020-05-10%20at%205.34.13%20PM.png)

### Changing Activation Function from relu to Sigmoid - Loss has been decreased
### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%201/Screenshot%202020-05-10%20at%205.34.25%20PM.png)
### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%201/Screenshot%202020-05-10%20at%205.34.39%20PM.png)

## Question 2
Implement Logistic Regression on Heart Dataset
### APPROACH
* Dataset used - heart which contains 76 attributes.
* We normalized the data between [0,1] before fitting it to model.
* Keras sequential model is created with 3 dense layers with activation function as 'relu' and 'sigmoid'.
* We used Adam optimizer and epochs 30.

### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%202/Screenshot%202020-05-10%20at%205.36.24%20PM.png)

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%202/Screenshot%202020-05-10%20at%205.36.40%20PM.png)

### Changed Epoches from 20 to 40 - Loss increased, accuracy decreased
### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%202/Screenshot%202020-05-10%20at%205.36.49%20PM.png)
### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%202/Screenshot%202020-05-10%20at%205.37.04%20PM.png)

### Changed activation function from sigmoid to softmax - Loss increased, accuracy decreased
### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%202/Screenshot%202020-05-10%20at%205.37.14%20PM.png)
### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%202/Screenshot%202020-05-10%20at%205.37.25%20PM.png)

### Changed batch size from 32 to 256 - Observed good performance. Loss decreased and accuracy increased
### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%202/Screenshot%202020-05-10%20at%205.37.37%20PM.png)

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%202/Screenshot%202020-05-10%20at%205.37.50%20PM.png)

# Question 3
Image classification with CNN model on 10 monkey species dataset
### APPROACH
* Dataset used Money Species.
* Dataset contains images in the training and validation data around 500MB.
* Loaded the training dataset and the validation dataset into the pandas.
* Created CNN model and used softmax activation function, batch-size: 32, optimizer: adam, epoch: 2
* Plotted Loss and Accuracy graph

### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%203/Screenshot%202020-05-10%20at%205.38.53%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%203/Screenshot%202020-05-10%20at%205.39.03%20PM.png)

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%203/Screenshot%202020-05-10%20at%205.39.27%20PM.png)

# Question 4
Text classification with CNN model on movie review dataset
### APPROACH
* Loaded test and train datasets
* Adding sentiment column to test dataset.
* Preprocessing and cleaning
* Seperating train and test dataset.
* Building the model and adding the convolutional layers.
* Fitting the model and Plotting the loss

### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%204/Screenshot%202020-05-10%20at%205.40.31%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%204/Screenshot%202020-05-10%20at%205.40.39%20PM.png)

### MODEL

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%204/Screenshot%202020-05-10%20at%205.40.54%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%204/Screenshot%202020-05-10%20at%205.41.02%20PM.png)

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%204/Screenshot%202020-05-10%20at%205.41.14%20PM.png)

# Question 5
Implement the text classification with LSTM model

### APPROACH
* Clean the dataset then tokenize the sentences ,lemmatize the words and created list of unique words
* Created the model and added the LSTM hidden layers.
* Created count of the number of epochs.
* Fitting the model and Plotting the loss

### CODE
LSTM Model
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%205/Screenshot%202020-05-10%20at%205.43.41%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%205/Screenshot%202020-05-10%20at%205.43.51%20PM.png)

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%205/Screenshot%202020-05-10%20at%205.44.02%20PM.png)

# Question 6
Compare the results of CNN and LSTM models

### Loss graph with CNN Model
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%204/Screenshot%202020-05-10%20at%205.41.14%20PM.png)

### Loss graph with LSTM Model
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%205/Screenshot%202020-05-10%20at%205.44.02%20PM.png)

### RESULT
CNN performs better than LSTM. However, LSTM is better than CNN for text classification. When the epoches are same for both then LSTM performs better than CNN

# Question 7
Apply Autoencoders on MNIST dataset and show the encoding and decoding
### APPROACH
* Setting dimensions for input, encoder and decoder
* Using model to map input to its reconstruction and for encoded representation.
* Creating the decoder layer
* Compiling the model and training the data set
* Adding noise to the model
* Fitting the autoencoder model and plotting the encoding and decoding.
* PLotting Loss and Accuracy graphs

### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%207/Screenshot%202020-05-10%20at%205.47.09%20PM.png)
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%207/Screenshot%202020-05-10%20at%205.47.17%20PM.png)
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%207/Screenshot%202020-05-10%20at%205.47.27%20PM.png)
Plotting Loss and Accuracy Graph

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%207/Screenshot%202020-05-10%20at%205.47.33%20PM.png)

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%207/Screenshot%202020-05-10%20at%205.47.49%20PM.png)
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab2/Documentation/Ques%207/Screenshot%202020-05-10%20at%205.47.56%20PM.png)