# TCCM Core Model Elements

## Primitive Data Types
The TCCM **uses** the following data types:
* **DateAndTime** - Represents an "Instant" as defined in the [OWL Time Specification](http://www.w3.org/TR/owl-time).  
Implementations must support `second`, `minute`, `hour`, `day`, `month` and `year` and be able to represent and
compare instances represented in any of these units.  As `DateAndTime` only provides a partial ordering, it can
never be used as in index, unique identifier or to provide a full ordering.  `DateAndTime` syntax must conform to the
dateTime lexical space as defined the [XML Schema dateTime specification](https://www.w3.org/TR/xmlschema11-2/#dateTime).

    * RDF Data Type:  http://www.w3.org/2001/XMLSchema#dateTime
    
* **LocalIdentifier** - an identifier that uniquely references a class, individual, property or other resource within the
context of a specific TCCM service implementation.  `LocalIdentifier` syntax must conform to `isegment-nz` as defined
in the [IRI](https://www.ietf.org/rfc/rfc3987.txt) specification.

    * RDF Data Type: http://www.w3.org/2001/XMLSchema#string
    
* **NamespaceIdentifier** - An identifier that uniquely references the scoping namespace of an Entity with the context
of a TCCM service implementation.  `NamespaceIdentifier` must conform to [NT-NCName](https://www.w3.org/TR/1999/REC-xml-names-19990114/#NT-NCName)

    * RDF Data Type: http://www.w3.org/2001/XMLSchema#string
    
* **URI** - A Universal Resource Identifier (URI) as defined in [IETF RFC 3986](http://www.ietf.org/rfc/rfc3986.tx). Implementations
are encouraged to consider implementating this using the internationalized (IRI) version of this as defined in[IETF RFC 3987](http://www.ietf.org/rfc/rfc3987.txt)

    * RDF Data Type: http://www.w3.org/2001/XMLSchema#anyURI if in the role of RDF Literal, otherwise not applicable.
    
## Compound Data Types


### OpaqueData


### EntityDescription

