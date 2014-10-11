Grobid NER identifies named-entities and classifies them in 26 classes, as compared to the 4-classes or 7-classes model of most of the existing NER open source tools (usually using the Reuters/CoNLL 2003 annotated corpus, or the MUC annotated corpus). 

In addition the entities are often enriched with WordNet sense annotations to help further disambiguation and resolution of the entity. Grobid NER has been developed for the purposed of disambiguating and resolving entities against knowledge bases such as Wikipedia and FreeBase. Sense information can help to disambiguate the entity, because they refine based on contextual clues the entity class.

## Named entity classes

The following table describes the 26 named entity classes produced by the model. 

| Class name |  Description | Examples | 
| ------------ | ----------- | ---------- | ------ |
| PERSON | first, middle, last names and aliases of people and fictional characters | John Smith | 
| PERSON_TYPE | person type or role classified according to group membership |  |
| TITLE | personal title or honorific |  |
| LOCATION | physical location |  |
| ORGANISATION | organized group of people |  | 
| EVENT | event |  |
| ARTIFACT | human-made object |  |
| ACRONYM | acronym |  |
| BUSINESS | company / commercial organisation |  |
| INSTITUTION | organization of people and a location or structure that share the same name |  |
| MEASURE | numerical amount including an optional unit of measure |  |
| PERIOD | date, historical era or other time period |  |
| NATIONAL | relating to a location |  |		
| WEBSITE | website URL |  |
| ANIMAL | individual name of an animal |  |
| CREATION | artistic creation, such as song, movie, etc. |  |
| IDENTIFIER | systematized identifier such as phone number, email address, ISBN |  |
| AWARD | award for art, science, sport, etc. |  |					
| MEDIA | media organization or publication |  |	
| SUBSTANCE | natural substance |  |	
| PLANT | name of a plant |  |					
| SPORT_TEAM | sport group or organisation |  |							
| INSTALLATION | structure built by humans |  |		
| CONCEPT | abstract concept not included in another class |  |	
| CONCEPTUAL | entity relating to a concept |  |
| UNKNOWN | entity not belonging to any previous classes|  |						
					
## Conventions

For the class assignation to entities, Grobid NER follows the longest match convention. 

				

## Sense information

When possible, senses information are also assigned to entities in the form of one or several WordNet synsets. 
