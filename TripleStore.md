# TCCM Named Graph Store (NGS)
The TCCM Named Graph Store is a collection of [TCCM Named Graphs](NamedGraph.md). TCCM NGS instances can comprised
of any combination of virtual and physical components.  TCCM NGS instances can be federated, with the federated "whole"
representing the union of the named graphs in each of the federated parts.

A TCCM NGS _instance_ is equivalent to a web server, with the set of named graphs it represents being equivalent to the
union of the set of web pages that are served by the instance itself and the set of web pages that the instance 
references.

A key difference between a TCCM NGS _instance_ and a web server is that the TCCM Named Graphs conform to the TCCM.
Conceptually, the TCCM can be viewed as the "HTML of the TC world".