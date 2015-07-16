**Objective.** Developing a component that takes an collaborativecontentXML file as input, and produces an annotatedCollaborativeContentAnalysis file as output, with errors associated to the Simplicity quality attribute - Juridical Jargon indicator. 

**Behaviour.**

* The application analyses the text in the collaborativecontentXML file, and performs Simplicity check for Juridical Jargon indicator. 

* For each defective part of the text, the application produces an annotation in the annotatedCollaborativeContentAnalysis file.

* The application computes the Quality Measure for Simplicity, as defined in http://wiki.learnpad.eu/LearnPAdWiki/bin/view/WP4/WP4%3A+List+of+defects+indicators+and+associated+examples and stores in the annotatedCollaborativeContentAnalysis file. 

**Implementation.**

* The application will be developed by taking a set of Juridical terms, and checking that the input text does not contain such terms. Whenever a juridical term is found in a sentence, such sentence is considered defective. Each defective term will be associated with a suggestion that tells "juridical jargon, use simpler terms".