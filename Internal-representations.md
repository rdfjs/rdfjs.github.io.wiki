This page details different representations for IRIs, literals, triples, quads, and the likes.
Its purpose is to understand each proposal and their pros and cons.

# RDF Interfaces
[Source](http://www.w3.org/TR/rdf-interfaces/)

_TODO: explain and add pro/cons_

# Plain object and string
[Source](https://github.com/RubenVerborgh/N3.js#triple-representation)

**Ideas**
- avoid objects for IRIs and literals
- avoid classes/prototypes for triples/quads
- each IRI/literal has exactly one internal representation

**Example**
```js
var triple = {
  subject: 'http://example.org/cartoons#Tom',
  predicate: 'http://xmlns.com/foaf/0.1/givenName',
  object: '"Tom"@en',
  graph: 'http://example.org/cartoons#TomAndJerry'
};
```

_TODO: explain and add pro/cons_