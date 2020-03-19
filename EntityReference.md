# EntityReference

`EntityReference` is the core building block of everything TCCM.

## The notion of "Entity" in the TCCM world
While TCCM borders on the domain of philosophy, our goal is to avoid philosophical assertions as much as possible.  The
TCCM focus is on _descriptions_, not on what is being described.  This is our primary motivation for using the term, 
"Entity Description" -- "Entity" because it a) it has a low level of semantic baggage when it comes to implications about
category vs. individual, ideal vs. idea, meaning, etc. and b) we didn't choose the word "entity" -- we let the OWL people
do it for us.

We do, however, still have to address the underlying issue of identity. When we say, "Every _entity_ must be referenced
by a globally unique identifier that refers to only that entity", unless we have some way of differentiating the referenced
entities, we have no testable way of proving that this is so.

The TCCM model has chosen to punt on this question.  Instead of having naked "entities" that everyone gathers around
and collectively describes, we define entity as:

    "The intended reference of identifier **I** according to organization **O**."
    
This is more or less the same decision that most terminology service and modelers have chosen.  The HL7 community uses
the notion of "containment", where every entity description (ne. "concept") is contained in a single code system.  This is
represented by a solid diamond in UML models and as strict containment relationships in the FHIR model, where there _is_ no 
stand-alone FHIR resource that represents what we are call an "entity description".  In the HL7 model(s), the `code system`
identifier serves as a proxy for organization, **O** and the `code` for the identifier, **I**. See: [Coding](https://build.fhir.org/datatypes.html#Coding)
as an example. Other communities depend on implicit semantics in the URI's themselves, with the `prefix` part of the [curie](https://www.w3.org/TR/curie/)
standing as a proxy for **O** and the `reference`for **I**[1].

The problem with both of these approaches is that, while convenient, there is no reason that the same organization should 
manage _both_ the identifier _and_ the definition spaces.  https://sites.google.com/site/persistenturls/purls-in-the-wild
carries a whole list of current (and former) examples.

The TCCM model needs to encompass both of these spaces and, as a result, instead of attempting to embed semantics in URI's, which won't
work in the prefix commons space or CURIE's which won't work _outside_ the prefix commons space, we have chosen to explicate the
organization as a separate field.  Given the choice between using URI's and CURIE's, we've chosen URI's as the basic identifier.

The full 



## Philosophy
Every TCCM entity (class, category, individual) _must necessarily be_ identified by a globally unique URI.  Each URI must unambigously
refer to exactly one TCCM entity.  


    [1] Interestingly, the OBO community appears to treat the _curie_ as the canonnical identifier and the URI _prefix_ as the
    variable portion.  The [prefixcommons]() [biocontext registry](https://github.com/prefixcommons/biocontext/tree/master/registry)
    can transform the same CURIE into different URI's depending on the usage context.