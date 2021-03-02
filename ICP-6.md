## ICP Description
For this ICP, we learned about LDA (Latent Dirichlet Allocation) and how to apply it in Python. LDA is a generative statistical model for collections of discrete data. We selected 3 hyperparameters to input different values across multiple runs and compare coherency scores.
## Learning Achievements
I learned how powerful LDA is when it comes to identifying topics within documents and grouping data to topics. It is not restricted to Natural Language Processing and has many functionalities that provide very useful means of data analysis through text mining. I also learned that by tampering with its parameters it is easy to figure out how it works and how it can be used to group data coherently and elicit important topics within text and relationships between those topics. Lastly, when it comes to the specific parameters, I discovered how lower and higher values across num_topics, passes, and eta parameters can yield different coherency scores and graphs. I gathered conclusions from my data and found what I thought to be the best and worst values for each parameter.
## Task: Multiple Runs with Different Parameters
### Description of Parameter Selection
The 3 hyperparameters I selected to change for the assignment were num_topics, passes, and eta. I chose num_topics (the number of requested latent topics to be extracted from the corpus) because changing the number of request latent topics to be extracted from the corpus would yield much different results and easily affect the coherence score. Next, I chose passes because you would expect higher passes to give a higher coherence score, which is why it is good to test to see if that stays universally true or not. Lastly, I chose the eta parameter because changing the distribution over word weights within each topic will be sure to yield much different coherence scores as will since it is one of the parameters that controls the degree of smoothing that occurs.

### Run 1
I went with the original parameter values for the first run because it returned a different result that the professor's. I used this run as a starting point, as it had a decent score.  <br>
num_topics = 7, passes = 15, eta = .61 <br>
coherence score = 0.4152149432756076 <br>

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run1_1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run1_c.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run1_2.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run1_graph.PNG) <br>

### Run 2
In this run I tested a lower value for num_topics to get an idea of what a score would look like with very few topics analyzed. I expected an ever lower score. <br>
num_topics = 2, passes = 15, eta = .5 <br>
coherence score = 0.3768436833155011<br>

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run2_1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run2_c.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run2_2.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run2_graph.PNG) <br>

### Run 3
Testing a very low value for passes, expected low score yielded true. <br>
num_topics = 7, passes = 3, eta = .5 <br>
coherence score = 0.3177610244646522<br>

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run3_1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run3_c.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run3_2.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run3_graph.PNG) <br>

### Run 4
Testing a very low value for eta, expected slightly lower score than first run but was not much lower - smoothing is not always that effective on coherence score when lowered. <br>
num_topics = 7, passes = 12, eta = .1 <br>
coherence score = 0.40681628213369697<br>

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run4_1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run4_c.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run4_2.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run4_graph.PNG) <br>

### Run 5
Pushing topic number very high - expected higher score and was slightly higher. Graph shows decent overlap, and a lot of overlap in a very condensed area for topics after the first 8 - this is most likely due to it struggling to find bigger topics after 8, so the last 5-7 topics are very similar and in the same area. <br>
num_topics = 15, passes = 12, eta = .5 <br>
coherence score = 0.4196839043397948<br>

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run5_1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run5_c.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run5_2.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run5_graph.PNG) <br>

### Run 6
High value for passes - expecting not much of an effect because there is a certain point where any more passes won't improve the score any further. Slightly higher score plus a graph with no overlap - higher passes have a large effect on accuracy within topics so they are well separated, covering areas that are not shared by another topic. <br>
num_topics = 7, passes = 20, eta = .5 <br>
coherence score = 0.42185811400653056<br>

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run6_1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run6_c.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run6_2.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run6_graph.PNG) <br>

### Run 7
Testing upper limits of eta - was not expecting the highest score yet. Graph has no overlap until topic 5. It seems that lots of smoothing causes much overlap after a certain threshold of topics. <br>
num_topics = 7, passes = 12, eta = .99 <br>
coherence score = 0.451521231635426<br>

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run7_1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run7_c.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run7_2.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run7_graph.PNG) <br>

### Run 8
I attempted to get my highest coherence score yet in this run, but I did not succeed. After the previous runs, I figured ramping up the eta and passes while keeping the number of topics fairly normal would yield a high score. It was higher than a few of the runs but was not the highest. Graph was interesting - looked like a mix of the previous attempts, with some overlapping before and after topic 6, but mostly after. <br>
num_topics = 10, passes = 30, eta = .8 <br>
coherence score = 0.4330266921798267<br>

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run8_1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run8_c.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run8_2.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run8_graph.PNG) <br>

### Run 9
Run 9 is an attempt to stabilize the values in order to bring a possibly higher score. I passed the highest eta again with slightly less passes and topics than the last run. Mild success, as the score was slightly higher than the last. The graph was similar to the 8th run except it was flipped across the Y-axis. <br>
num_topics = 8, passes = 20, eta = .99 <br>
coherence score = 0.4431837036502787<br>

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run9_1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run9_c.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run9_2.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run9_graph.PNG) <br>

### Run 10
I used my last run to try to get the lowest score possible without using unnecessarily low values. This score was pretty low but not the lowest yet - I still consider the run a success compared to my hypothesis. The graph showed the topics with no overlapping and being very polarized in almost completely separate corners mainly due to the low number of passes. <br>
num_topics = 4, passes = 3, eta = .5 <br>
coherence score = 0.3535554275737944<br>

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run10_1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run10_c.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run10_2.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%206/Screenshots/run10_graph.PNG) <br>

## Result
The highest coherence score was Run 7 (0.451521231635426). <br>
This was the run where I tested a higher bound for the eta (num_topics = 7, passes = 12, eta = .99). <br><br>
The lowest coherence score was Run 3 (0.3177610244646522). <br>
In this run, I tested a very low value for passes, and expected this low score (num_topics = 7, passes = 3, eta = .5). <br><br>
In my opinion, it seems that the best value for num_topics is 7. Generally, when its higher than 7, the topics begin to overlap and cover ground that has already begin covered, and when its lower than 7, not as many useful analyzations are made on the data. <br>
For passes, I would say that the best value is high, but not too high, like 20. A high number for passes yields accurate and useful results, but if its too high it starts wasting time and does not have much left to offer for the results. A low number of passes, such as something less than 10, will almost surely yield a low coherence score. <br>
Lastly, when it comes to the eta value, an average value around .5 is the most useful, but a higher value towards .99 can provide good results as well. A higher value will often provide better coherence, whereas a value lower than .5 does not alter the results very much and could possibly lower the score. <br>
It is with these values mentioned above (num_topics = 7, passes = 20, eta = .5) where you will get a result similar to Run 6, which involves a decent coherence score with a graph that contains little to no overlap and has decent-sized, spread-out results for the topic bubbles.

***

## Challenges
This ICP was not too challenging - it was straightforward and the main goal was to understand LDA in Python. It was only slightly challenging to figure out what values to put in each run, but I figured it out as I went along and built off previous runs.
***

## Screenshots

I did not insert screenshots of any other code segments because it was not altered from the source code.

## Links
[ICP 6 - YouTube](https://youtu.be/DiS-twMHGOQ)

