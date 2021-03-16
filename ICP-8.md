## ICP Description
For this ICP, we revisited information extraction and combined it with our new knowledge of ontologies in Protege and WebVOWL. We took 3 example abstracts of articles and performed triplet extraction on them in Python, and then used those triplets to create our ontologies. We used the ontologies to list the unique predicates, subjects, and objects from the texts.

## Learning Achievements
I learned how to perform a combination of information extraction and ontology creation for this ICP. Combining these two things proved to be very useful for analyzing the text, as it took the triplet extraction a step further by creating an entire system of relationships and properties from the texts. Overall, I gained a better understanding of information extraction and how it can be used to further analyze the text by employing it in other programs and methods such as Protégé. 
***

## Part 1: Triplet Extraction
### Description
For task 1, triplet extraction was performed on example texts from articles. I used spaCy and textaCy to do this with help from ICP 3. Essentially, I loaded spacy, opened and read each text, used the "extract.subject_verb_object_triples" textaCy function to pull out the triplets, and printed them from a list.

### Takeaway
Triplet extraction is important for highlighting structural information within a sentence, as it ties two entities to each other through a root verb/predicate. This relation encapsulates the meaning of a large majority of the sentence, with little left uncovered. POS tagging and Named Entities can find the subject(s) of a sentence, but triplet extraction elicits the major relation of the subject of the sentence with another object or entity. This achieves the extraction of the main concept of the sentence and who it relates with, and is an important step in the base construction of knowledge.

### Triplets Extracted in Python
Text 1: <br>
(athletes, receive, payment)
(team, can score, field goal)
(field goal, scores, points)
(players, are called, center)
(players, are called, power forward)
(players, are called, small forward)
(player, are called, point guard)
(point guard, directs, action)
(FIBA Basketball World Cup, attracts, teams)
(Basketball World Cup, features, basketball teams)
<br>
Text 2: <br>
(he, earned, degrees)
(Obama, defeated, McCain)
(President Obama, took, office)
(he, faced, challenges)
(administration, implement, package)
(Republicans, won, control)
(president, spent, time)
(Obama, began, term)
(Republicans, won, Senate)
(Obama, left, presidency)
(He, announced, plans)
(daughter, finished, school)
(He, devoted, energy)
<br>
Text 3: <br>
(coronavirus disease, was declared, health emergency)
(COVID-19, garnered, research interest)
(We, searched, databases)
(findings, benefit, frontline health professionals)
(findings, benefit, policy makers)
(statement, encouraged, researchers)
(emphasis, facilitate, knowledge exchange)
(research community, will make, efforts)
(dissemination, will accomplish, goals)
(strategy, will improve, control strategies)

### Part 1 Code Screenshots
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/setup.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/txt1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/txt2.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/txt3.PNG)


## Part 2: Protégé Ontologies & VOWL Visualizations
### Description
For the second part of the assignment we took our triplets that we extracted in Python and created Protégé ontologies out of them. We then visualized the ontologies in VOWL. <br>

### Text 1

The first step was to create the objects and subjects as classes in Protégé accordingly. <br>
The next step was to create the object properties that relate the classes, AKA the predicates.<br>
The last step for this specific ontology was to create the types of positions as individuals under "Position."

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/p1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/p2.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/p3.PNG)<br><br>

VOWL Visualization:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/task1vowl1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/task1vowl2.PNG)
<br>

### Text 2

The first step was to again create the objects and subjects as classes in Protégé accordingly. <br>
The next step was to create the object properties that relate the classes, AKA the predicates.<br>
There was no need for individuals for this particular example.

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/p4.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/p5.PNG)<br><br>

VOWL Visualization:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/text2vowl1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/text2vowl2.PNG)
<br>

### Text 3

Create the objects and subjects as classes in Protégé accordingly. <br>
Then create the object properties that relate the classes, AKA the predicates.<br>
There was no need for individuals for this particular example either.

![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/p6.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/p7.PNG)<br><br>

VOWL Visualization:
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/text3vowl1.PNG)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%208/Screenshots/text3vowl2.PNG)
<br>

### Takeaway
The first text results in a simple ontology where you can see the organization of basketball players with their teams and positions and some of the actions they perform and relationships they have such as their payment and point-scoring system.<br>
The visualization of the second text shows the main subjects of the article being Obama and Republicans and elicits some important relationships and actions within them such as distributing packages and making change.<br>
You can see in the third example that the biggest topics are coronavirus, research, etc. This along with the predicates used for the relationships makes it obvious that this is a research article and elicits its main topics and points.

### Subjects, Objects, and Predicates
**Text 1** <br>
Unique Subjects: athlete, team, field goal, player, point guard, FIBA Basketball World Cup
<br>
Unique Predicates: receive, score, called, direct, attract, feature
<br>
Unique Objects: payment, field goal, points, center, power forward, small forward, point guard, action, team
<br>
**Text 2** <br>
Unique Subjects: Obama/President, administration, Rebublican, daughter
<br>
Unique Predicates: earn, defeat, take, face, implement, win, spend, begin, leave, announce, finish, devote
<br>
Unique Objects: degree, McCain, office, challenge, package, control, time, term, Senate, presidency, plans, school, energy
<br>
**Text 3** <br>
Unique Subjects: coronavirus/COVID-19, Author/we, findings, statement, emphasis, research community, dissemination, strategy
<br>
Unique Predicates: declare, garner, search, benefit, encourage, facilitate, make, accomplish, improve
<br>
Unique Objects: health emergency, research interest, database, frontline health professionals, policy makers, researchers, knowledge exchange, effort, goal, strategy

***

## Challenges
This ICP was not that challenging, as it was simply combining aspects of previous ICPs into one project.

***


## Links
[ICP 8 - YouTube](https://youtu.be/M0iK6xU6E-c)

