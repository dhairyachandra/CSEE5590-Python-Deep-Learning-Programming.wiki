# Lab 1: Report

## Team Members:
* Dhairya Chandra (6)
* Tanvi Jain (22)

## OBJECTIVE:
Our objective is to use some concepts of Python such as Dictionary, Lists, Tuples, OOPs concept, web scrapping etc to solve some of the problems. 
Here are the list of Questions:
1. Given a collection of integers that might contain duplicates, nums, return all possible subsets
2. Concatenate two dictionaries and sort the concatenated dictionary by value. 
3. Airline   Booking   Reservation   System 
4. Go to [https://catalog.umkc.edu/course-offerings/graduate/comp-sci/](https://catalog.umkc.edu/course-offerings/graduate/comp-sci/) and fetch the course name and overview of course.
5. Perform three classification algorithms Naïve Bayes, SVM and KNN on any dataset.
6. Apply K-means on the dataset and report which K is the best using the elbow method.
7. Write a program in which take an Input file, use the simple approach to summarize a text file, read the data, tokenize the text into words and apply lemmatization technique on each word, find all the trigrams for the words, extract the top 10 of the most repeated trigrams based on their count, find all the sentences with the most repeated trigrams, extract those sentences and concatenate and print the concatenated result.
8. Create Multiple Regression by choosing a dataset of your choice. Evaluate the model using RMSE and R2.

## QUESTION 1
Given a collection of integers that might contain duplicates, nums, return all possible subsets. Do not include null subset.

### SOLUTION
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%201/Screenshot%202020-03-10%20at%201.59.24%20PM.png)

### WORKFLOW/APPROACH
*  We are making a function subset which is called in main function
*  Now we are considering each element in the set using for loop
*  If subset is there then it is appended
*  Also we are splitting the subset and printing all elements.
*  In main function we are inputting the array and entering the values in subset function

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%201/Screenshot%202020-03-10%20at%202.02.13%20PM.png)

## QUESTION 2
Concatenate two dictionaries and sort the concatenated dictionary by value. 

### SOLUTION
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%202/Screen%20Shot%202020-03-10%20at%2014.03.03%20PM.png)

### WORKFLOW/APPROACH
*  We are declaring two dictionaries dict1 and dict2
*  To concatenate these two dictionaries I am using the update function
*  After that, I am sorting the concatenated dictionaries by values using key lambda
*  At the end we are printing both dictionaries concatenated and sorted


### OUTPUT

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%202/Screen%20Shot%202020-03-10%20at%2014.03.35%20PM.png)

## QUESTION 3
Airline Booking Reservation System 

### SOLUTION
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%203/Screen%20Shot%202020-03-10%20at%2014.03.53%20PM.png)
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%203/Screen%20Shot%202020-03-10%20at%2014.04.04%20PM.png)
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%203/Screen%20Shot%202020-03-10%20at%2014.04.12%20PM.png)

### WORKFLOW/APPROACH
*  We have created six classes: flight, employee, passenger, baggage, fare and ticket
*  Employers will take input from passenger using passenger class
*  Flight cost is fixed if purchased from counter and varies if purchased online which is
calculated using random function
*  Using multiple inheritance flight details will be shown which is fetched from all classes
declared
*  Employee details and flight details will be shown on the console


### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%203/Screenshot%202020-03-10%20at%2011.36.40%20AM.png)

## QUESTION 4
Fetch the course name and overview of course using BeautifulSoup

### SOLUTION
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%204/Screen%20Shot%202020-03-10%20at%2014.04.44%20PM.png)

### WORKFLOW/APPROACH
* We have used beautiful soup to fetch contents from a web page
* Webpage is parsed using beautiful soup
* Now using inspect element I have selected the class where the content data is there
* I am using findall function to access each class and then using zip function I am
showing course title with its description
* Then I am printing course name and details

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%204/Screenshot%202020-03-10%20at%2012.04.49%20PM.png)

## QUESTION 5
Perform three classification algorithms Naïve Bayes, SVM and KNN on any dataset.

### SOLUTION
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%205/Screen%20Shot%202020-03-10%20at%2014.37.19%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%205/Screen%20Shot%202020-03-10%20at%2014.37.32%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%205/Screen%20Shot%202020-03-10%20at%2014.37.39%20PM.png)

### WORKFLOW/APPROACH
* We have used heart disease UCI database
* Then we are finding top 3 features
* After that we are print all null values from the dataset
* Then we are encoding the categorical features
* For classification we are splitting the test and train dataset using train_test_split 
* Three classification techniques are used on dataset: Naïve bayes, SVM and KNN 
* We are getting these results:
1. Naïve Bayes - Train score: 100%, Test score: 86.84%
2. SVM - Train score: 24.22%, Test score: 22.36%
3. KNN - Train score: 86.78%, Test score: 10.26%

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%205/Screenshot%202020-03-10%20at%201.11.23%20PM.png)

## QUESTION 6
Apply K-means on the dataset and report which K is the best using the elbow method.

### SOLUTION
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%206/Screen%20Shot%202020-03-10%20at%2014.38.21%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%206/Screen%20Shot%202020-03-10%20at%2014.38.28%20PM.png)

### WORKFLOW/APPROACH
* We have used Wine Quality dataset
* We have printed the null values, handled the missing values, and then finding the
most correlated features
* Preprocessing is done on the dataset
* Used elbow method on multiple clusters and generating the silhouette score

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%206/Screenshot%202020-03-10%20at%201.20.15%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%206/Picture%201.png)

## QUESTION 7
Write a program in which take an Input file, use the simple approach to summarize a text file, read the data, tokenize the text into words and apply lemmatization technique on each word, find all the trigrams for the words, extract the top 10 of the most repeated trigrams based on their count, find all the sentences with the most repeated trigrams, extract those sentences and concatenate and print the concatenated result.

### SOLUTION
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%207/Screen%20Shot%202020-03-10%20at%2014.39.36%20PM.png)
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%207/Screen%20Shot%202020-03-10%20at%2014.39.48%20PM.png)
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%207/Screen%20Shot%202020-03-10%20at%2014.39.56%20PM.png)

### WORKFLOW/APPROACH
* Reading input from given text file
* Tokenizing the input file and storing the tokenized text in txt file
* Lemmatize the input file to split words into parts of speech and stored in separate txt
file
* Performed trigram and split the sentence and stored in a txt file
* Top 10 repeated trigrams are printed
* Then we finally printed the most repeated trigram

### OUTPUT

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%207/Screenshot%202020-03-10%20at%201.42.06%20PM.png)
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%207/Screen%20Shot%202020-03-10%20at%2013.44.27%20PM.png)

## QUESTION 8
Create Multiple Regression by choosing a dataset of your choice. Evaluate the model using RMSE and R2.

### SOLUTION
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%208/Screen%20Shot%202020-03-10%20at%2014.40.46%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%208/Screen%20Shot%202020-03-10%20at%2014.40.54%20PM.png)

### WORKFLOW/APPROACH
* Using Heart Disease dataset
* Printing the null values
* Plotting the heat map of Pearson correlation
* Printing the top 5 correlated features
* Building the linear regression model and splitting the dataset for training and testing
* Evaluated the scores for R2, RMSE
* Finally plotting the linear regression model

### OUTPUT

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%208/Screen%20Shot%202020-03-10%20at%2014.41.27%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/Lab1/Documentation/Ques%208/Picture%201.png)

## Conclusion
We learned how to apply deep learning concepts and algorithms to draw beautiful insights from data and predict the output. By performing all the tasks, we got hands on experience in Python and deep learning concepts. We also explored how to use NLTK(Natural Language Toolkit) and explored how python is collaborated with machine learning.

## Links
### Youtube: [Click Here](https://youtu.be/q-cGjCc369Y)
### Github: [Click Here](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/tree/master/Lab1)

