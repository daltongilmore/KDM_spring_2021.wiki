## ICP Description
The first In Class Programming assignment 1 utilizes Google Colab, Google Drive, and python/Pandas to perform 3 data analysis tasks on data that consists of a few sentences about Text Analytics. The purpose of this assignment is to further our understanding of data analysis and its benefits as well as to set up our personal GitHub repositories for the class.

## Learning Achievements
For our first ICP, I gained a much deeper understanding of data analysis and a few methods of employing it. Looking at a text for trends or transforming it to see it in a different light can be extremely helpful for learning just exactly what some data means or implies, or if there are any relations that can be drawn within the data or from the data to a totally different source.  I learned a few different methods of data analysis and word processing that I was not very familiar with previously, and I am excited to learn more about interpreting text and data in order to uncover underlying information. 

***

## Task 1: Remove Stop Words
### Description
For task 1, I decided to remove all stop words from the text. This was done by taking the words in the text, comparing each word to NLTK's list of stop words, and removing the word if it's on the list. I then printed the original list of words from the text alongside the new list that had stop words removed. 
### Takeaway
When analyzing data for topics, trends, keywords, etc., stop words only serve as noise. Grammatically speaking, stop words are necessary, but when looking for meaning within a sentence, stop words contribute nothing. Removing stop words from a given text elicits important topics and keywords and is thus a great way to derive meaning and relevance from the most important words. 

## Task 2: Apply Part-of-Speech Tagging
### Description
For task 2, I applied POS tagging to the data in order to identify which grammatical group each word belongs to. After breaking the text into words, I used a command to tag each word with its associated group.
### Takeaway
POS tagging is used to designate a word's part of speech, tense, and other grammatical areas. This can be useful in many ways outside of what was done in this assignment, such as lemmatizing, but its main purpose is to elicit relations between words in order to further analyze data, which can also lead to a more statistical view of the data by recording the occurrences of different parts of speech. The grammatical patterns that can be found through POS tagging help to further analyze the data as well.

## Task 3: Use Stemming
### Description
For task 3, I used stemming to normalize the words in the text. I took the list of words derived from the data, applied stemming to each word in the list, and displayed the new list of stemmed words alongside the original list.
### Takeaway
Stemming reduces words to their root and removes affixes that aren't relative to the core meaning of the word. Removing unnecessary letters from a word is parallel with removing unnecessary words (such as stop words) from a sentence, as extra letters are noise that are not relevant to the root word and its definition. This normalization of data is different from simply removing words - in fact, it is a step further. By taking the core of each word, one can draw conclusions between words that may have similar or different cores. When suffixes, prefixes, and other additions are attached to words, it becomes different in appearance while retaining the same core meaning. It is through stemming that variations of words can return to their original form and thus create groups that all point back to a single piece of data, which is essential for information retrieval, such as Google.

***

## Challenges
The first challenge that I faced was being reintroduced to Python, which I have not touched since freshman year. However, as I suspected, I picked the language up very quickly with the help of research and some example code from the source of this assignment. It was also a challenge to creatively analyze the code while being unfamiliar with NLTK terms and functions, but again, examples and research solved this problem easily, and in the end I was able to match my ideas for analyzation with my newfound coding knowledge and learned more than I expected overall.

***

## Screenshots
### GitHub Repository:
![GitHub Repository Screenshot](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%201/Screenshots/github.png)

### Initial code:
![Initial Code](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%201/Screenshots/icp1%20setup.png)

### Task 1 code + execution:
![Task 1](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%201/Screenshots/icp1%20task1.png)

### Task 2 code + execution:
![Task 2](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%201/Screenshots/icp1%20task2.png)

### Task 3 code + execution:
![Task 3](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%201/Screenshots/icp1%20task3.png)

***

## Links
[ICP 1 - YouTube](https://youtu.be/r6hf_8Z45xo)

