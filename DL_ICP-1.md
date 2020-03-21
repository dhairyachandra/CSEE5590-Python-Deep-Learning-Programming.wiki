# In-class programming:

## Task 1: Use the use case in the class: Add more dense layers to the existing code and check how the accuracy changes

I have added more dense layers in the given source code by using the below code.<br>
`my_first_nn.add(Dense(90, input_dim=8,  activation='relu'))`

### CODE
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP1/Document/Q1.png)

### OUTPUT
![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP1/Document/Q1%20run.png)

## Task 2: Change the data source to Breast Cancerdataset * available in the source folder and make required changes

I have changed the dataset to breast cancer in the below code:
<br> `dataset = pd.read_csv("breastcancer.csv")`
<br>
Encoding the categorical data <br>
`from sklearn.preprocessing import LabelEncoder`<br>
`labelencoder_X_1 = LabelEncoder()`<br>
`y = labelencoder_X_1.fit_transform(y)`
<br>

## Task 3: Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below).
<br>
`from sklearn.preprocessing import StandardScaler`<br>
`sc = StandardScaler()`

<br>

### CODE

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP1/Document/Q2%2C3.png)

### SOLUTION

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP1/Document/Code%202%2C3.png)