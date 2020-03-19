# Entity Description

An _EntityDescription_ is a set of assertions about an  _Entiy_, defined in the [Entity Declarations and Typing](https://www.w3.org/TR/owl2-syntax/#Entity_Declarations_and_Typing)
section of the [W3C OWL 2 Structural Specification and Functional-Style Syntax (Second Edition)](https://www.w3.org/TR/owl2-syntax/).
Broadly speaking, the  "entity" target of the TCCM closely parallels what one might find in a general or specialized
dictionary. 

Entity descriptions are intended to be akin to the sort of definitions one would find in a dictionary or
 a textbook, the place where one goes to find out what _a particular community_ has agreed on for the meaning of a
 particular word, such as "infection", "appendicitis", "mitochondrion", etc.  Classification systems sort of fit
 under this rubric, although complex rule systems ("also code as" and "excluding patients with ...") are not within its
 scope.  Individuals fit under the rubric of "Entity" to the extent that the description identifies or categorizes the
 entity.  The fact that "Texas" is a "State" as defined by a given dictionary belongs in the TCCM.  The population of
 Texas, when it entered the union, the name of its governor is are out of scope.  
 
 The EntityDescription model is not well suited to serve as a general database and we would not anticipate that trying
 to manage the inventory of a shoe store or maintain a database of drug packaging and doses (!) will fit very well.

The _EntityDescription_ resource carries the "non-semantic" (as defined by [OWL 2.0]((https://www.w3.org/TR/owl2-syntax/)))
aspects of a definition, including:
* Unique identifers that reference the entity within a given context
* The names by which the entity may be referenced in given languages and contexts
* (Textual) definitions and descriptions of the entity along with their derivation
* Examples, usage notes, comments, pictures and other items that serve to clarify the intended meaning of the target entity

Anything that fits the defnition of the [OWL 2.0 AnnotationProperty](https://www.w3.org/TR/owl2-syntax/#Annotation_Properties)
could theoretically be included under the _EntityDescription_ rubric.  That said, the TCCM (by definition) only includes the
widely used (common) elements.

## Description sources
Many terminology models show code systems, or their equivalent, as "owning" entity descriptions (concepts).  While this
approach works in single source, highly controlled systems, it makes less sense in the context of the Semantic Web, where
it is possible for an ontology to _add_ (but not replace or delete) labels, definitions or other attributes to elements
that occur in other spaces.

## Model Components

### Designations
The TCCM Designation


## Notes about CTS2 EntityDescription
The [CTS2 EntityDescription specification](https://www.omg.org/cgi-bin/doc?formal/15-04-06.pdf) is a superset of its
TCCM counterpart.  The following components are not represented in the TCCM equivalent:
* **entityDescriptionType** - _AnonymousEntityDescription_ exists to cover an edge-case in the OWL specification, the 
[Anonymous Individual](https://www.w3.org/TR/owl2-syntax/#Anonymous_Individuals).  It is treated as out of scope in the
TCCM
* **describingCodeSystemVersion** and **codeSystemRole** -- the TCCM uses the parallel provenance model to identify
where the elements in entitydescriptions came from, so these do not appear in the TCCM
* **sourceStatements** -- the model transformation mechanism is not a part of the TCCM model.  