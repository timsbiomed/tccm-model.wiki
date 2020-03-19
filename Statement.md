# TCCM Statements
TCCM Statements form the conceptual "atoms" of a [TCCM Named Graph](NamedGraph.md). A _statement_ falls in the grey area 
between the information that can be represented as a typed RDF Literal on one end and  complex data structures 
that represent collections of decomposable assertions.  In the scientific domain, a good example would be the value
of a scientific measurement, which, to have any meaning requires, at bare minimum, a number and a unit of measure.  Neither
the value nor the units can stand alone, meaning that, one way or another a statement must consist of both parts.

While the boundary between atomic statements and "compound expressions" is always going to be a tad fuzzy, one rule of 
thumb is that, like its physical counterpart, one cannot remove any of the elements of an atom without altering the 
meaning of the statement as a whole.  