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

## Ques 1
Given a collection of integers that might contain duplicates, nums, return all possible subsets. Do not include null subset.
Example:Input: [1,2,2]
Output: [ [1], [2], [1,2], [2,2], [1,2,2] ]

### Solution
`
def subset(arr, n):
    _list = []

    for i in range(2 ** n):
        subset = ""
        # consider each element in the set
        for j in range(n):
            if (i & (1 << j)) != 0:
                subset += str(arr[j]) + "|"
        # if subset is encountered for the first time
        if subset not in _list and len(subset) > 0:
            _list.append(subset)
            # consider every subset
    for subset in _list:
        # split the subset and print its elements
        arr = subset.split('|')
        for string in arr:
            print(string, end=" ")
        print()

if __name__ == '__main__':
    arr = [1, 2, 2]
    n = len(arr)
    subset(arr, n)

`