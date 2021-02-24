## ICP Description
The purpose of ICP 4 is to strengthen our knowledge and experience of information retrieval through term frequency - inverse document frequency (TF-IDF). We were to find the top 10 most relevant terms across 5 public texts by calculating TF-IDF on each of the documents, and then continuing to do the same task after manipulating the data, such as lemmatizing it and applying n-grams and then finding the 10 most frequent terms. We also were to right a spark program that reads our dataset and find the Word2Vector similar words (i.e. words with higher cosine similarity) for the top 10 TF-IDF words corresponding to the previous tasks. 
## Learning Achievements
For the fourth ICP, I gained an even better understanding of Spark components and architecture. I became more familiar with analyzing data within a spreadsheet - this time using the very useful functions of employing TF and IDF. I realized how important the 'n' most frequent words within a text can be for data analysis, especially when the stop words are taken out. For example, even with stop words still in the text, one of my most frequent terms was "Trump." Thus, TF-IDF is also an efficient way to quickly recognize important entities within a text. Finding frequent as well as similar words within a text is one of the most useful ways possible to analyze data because it gives you an idea of the most mentioned ideas in the text.
## Task 1: Top 10 TF-IDF Words for the Input
### Description
For task 1, I performed three analyses on my 5 sets of data: I found the top 10 TF-IDF words for the documents, then did the same after the text had been lemmatized and then had n-grams applied. The main functions I used for this were TFidfVectorizer, WordNetLemmatizer, and a custom n-gram function. These 3 methods formed the basis of my code and allowed me to efficiently calculate the 10 most frequent words for each scenario.
### Takeaway
It was through this task that I learned how useful applying TF-IDF to a given text can be - it gives you a way to associate each word in a document with a value that shows how relevant the word is within the document, and then documents can be cross-examined by looking for similar vectors between them through a further developed algorithm. When it comes to data analysis, finding the most frequent terms in a text is one of the most useful ways to get an idea about what the text is about and how it relates to other texts. Another thing I learned on the side was how important it is to remove stopwords before doing any type of data analysis. For example, most of my top 10 words were stop words - that is something that can easily skew data and give off an analysis that is not very useful. Finding the most frequent words after lemmatization is applied can be even more useful - it allows for better cross-comparison between documents due to there being more similar TF-IDF scores to compare since the words are reduced to a common base form.

## Task 2: Word2Vec Analysis
### Description
For the second task, we were to find the W2V similar words for our top 10 TF-IDF words - this was done by collecting the data and using the TF-IDF scores to compare the scores of words around each word and drawing relations between these groups.
### Takeaway
I learned that Word2vec is a useful grouping function that groups the vectors of similar words together in "vectorspace" and essentially detects similarities using mathematical values. W2V creates these vectors that are basically numerical versions of word features (features such as the context of a word). This is important because it can find the importance of a word by analyzing the word's neighboring words and creating context for each and every word. Context is one of the most important assets of data analysis because everyone knows that something taken out of context can create a new meaning that diverges from its original purpose, and finding the meaning of data is important to not get wrong.

***

## Challenges
The hardest part of this ICP was figuring out how to extract the top 10 words after creating the TF-IDF values for each document. I worked for hours on finding new and different methods to achieve this until I found something that managed to do the trick. This ICP was especially hard, but I mainly learned that python is more than looking up how to do something - as are all programming languages. The importance of learning a programming language lies within being proficient at it, rather than being proficient at googling code examples for your situation. I plan to double down on my python language because I want to do very well in this class so that it can build a foundation for me that I can take to the real (business) world.
***

## Screenshots

### Initial code:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%205/Screenshots/setup1.PNG)

### Task 1 code + execution:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%205/Screenshots/task1a.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%205/Screenshots/task1b.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%205/Screenshots/task1c.PNG)

### Task 2 code + execution:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%205/Screenshots/task2setup.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%205/Screenshots/task2a.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%205/Screenshots/task2b_1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%205/Screenshots/task2b_2.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%205/Screenshots/task2c.PNG)
***

## Links
[ICP 5 - YouTube](https://youtu.be/T-tf5_yKUMY)

