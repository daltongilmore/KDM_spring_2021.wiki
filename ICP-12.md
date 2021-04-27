## ICP Description


## Learning Achievements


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
The resulting loss was .044% for the training.<br><br>
***
The next step was to use this data to predict data. I attempted to use the 2010-2015 data that has now been used for training to try and predict the WMT stock prices for the year of 2016. I used the same methods employed in the previous code to bring in the dataset for 2016 and shape/process the data into a pandas data frame.<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/6.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/7.PNG)<br><br>
The data was then used to predict the upcoming year and was plotted alongside the actual stock prices for the year.<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/8.PNG)<br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%2012/Screenshots/9.PNG)<br><br>

## Challenges

***


## Links
[ICP 12 - YouTube]()

