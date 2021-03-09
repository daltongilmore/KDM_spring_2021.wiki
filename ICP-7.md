# ICP Description

# Learning Achievements

# Task 1: Create Ontology Using Protégé
For this task we used protégé to build a local OWL Ontology representing a family while following a tutorial. 
## Report the Entities
## Report the Predicates
## Report the Triplets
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

***


# Links
[ICP 7 - YouTube]()

