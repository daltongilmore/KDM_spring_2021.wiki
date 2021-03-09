# ICP Description
For ICP 7, we utilized Protégé to create an OWL ontology. Through the tutorial in the slides given to us, we made this ontology to create a family with classes such as Gender, Ethnicity, and Person as well as further subclasses. We represented relationships and family dynamics through Protégé's functions and then reported the entities, predicates, and triplets that are present in the ontology. Finally, we represented our ontology visually by uploading it to WebVOWL.<br>
Protégé is a free, open-source  platform to construct domain models and knowledge-based  applications  with  ontologies. Ontologies  range from taxonomies, classifications,  database schemas to fully axiomatized theories. Ontologies  are now central  to many applications  such  as scientific knowledge  portals, information management  and integration systems,  electronic  commerce and web services.
# Learning Achievements
I developed a decent understanding of Protégé's IDE and functions, WebVOWL's utility when it comes to ontologies, and the semantic web. I was able to see how these three things can come together when building an ontology and how to create an efficient way of connecting entities and concepts and showing their relationships and properties. An ontology is a fantastic way of creating this, and the family ontology was a good example to show how these dynamics can be made and represented through this technology. Overall, I learned that Protégé and WebVOWL are excellent for organizing certain information about entities and their relations and properties, as well as how the semantic web can interpret data from the internet.
# Task 1: Create Ontology Using Protégé
For this task we used protégé to build a local OWL ontology representing a family while following a tutorial. 
## Report the Entities
- Ethnicity
- Gender
- Person
- Daughter
- Father
- Mother
- Offspring
- Parent
- Son
## Report the Predicates
- hasChild
- hasGender
- hasParent
- hasSibling
- fullName
## Report the Triplets
- (Mary, hasGender, Female)
- (Mary, fullName, "Mary Jost")
- (Dalton, hasGender, Male)
- (Dalton, fullName, "Dalton Gilmore")
## Steps
### 1. Build new OWL ontology project
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/1setup.PNG) <br>
### 2. Create Classes and Subclasses
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/2classes.PNG) <br>
### 3. Create genders for male and female as Individuals
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/3genders.PNG) <br>
### 4. Create object properties
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/4objproperties1.PNG) <br>
### 5. Create domain and range for hasGender
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/5gender_dr.PNG) <br>
### 6. Create inverse properties by making hasChild and hasParent inverse to each other
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/6inv1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/6inv2.PNG) <br>
### 7. Create data property "fullName" with domain "Person" and range "string"
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/7dataprop.PNG) <br>
### 8. Add appropriate characteristics for object properties
- hasSibling is symmetric because if a person has a sibling then they are also the sibling of the other person, and is irreflexive because a person cannot be their own sibling <br><br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/8characteristic1.PNG) <br><br>
- hasChild is asymmetric because if a person has a child then that child does not have the same relationship with the person, and is irreflexive because a person cannot be their own child <br><br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/8characteristic2.PNG) <br><br>
- hasGender is functional because each person can only be one gender <br><br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/8characteristic3.PNG) <br><br>
- hasParent is asymmetric because if a person has a parent then that parent does not have the same relationship with the person, and is irreflexive because a person cannot be their own parent <br><br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/8characteristic4.PNG) <br>
### 9. Create object property restrictions by setting the cardinality of hasGender to 1 Gender for every Person
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/9restriction.PNG) <br>
### 10. Make family ontology complex by making classes Gender, Ethnicity, and Person disjoint from one another
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/10disjoint.PNG) <br>
### 11. Continue to make the family ontology complex by using the class expression editor to make certain classes equivalent to one another with certain properties
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/11equiv1.PNG) <br><br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/11equiv2.PNG) <br><br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/11equiv3.PNG) <br><br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/11equiv4.PNG) <br><br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/11equiv5.PNG) <br><br>
### 12. Create a new individual "Mary" as a female and having fullName = "Mary Jost" (I also created a second individual using my own name and gender)
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/12indiv1.PNG) <br><br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/12indiv2.PNG) <br>
### 13. Use SPARQL Query to query the ontology and list the subclasses
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/13sparql.PNG) <br>
### 14. Use SPARQL Query to list all entities that have the gender of female and then all entities that have the gender of male
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/14sparql1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/14sparql2.PNG) <br>

***

# Task 2: Display Ontology Using VOWL
We then used WebVOWL to visualize our ontology. <br><br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/vowl1.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/vowl2.PNG) <br>
![](https://github.com/daltongilmore/KDM_spring_2021/blob/master/ICP%207/Screenshots/vowl3.PNG) <br>

***

# Challenges
This ICP was not particularly challenging. It was enjoyable to learn about Protégé and the semantic web through the tutorial.
***


# Links
[ICP 7 - YouTube](https://youtu.be/xAv-nwV9NJM)

