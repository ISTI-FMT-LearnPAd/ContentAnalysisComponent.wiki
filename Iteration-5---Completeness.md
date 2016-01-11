**Objective.** Developing a component that takes an collaborativecontentXML file as input, and produces an annotatedCollaborativeContentAnalysis file as output, with errors associated to the Simplicity quality attribute.

**Behaviour.** 

* The system takes collaborativecontentXML and checks for the presence of text in all the required fields of the NL Content Template. The NL Content Template can be found in Par. 5.6 of Deliverable D4.2. NOTE: the deliverable distinguishes between Static and Collaborative Content. In this context, we will check the whole template, since we do not know if the required fields will be placed in the Static Wiki Page.

* For each element of the template, the system checks: (1) the presence of the "template item" text (e.g., Headline, Motivation. ecc.), and (2) the presence of content text.  

* If (1) && (2) == TRUE: the element of the NL template Number of Fields with content = Number of Fields with content + 1
* else: Number of Fields with content = Number of Fields with content