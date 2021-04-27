## ICP Description
For this ICP we used a text data to train the model for text generation, however RNN (including LSTM) are well known for time series data. We were to find a time series data and create an RNN or LSTM to train on that data and make predictions. I chose Walmart's stock prices, and used old data to try and predict the prices for a certain year after training the data, and then comparing the results to the actual prices from that year.

## Learning Achievements
I learned about how hyperparameters function within RNN/LSTM models and how loss and accuracy can be affected. I realized that this is not too groundbreaking when it comes to predicting stocks, as it is easy to perform these operations for years that have already occurred, and more difficult to do in real time. It has become apparent to me, however, that this modeling could easily prove beneficial in many other areas when it comes to time series data and predictions. Both text generation and time series data prediction are useful assets for data analysis.

## Compare the model prediction with actual values and report on model performance
So for the ICP I decided to work with stock price information from Yahoo Financial, specifically with Walmart. I accessed the data through the yahoofinancials library and functions. <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/1.PNG)<br><br>
I first trained the data using the appropriate parameters and functions from yahoofinancials and implemented it so that it would acquire the data from years 2010 to 2015.
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/2.PNG)<br>
I then used the necessary code to transform and shape the data accordingly. <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/3.PNG)<br>
LSTM was then used to model the training data. The batch size was set to 16 with 25 Epochs. <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/4.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/5.PNG)<br>
The resulting loss was .44% for the training.<br><br>
***
The next step was to use this data to predict data. I attempted to use the 2010-2015 data that has now been used for training to try and predict the WMT stock prices for the year of 2016. I used the same methods employed in the previous code to bring in the dataset for 2016 and shape/process the data into a pandas data frame.<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/6.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/7.PNG)<br><br>
The data was then used to predict the upcoming year and was plotted alongside the actual stock prices for the year.<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/8.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/9.png)<br><br>
As one can see, the model actually did well to predict the stock prices for the year 2016. It accurately predicted the general flow of the prices' concurrent highs and lows, even if its curves were not as severe as the real data and a little bit behind as well (maybe 20 days). Overall, I would say that the model did its job well and was accurate to a moderate degree.

## Challenges
This ICP was easy and straightforward. Shaping and preprocessing the data took some effort, but once that was done, the rest flowed easily.
***


## Links
[ICP 12 - YouTube](https://youtu.be/gdz0joh7yXo)

