## ICP Description
The purpose of ICP 3 is to develop our knowledge and understanding of information extraction. We became familiar with triplet extraction as well as 5 different semantic relationships achieved through WordNet. The purpose of this assignment was to use python libraries to achieve information extraction without utilizing coreNLP.

## Learning Achievements
For the third ICP, I gained a better understanding of information extraction and how to achieve it through multiple examples in python. For one, I learned how complicated triplet extraction can be without an API to retrieve information from. Without multiple functions, rulesets, and definitions, triplet extraction usually only provides a very basic 3-word output that will not always successfully analyze the data. Also, lexical relations such as hyponyms and hypernyms can give further insight as to what a word relates to, belongs to, or gives birth to. These relations are an essential basis for data analysis, especially in the area of information extraction.
***

## Task 1: IE - Triplet Extraction
### Description
For task 1, triplet extraction was performed on example sentences that I created. I used spaCy to elicit the dependencies and parts of speech for each word in the sentence - it was through this that a function could iterate through each word and its tags in order to create a object-subject-predicate grouping, thus achieving triplet extraction. The function also took into account whether the sentence was passive or not, as the criteria for dependency tags would change between these scenarios.
### Takeaway
Triplet extraction is important for highlighting structural information within a sentence, as it ties two entities to each other through a root verb/predicate. This relation encapsulates the meaning of a large majority of the sentence, with little left uncovered. POS tagging and Named Entities can find the subject(s) of a sentence, but triplet extraction elicits the major relation of the subject of the sentence with another object or entity. This achieves the extraction of the main concept of the sentence and who it relates with, and is an important step in the base construction of knowledge.

## Task 2: WordNet Tasks
### Description
The second task involved performing 5 lexical relations using the WordNet library: hyponym, hypernym, meronym, holonym, and entailment. I used the same approach for all of these tasks, which involved utilizing a function to retrieve all the relations of a synset. I then passed the synset of a word into the function to create a list for the output of the necessary relations of that word. Each lexical relation used a different function, but the only difference was the naming and the WordNet function (i.e. synset.hyponyms(), synset.part_meronyms(), etc.). Some of the functions returned many more results than the others, such as "fruit" having many more hyponyms than "orange" has hypernyms.
### Takeaway
These 5 similar tasks all provide different useful animation for a given word. Although they were all executed in the same fashion, the results show the difference in what one can achieve by using each relation. Fruit has many subparts, but orange does not have many groups in which it belongs - it is analyses like these that show the different uses of lexical relations and the different types of information that they can bring. Parent groups, subgroups, parts that make up a whole, a whole that has many parts, and implications or deductions - all of these have something different to say about a word or phrase, and can be used accordingly to extract information about specific parts of a text.

***

## Challenges
The hardest part of this ICP was achieving the triplet extraction - I am satisfied with my function, but I know it could give better results if it had access to an API, for example. A set of three words is the basis of a triplet, and the function therefore achieves its goal. However, some sentences might not yield the most helpful results if passed through my function, which is why it could use some additional information. Overall, this ICP was fairly easy and I especially soared through the second part (lexical WordNet relations) after overcoming the challenge of creating a function that used set union to create a list of as many relations to the word as possible.

***

## Screenshots
### GitHub Repository:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%203/Screenshots/github.PNG)

### Initial code:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%203/Screenshots/setup1.PNG)

### Task 1 code + execution:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%203/Screenshots/task1_1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%203/Screenshots/task1_2.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%203/Screenshots/task1_3.PNG)

### Task 2 code + execution:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%203/Screenshots/task2_1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%203/Screenshots/task2_2.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%203/Screenshots/task2_3.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%203/Screenshots/task2_4.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%203/Screenshots/task2_5.PNG)
***

## Links
[ICP 3 - YouTube](https://youtu.be/Rzt1teWQwRU)

