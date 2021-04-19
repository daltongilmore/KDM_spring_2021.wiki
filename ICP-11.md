## ICP Description
For this ICP, we focused on Autoencoding within artificial neural networks. We utilized CNN - Convolutional Neural Networks and Keras (a library for artificial neural networks). I utilized the dataset of CIFAR-10 within Keras. We altered the hyperparameters and code in order to best fit the source code to the new dataset and reported the results, such as the accuracy and any notable changes/results. 

## Learning Achievements
Autoencoders are artificial neural networks that essentially do the work and learning for us, given the right inputs for the datasets. They learn an encoding for the data by training the network to ignore anything discerned to be noise. They can be very useful for image recognition and I can see how they could easily be used within a machine or network to recognize certain images such as faces or anything else that might be necessary to look for, given the situation. It is necessary to impose the correct hyperparameters within these networks in order to get the best results for specific sets of data.

## Source Code Results
Source code setup/results for reference: <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/source1.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/source2.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/source3.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/source4.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/source5.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/source6.PNG)<br>


## Running the Source Code on a Different Dataset
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/1_1.PNG)<br>
### Part A: Accuracy of the Model
The accuracy of the model did not turn out to be very high (.64 acc, .62 val_acc).<br>
Image detail was probably severely lowered in the process, which contributed to low accuracy. <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/a_1.PNG)<br>

### Part B: Describe the Dataset
The CIFAR-10 small photo classification problem is a standard dataset used in computer vision and deep learning and was collected by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton. <br>
It can be used as the basis for learning and practicing how to develop, evaluate, and use convolutional deep learning neural networks for image classification from scratch.<br>
This dataset consists of 60,000 32x32 color images, with 50,000 of them being training images and 10,000 of them being test images - all labeled over 10 categories.<br><br>
Classes with example images: <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/b_classes.PNG)<br>

### Part C: Hyperparameters
The first parameter I altered was the number of layers in the autoencoder - I added one layer each to the encoding and decoding processes in order to support reducing and expanding the larger input size (3072). <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/c_1.PNG)<br>
The next parameter changed was the size of the plt figure in order to fit the input size of 3072 - it is changed to (32, 32, 3). <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/c_2.PNG)<br>
I also changed the filter and pool sizes in order to accommodate for the size and nature of the dataset (filter size = 5, pool size = 3)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/c_3.PNG)<br>
### Part D: Other Observations
The most worthy observation I had was that of the 10 model predictions that I applied, only one was wrong (the 4th one predicted 8 but the corresponding label was 0) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2011/Screenshots/d_1.PNG)<br>

## Challenges
This ICP was straightforward and not difficult. It did take some time to figure out how to get the best results for the new dataset.
***


## Links
[ICP 11 - YouTube](https://www.youtube.com/watch?v=j0u22e1OA7A)

