# TASK1 - Autoencoder

## CODE

Add one more hidden layer to autoencoder

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP6/Documentation/autoencoder/Screenshot%202020-05-01%20at%208.21.39%20PM.png)

Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstructionusing Matplotlib

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP6/Documentation/autoencoder/Screenshot%202020-05-01%20at%208.21.51%20PM.png)

Plotting the accuracy and loss graph

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP6/Documentation/autoencoder/Screenshot%202020-05-01%20at%208.23.48%20PM.png)

## OUTPUT

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP6/Documentation/autoencoder/Screenshot%202020-05-01%20at%208.24.12%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP6/Documentation/autoencoder/Screenshot%202020-05-01%20at%208.24.37%20PM.png)

## BONUS
Visualize the compressed version of the input data in the middle layer

`plt.imshow(encoded_imgs[1].reshape(16,2))
plt.show()`

# TASK2 - Denoisening Autoencoder

## CODE

Add one more hidden layer to autoencoder

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP6/Documentation/autoencoder/Screenshot%202020-05-01%20at%208.21.39%20PM.png)

Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstructionusing Matplotlib

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP6/Documentation/denoisening/Screenshot%202020-05-01%20at%208.25.26%20PM.png)

Plotting the accuracy and loss graph

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP6/Documentation/autoencoder/Screenshot%202020-05-01%20at%208.23.48%20PM.png)

## OUTPUT

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP6/Documentation/denoisening/Screenshot%202020-05-01%20at%208.25.42%20PM.png)

![](https://github.com/dhairyachandra/CSEE5590-Python-Deep-Learning-Programming/blob/master/DL_ICP6/Documentation/denoisening/Screenshot%202020-05-01%20at%208.25.52%20PM.png)

## BONUS
Visualize the compressed version of the input data in the middle layer

`ax = plt.subplot(4, n, i + 1 + n + n)
    plt.imshow(encoded_imgs[i].reshape(16, 2))
    plt.gray()
    ax.get_xaxis().set_visible(False)
    ax.get_yaxis().set_visible(False)`
