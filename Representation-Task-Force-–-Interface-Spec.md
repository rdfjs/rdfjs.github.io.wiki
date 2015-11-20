**Status:** This document is a _draft_.<br>
**Purpose:** This document proposes a uniform interface to represent RDF data in low-level JavaScript libraries.

## Design elements and principles
- We define interfaces to represent **triples**, **quads**, **IRIs**, **blank nodes**, and **literals**.
- Instances of the interfaces created with different libraries should be interoperable.
- Interfaces do _not_ specify how instances are stored in memory.
- Interfaces mandate specific pre-defined methods such as `.equals()`.
- Given the necessity of methods, plain objects (JSON) cannot be used.
- Factory functions (e.g., `triple()`) or methods (e.g., `store.createTriple()`) create instances.
  - Should allow "upgrading" a plain object into a fully functional triple

## IRIs, blank nodes, literals
- Must have a `.value` property
  - for IRIs, returns the IRI as a string
  - for blank nodes, returns the blank node name as a string (example: `_:blank3`)
  - for literals, returns the text value, unescaped, without language or type (example: `Brad Pitt`)
- Must have an `.equals` method
  - returns true if and only if the argument is a) of the same type b) has the same contents (value and, if applicable, type or language)

## Triples and quads
- Must have `.subject`, `.predicate`, `.object` properties. Quads also have `.graph` (`undefined` for triples).
- Must have an `.equals` method
  - returns true if and only if the argument is a) of the same type b) has all components equal
- All properties are IRIs, except for `.object`.
- TODO: what about variables / triple (quad) patterns?