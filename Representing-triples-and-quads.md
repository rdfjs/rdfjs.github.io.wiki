This page details different representations for IRIs, literals, triples, quads, and the likes.
Its purpose is to understand each proposal and their pros and cons.

# Use cases

Detailed description and links to current implementations on [Use cases page](https://github.com/rdfjs/rdfjs.org/wiki/Representation-Task-Force-%E2%80%93-Use-cases)

use case | parsers | serializers | other libs | applications
------------- | ------------- | ------------- | ------------ | ------------
creating quads | ++ | 0 | + | +
consuming quads | 0 |++ | + | +
triple pattern search | 0 | 0 | ++ | +
RegEx search | 0 | 0 | + | +
full text search | 0 | 0 | + | +
graph traversing | 0 | 0 | + | +
creating quads with a high level API | 0 | 0 | + | ++
consuming quads with a high level API | 0 | 0 | + | ++

Requirements should be defined based on the evaluated uses cases.
Parsers, serializers and other libs will be implemented by advanced users.
Therefore the focus of simple APIs should be set on the requirements for applications.
The list of requirements should distinguish between features implemented in the core library and interfaces/hooks provided for other libraries.

# Requirements

- low level API
  - object/class definitions for nodes, triples, quads
  - constructor/factory to create nodes, triples and quads with setters and getters support
- internal representation can be different to the low level API

## RDF Interfaces
[Source](http://www.w3.org/TR/rdf-interfaces/)

### Ideas

- close mapping of the [RDF-Model](http://www.w3.org/TR/rdf11-concepts/) to class names and methods
- handles prefix mapping
- [Environment](http://www.w3.org/TR/rdf-interfaces/#rdf-environment-interfaces) class can be used to handle different scopes

### Example

```js
// create a triple
var triple = rdf.createTriple(
  rdf.createNamedNode('http://example.org/cartoons#Tom'),
  rdf.createNamedNode('http://xmlns.com/foaf/0.1/givenName'),
  rdf.createLiteral('Tom', 'en')
);
```

```js
var graph = rdf.createGraph();
graph.add(triple);
var store = rdf.createStore();
store.add('http://example.org/cartoons#TomAndJerry', graph);
```

Representation used internal by the [reference implementation](https://github.com/bergos/rdf-interfaces) without methods:
```js
var triple = {
  subject: {
    interfaceName: 'NamedNode'
    nominalValue: 'http://example.org/cartoons#Tom'
  },
  predicate: {
    interfaceName: 'NamedNode'
    nominalValue: 'http://xmlns.com/foaf/0.1/givenName'
  },
  object: {
    interfaceName: 'Literal'
    nominalValue: 'Tom'
    language: 'en'
    datatype: null
  }
};
```

### Explanation

- Triple SPO properties are: `.subject`, `.predicate`, `.object`
- Node type property is: `.interfaceName` [NamedNode|BlankNode|Literal]
- values are accessible via: `.toString`, `.valueOf`, `.toNT`, see the [spec](http://www.w3.org/TR/rdf-interfaces/#nodes) for further details
- quads are implemented as [RDF Datasets](http://www.w3.org/TR/rdf11-concepts/#section-dataset), called stores in the [RDF-Ext spec](http://bergos.github.io/rdf-ext-spec/#store)

### Pros/Cons

#### Pros

- readable class and method names
- Graph/Triple/Node parts are accessible in OO way
- `.equals` method to compare Nodes, Triples and (planed) Graphs
- well known JS methods to iterate, filter, test graphs

#### Cons

- heavier than plain JS objects
- requires complex nested function calls to create a triple from scratch
- quads are only implemented as [RDF Datasets](http://www.w3.org/TR/rdf11-concepts/#section-dataset)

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
  object: '"Tom"@en'
};
var quad = {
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
**blank node** | string starting with `_:`| `_:b3`
**triple** | plain JavaScript object with `subject`, `predicate`, `object` keys | _(see large example above)_
**quad** | plain JavaScript object with `subject`, `predicate`, `object`, `graph` keys | _(see large example above)_

Note in particular that _no_ escaping is applied for literals.
So the English literal `a"c` is represented internally as `'"a"c"@en'`.

Finding out if something is a literal is done based on the first character of the string.

### Pros/Cons

#### Pros
- Creating IRIs and triples is as easy as creating strings and objects.
- Shallow object hierarchy
  - easy to access triple components
  - fast creation
- No class/prototype needed for IRIs, literals, triples (so no library needed to make objects)
- IRIs and literals can be compared for equality with `===`
  - given that they are simple strings, we can thus also compare any IRI/literal with a string

#### Cons
- Literals have a special interpretation of JavaScript's regular strings
  - will not look familiar to anybody
- Requires [special methods](https://github.com/RubenVerborgh/N3.js#utility) to separate value, datatype, and language of literals
  - could be implemented as properties/methods on `String.prototype` though
     - …but extending native prototypes should probably not be a default

_TODO: add more pro/cons_

## Other

### jsonld.js

source: https://github.com/digitalbazaar/jsonld.js/issues/108#issuecomment-135452746

```js
{
  "@default": [{
    subject: {type: "IRI", value: "http://example.com/subject"},
    predicate: {type: "IRI", value: "http://example.com/predicate"},
    object: {type: "IRI", value: "http://example.com/object"}
  }, {
    subject: {type: "blank node", value: "_:b0"},
    predicate: {type: "IRI", value: "http://example.com/predicate"},
    object: {type: "literal", value: "foo", datatype: "http://www.w3.org/2001/XMLSchema#string"}
  }, {
    subject: {type: "IRI", value: "http://example.com/subject"},
    predicate: {type: "IRI", value: "http://example.com/predicate"},
    object: {type: "literal", value: "English", language: "en"}
  }, {
    subject: {type: "IRI", value: "http://example.com/subject"},
    predicate: {type: "IRI", value: "http://example.com/predicate"},
    object: {type: "literal", value: "5", datatype: "http://example.com/number"}
  }],
  "http://example.com/named-graph": [{ ... }]
}
```

### rdflib.js
```js
    Statement {
        subject: BlankNode, 
        predicate: Symbol, 
        object: Literal, 
        why: BlankNode
    }
```
```js
    {
        "subject": {
            "id": 0,
            "value": "0"
        },
        "predicate": {
            "uri": "http://www.w3.org/2000/01/rdf-schema#label",
            "value": "http://www.w3.org/2000/01/rdf-schema#label"
        },
        "object": {
            "value": "This Session",
            "datatype": undefined,
            "lang": undefined
        },
        "why": {
            "id": 0,
            "value": "0"
        }
    }
```

## Comparison

property names and values enumerations used in internal representation of triples/quads in rdf-interfaces, jsonld.js, rdflib.js

### subject, predicate, object

rdf-interfaces  | jsonld.js | rdflib.js
------------- | ------------- | -------------
interfaceName  | type |
nominalValue  | value | value/uri/id
language  | language | lang
datatype | datatype | datatype

### node types

rdf-interfaces  | jsonld.js | rdflib.js
------------- | ------------- | -------------
NamedNode  | IRI  | Symbol
BlankNode  | blank node | BlankNode
Literal  | literal |