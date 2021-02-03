## ICP Description
The purpose of ICP 2 is to develop our knowledge and personal understanding of NLP through more data analysis tasks. These 5 tasks were part-of-speech tagging, named entity recognizer, coreference resolution, lemmatization, and parsing. We were not allowed to use the CoreNLP API for these tasks, and had to use the python libraries instead.

## Learning Achievements
For our second ICP, I gained a better understanding of NLP and methods of employing it in Python. I also gained experience with libraries I had not heard of before such as spaCy. I specifically learned how coreference resolution can point out relationships between pronouns and entities in a sentence and how named entity recognizer can elicit some useful entities within a text. I realized that there are multiple ways of employing NLP methods in python, as calling an API is not always needed, but can still be useful and sometimes less work and code. Overall, I broadened my knowledge of these various analytical tasks and deepened my understanding of how combing through text for relationships and other tags can help one understand the text better.

***

## Task 1: Part-of-Speech Tagger
### Description
For task 1, POS tagging was applied to the data in order to identify which grammatical group each word belongs to. After breaking the text into words, I used a command to tag each word with its associated group.
### Takeaway
POS tagging is used to designate a word's part of speech, tense, and other grammatical areas. This can be useful in many ways outside of what was done in this assignment, such as lemmatizing, but its main purpose is to elicit relations between words in order to further analyze data, which can also lead to a more statistical view of the data by recording the occurrences of different parts of speech. In ICP 2, I found another way to use POS tagging, which resulted in a list that was one row instead of putting the tuples into a column. This is one of the many examples where I learned how there are often many different ways to do something - in which some ways can be used differently than others for different situations.

## Task 2: Named Entity Recognizer (NER)
### Description
The second task involved recognizing named entities within the text by using POS tagging as well as chunking beforehand.
### Takeaway
NER is important because it can help one to identify the key elements of a text, like names, values, and any other proper nouns. These key elements are important information for identifying the properties of the text like its origin, relevance, time period, who is all involved, etc. I was surprised that it did not recognize the name Xi Jinping, so one thing I took away from this task was that machines will not always sort through and organize every single thing for you. Algorithms and libraries make mistakes because humans programmed them - while it is not a bad thing to trust these machinal outputs, it is still important to not expect perfect results every time, because that sort of thinking could certainly ruin an analysis sooner or later.

## Task 3: Co-reference Resolution
### Description
For this task, I used spaCy to recognize clusters and employ co-reference resolution. The result was 2 clusters, with subjects Xi Jinping and China. I also replaced the pronouns with the respective subject.
### Takeaway
Coreference resolution can be important for many NLP tasks with an emphasis on understanding natural language. Knowing what pronouns refer to what entity is an important aspect for analyzing data in the sense of things like information extraction, answering questions based on the data, and so on - thus also being a key feature for automation (AI). The fact that a basic task can be extended to such higher lengths made me realize that these core components of language processing are arguably the most important features of understanding and analyzing texts, because once you know the basics you can often take them a lot further with more advanced tasks and analyses.

## Task 4: Lemmatization
### Description
For lemmatization, I used a function that mapped words with their respective part of speech. This function was used in sync with the WordNetLemmatizer in order the iterate through the text and correctly lemmatize each word based on its part of speech.
### Takeaway
This was the most difficult task, because of the natural obstacles that came with the lemmatize functions. Since each word was naturally assumed to be a noun if it was not specified, each word had to be mapped with its part of speech in order to correctly lemmatize the entire sentence at once without doing it manually. This taught me that even though these libraries are useful, they will not always simply hand you the answer. There are plenty of natural obstacles within existing code and libraries, and not everything will be presented to you on a silver platter. It takes problem solving skills to work around these things and figure out the most efficient way to analyze data without manually doing things - you will never be able to apply your code to any given input if you do things manually, which is what coding is all about: being able to apply your program to any input. Versatility is certainly key.

## Task 5: Parsing 
### Description
SpaCy was used once more for this task - once spaCy and Benepar were loaded, a parse_string function was used to parse the text efficiently using constituency parsing.
### Takeaway
There are many different ways you can parse something - grammatically, there is constituency parsing, depending parsing, and more. These different methods reveal different features about a text; constituency parsing in particular creates a tree that represents the structure of the syntax of the text. Grammatical analysis is important for any text, especially in the realm of processing information. To pick through a text and see how it was formed, one must look at the grammar involved and how its syntax forms to create the final output. Seeing information in these trees can elicit a lot of basic information about the text that might not have been as obvious as before.

***

## Challenges
The hardest part about these tasks was dealing with version control in order to get some functions working. It is only natural for libraries and databases to change over time, and keeping up with them in the programming world can definitely be troublesome. Luckily, these changes can be recognized and dealt with accordingly with only a little bit of research, whether the result is changing your code or changing your version. This ICP did not have too many difficulties and was a good transition from the first one.

***

## Screenshots
### GitHub Repository:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%202/Screenshots/github.PNG)

### Initial code:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%202/Screenshots/setup1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%202/Screenshots/setup2.PNG)

### Task 1 code + execution:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%202/Screenshots/task1.PNG)

### Task 2 code + execution:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%202/Screenshots/task2.PNG)

### Task 3 code + execution:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%202/Screenshots/task3.PNG)

### Task 4 code + execution:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%202/Screenshots/task4.PNG)

### Task 5 code + execution:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%202/Screenshots/task5.PNG)

***

## Links
[ICP 2 - YouTube](https://youtu.be/E2tQtLMb9Bg)

