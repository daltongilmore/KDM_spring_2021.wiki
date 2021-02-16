## ICP Description
The purpose of ICP 4 is to strengthen our knowledge and experience of data analysis through PySpark, a Python API that works with large sets of data through the use of Apache Spark in Python. After building our spark session, we were to perform 3 transformations and 3 actions on a csv file with a large amount of data. Transformations are functions that produce a new way to look at the data from the existing data, and actions are working with the actual dataset to pull information and make analyses.

## Learning Achievements
For the fourth ICP, I gained a better understanding of Spark components and architecture. I became more familiar with analyzing data within a spreadsheet and how both transformations and actions can separate and work with data in the most useful ways possible, especially when used with one another. I learned about the abundance of different methods of transforming data and performing actions on data and how different methods yield different results for many different types of analysis that cover many situations and give you a much deeper look at the data - all thanks to Spark and its various functions.

## Task 1: Transformations
### Description
For task 1, I performed three transformations on the dataset: Sorting, filtering, and using a conditional if statement to narrow down results as well as add some results of my own. For the conditional if statement, I went through the "PaymentMethod" column and checked if each row contained the word "check" or not. The result was the "PaymentMethod" column alongside a newly created column that displayed a 0 or 1 next to each row, depending on if the row in the column contained the word "check" or not. For sorting, I used the sort method to sort the data in ascending order according to the values in the "TotalCharges" column. Lastly, for filtering, I used the sorted dataset from the sorting section and applied the filter method to remove the rows that did not have phone service or internet service, i.e. if those respective columns had the word "no" in them.
### Takeaway
Firstly, the conditional if statement I used is a good tool for creating new informational columns - in fact, there is already a column in the dataset that has 0's and 1's for if the customer is a senior citizen, and that could have easily been created through a method similar to mine. This transformation that utilizes the "when", "lit", and "lower" methods taught me how transformations don't have to be straightforward through a single function. Transformations are about looking at the data through a new perspective and there are many different functions that can achieve many different perspectives. 
For sorting, I learned that Spark makes it easy to sort through data, which is important because sorting is one of the most important, basic forms of analyzing data because it makes it easier to understand, analyze, and visualize. Sorting is especially useful when it comes to numbers - by organizing a column of numbers in a certain order, many actions can now be utilized on the data that can take analyzation to the next level. 
As for filtering, this is just another amazing way of sorting through data. Filtering is important because it is extremely easy to get lost in a large set of data, and filtering out unnecessary columns or other data can help get rid of that noise so that you can focus on the main ideas or specific parts of the data for the best analyzation. In my example, removing customers that do not have phone or internet service is helpful because it gives you a better idea of what customers that are actually heavily involved in the company are paying, rather than the small fees that belong to the customers that are barely involved.

## Task 2: Actions
### Description
For the first action, I used the collect method to collect the data in the customer ID row, which returned the elements of the row in an array. Secondly, I used collect_list and collect_set to return all the values of the Total Charges column with and without duplicates. Lastly, I used the first and last methods to return the first and last entries of the Monthly Charges column.
### Takeaway
Collecting the data within a large dataset is an easy and efficient way to narrow down some information and make it more visible in order to analyze it or perform more actions on it. In my ICP, as I collected the info for the customer ID column, I saw for myself that specific subsets of data can be made more clear by separating them from the original set as an array. Seeing this list of IDs by itself is a much easier way to access this information than when its surrounded by so many other different columns. 
Collecting the data as a list or set is another useful way to highlight a specific portion of data, and the ability to remove or keep duplicates by making it a list or set is useful for many different data analysis situations depending on what you need to see. Collecting it this way is also useful on sorted data, because it portrays the sorted data in a row, making it easier to visualize and see patterns, as well as easier to further work with when it's in a list/set.
Lastly, pulling the first and last entries of data from a specific part of the data can be important depending on how the data was organized in the first place. Depending on the data set, these functions might allow you to see the very first or last piece of data entered within a column, which can elicit information about the data based on why some of the data came before other parts of it. This also applies to data when its sorted first, as pulling the first and last entries can easily highlight the minimum and maximum values of a set of data, which are always important for evaluation.

***

## Challenges
The hardest part of this ICP was walking the fine line between transformations and actions - I understand both, but its easy to get carried away and turn a transformation into an action as well. This is all apart of the data analysis process, as its important to make sure you know which specific methods you are employing on the data in order to know what to expect from the results and thus be able to accurately deduce information. Whether its transforming, inspecting, cleansing, modeling, etc., data analysis has many different ways of approaching data and the best results can be extracted when you know which ones to appropriately use at the right times on the right data.

***

## Screenshots
### GitHub Repository:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%204/Screenshots/github.PNG)

### Initial code:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%204/Screenshots/setup1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%204/Screenshots/setup2.PNG)

### Task 1 code + execution:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%204/Screenshots/transform1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%204/Screenshots/transform2.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%204/Screenshots/transform3.PNG)

### Task 2 code + execution:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%204/Screenshots/action1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%204/Screenshots/action2.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%204/Screenshots/action3.PNG)
***

## Links
[ICP 4 - YouTube](https://youtu.be/YM-FbrWZx40)

