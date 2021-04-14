## ICP Description
For this ICP, we focused on Sentiment Analysis. Sentiment analysis studies the subjective information in an expression and essentially determines the mood of or expressed attitudes toward a topic (classified as being positive, negative, or neutral). We changed hyperparameters of relevant source code in order to compare the results to elicit how a program can achieve thorough understandings of sentiment analysis within text.

## Learning Achievements
I learned about the effects of model training on GPU and RAM, i.e. computer performance. Without the right tuning and allocation of resources, data analysis techniques such as a program for sentiment analysis can talk a relatively long time to produce results. I learned that sentiment analysis is a useful tool for analyzing data and finding certain accuracies within a model for predicting how well it will perform and how desirable the results might be.
***

## Setup: Running the Source Code
Results for 70/30 train/test:<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/source.PNG)

## Changing & Comparing Hyperparameters
### Part A
**Change the train/test ratio and compare your findings with original train/test split (70/30). Explain why you are observing these changes (if any).**<br>
I first changed the train/text ratio to 80/20. <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/a_1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/a_2.PNG)
<br>As you can see, the loss values are lower and the accuracy is higher because the model is better fitting the data due to having more training data available. <br>
I then changed the train/text ratio to 60/40. <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/a_3.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/a_4.PNG)
<br>The loss values are higher and the accuracy is lower - the opposite effect of 80/20. This is due to a lack of training data making the model not fit as well to the data.

### Part B
**Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.**<br>
Added a layer with "units=900":<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/b_1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/b_2.PNG)<br>
Adding this layer did not change much compared to the original settings - the accuracy was both lower and higher across the epochs.<br><br>
Removed the layer with "units=500":<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/b_3.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/b_4.PNG)<br>
Removing this layer had very similar results to adding a layer. It can also be noted that removing a layer poses a higher risk of overfitting the data.
### Part C
**Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.**<br>
With the dropout ratio changed to .25, the changes were minimal other than slightly increased accuracy as seen below. <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/c_1.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/c_2.PNG)<br>

Changing the dropout ratio to .75 was much more effective than .25, as it increased the loss by a relatively large amount for the third and fourth Epochs (around 4x the original loss) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/c_3.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/c_4.PNG)<br>

### Part D
**Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model.**<br>
Changing the sample size to 4000 had a large effect on the results.
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/d_1.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/d_2.PNG)<br>
As you can see, the test loss spiked up to almost double the original value and the test accuracy decreased by a considerable amount.
### Part E
**Change the batch size and report the difference in model performance if any.**<br>
When the batch size is doubled to 512, there are not many notable changes other than slightly less loss and slightly less accuracy. Also, the time it took to train it was about 100 seconds shorter for each Epoch.<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/e_1.PNG)<br>

For a batch size of half the original, 128, the model took around 20 less seconds on average for each Epoch.
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/e_2.PNG)<br>
### Part F
**Report all the changes into a tabular form for easy comparison.**<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2010/Screenshots/table.PNG)
***

## Challenges
This ICP was straightforward and not too challenging. The only challenge was waiting for the model to perform and making sure enough RAM was allocated.
***


## Links
[ICP 10 - YouTube](https://youtu.be/bkCJLAJG26g)

