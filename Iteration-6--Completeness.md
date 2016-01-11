**Objective.** Developing a component that takes an collaborativecontentXML file as input, analyses the text in <ContentHTML> tag, and produces an annotatedCollaborativeContentAnalysis file as output, with errors associated to the Completeness quality attribute.

**Behaviour.** 

* The system takes collaborativecontentXML and checks for the presence of text in all the required fields of the NL Content Template. The NL Content Template can be found in Par. 5.6 of Deliverable D4.2. NOTE: the deliverable distinguishes between Static and Collaborative Content. In this context, we will check the whole template, since we do not know if the required fields will be placed in the Static Wiki Page.

* **Fields with no content** = Empty
* **Number of Fields with content** = 0

* For each field F of the template, the system checks: (1) the presence of the "template item" text (e.g., Headline, Motivation. ecc.), and (2) the presence of content text.  

* If (1) && (2) == TRUE: 
Number of Fields with content = Number of Fields with content + 1
else: Number of Fields with content = Number of Fields with content, Fields with no content = Fields with no content + F

* The system outputs Quality Measure = Number of Fields with content/ Total Number of fields (18, in our case)

* For each F in Fields with no content, add recommendation in the form reported in Par. 5.6 of Deliverable D4.2.


