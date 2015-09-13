This page details different representations for IRIs, literals, triples, quads, and the likes.
Its purpose is to understand each proposal and their pros and cons.

## RDF Interfaces
[Source](http://www.w3.org/TR/rdf-interfaces/)

_TODO: explain and add pro/cons_

### Ideas

### Example

### Explanation

### Pros/Cons

#### Pros

#### Cons

## Plain object and string
[Source](https://github.com/RubenVerborgh/N3.js#triple-representation)

### Ideas
- avoid objects for IRIs and literals
- avoid classes/prototypes for triples/quads
- each IRI/literal has exactly one internal representation

### Example
```js
var triple = {
  subject: 'http://example.org/cartoons#Tom',
  predicate: 'http://xmlns.com/foaf/0.1/givenName',
  object: '"Tom"@en',
  graph: 'http://example.org/cartoons#TomAndJerry'
};
```

### Explanation

construct  | expressed as | JavaScript example
------------- | ------------- | ------------
**IRI**  | plain JavaScript string | `'http://example.org/cartoons#Tom'`
**literal** | string surrounded by `""` | `'"Tom"'`
**literal with language** | string surrounded by `""`, and `'@'` in between | `'"Tom"@en'`
**literal with datatype** | string surrounded by `""`, and `' ^^'` in between | `'"1"^^http://www.w3.org/2001/XMLSchema#integer'`
**triple** | plain JavaScript object with `subject`, `predicate`, `object` keys | _(see above)_
**quad** | plain JavaScript object with `subject`, `predicate`, `object`, `graph` keys | _(see above)_

Note in particular that _no_ escaping is applied for literals.
So the English literal `a"c` is represented internally as `'"a"c"@en'`.

### Pros/Cons

#### Pros

#### Cons

_TODO: add pro/cons_