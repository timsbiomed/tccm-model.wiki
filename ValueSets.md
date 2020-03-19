# ValueSets

In the context of the TCCM model, a _value set_ represents collection of [EntityDescription]() identifiers (members).  Value sets
are comprised of the following components:

## Value Set Description
A description of the purpose and origin of a value set.  A _Value Set Description_ includes the names that can be used
to reference the value set, the reason it exists, how it was intended to be used, where it should not be used, who is
responsible for maintaining the set, how and when its definition is updated, the IP rules that apply to the value set, etc.

A value set description may include references to specific code systems or other value sets that are used in the 
construction of the value set _if these entities form part of the identity of the value set itself_.

A _Value Set Description_ does **not** contain rules to determine which identifiers are members of the set.

A _Value Set Description_ does **not** contain the identifiers that comprise the set itself.  

## Value Set Definition
A Value Set Definition defines the rules that, when applied, determine the members of the set.  Value Set Definitions must 
include one or more of the following:
1) A reference to a [CodeSystem]() or a [CodeSystemVersion]() accompanied by a set of inclusion and/or exclusion rules
2) A reference to another [ValueSet](), [ValueSetDefinition]() or [ValueSetBinding]()
3) The union, intersection or difference of elements 1) or 2) above


## ValueSetBinding
"Binding", in the context of value definitions, is the association of:
1) A specific [CodeSystemVersion]() with a VSD [CodeSystem]() reference
2) A specific [ValueSetDefinition]() with a VSD [ValueSet]() reference
3) The bindings that are specified in  [ValueSetBinding]() with the current definition.

A VSD is "fully bound" when all direct or indirect [CodeSystem]()s and [ValueSet]()s are associated with a corresponding
[CodeSystemVersion]() and [ValueSetDefinition]()s respectively.  A VSD must be fully bound before it can be resolved.
