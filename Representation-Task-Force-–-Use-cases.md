Please add your own use cases to this list.

## Turtle parser

A Turtle parser takes as input a Turtle stream, and gives as output a stream of triples.
It can also take a prefix map as input, and can give a prefix map as output.

[N3.js parser](https://github.com/RubenVerborgh/N3.js/blob/v0.4.5/lib/N3Parser.js#L452-L457)
```JavaScript
this._callback(null, { subject:   subject,
                       predicate: this._predicate,
                       object:    this._object,
                       graph:     graph || '' });
```

Ruben Verborgh ([@RubenVerborgh](github.com/RubenVerborgh/))

## TriG serializer
A TriG serializer takes as input a stream of quads, and outputs a stream of TriG.
It can also take a prefix map as input, and formatting settings.

[N3.js writer](https://github.com/RubenVerborgh/N3.js/blob/v0.4.5/lib/N3Writer.js#L85-L88)
```JavaScript
this._write((this._subject === null ? '' : '.\n') +
            this._encodeSubject(this._subject = subject) + ' ' +
            this._encodePredicate(this._predicate = predicate) + ' ' +
            this._encodeObject(object), done);
```

Ruben Verborgh ([@RubenVerborgh](github.com/RubenVerborgh/))

## SPARQL query engine
A SPARQL query engine takes as input a SPARQL query,
and outputs either a stream of variable mappings or a stream of quads.

[Linked Data Fragments Client](https://github.com/LinkedDataFragments/Client.js/blob/v1.3.1/lib/util/RdfUtil.js#L136-L157)
```JavaScript
if (util.isVariableOrBlank(left)) {
  if (!(left in mapping))
    mapping[left] = right;
  else if (right !== mapping[left])
    throw new Error(['Cannot bind', left, 'to', right,
                     'because it was already bound to', mapping[left] + '.'].join(' '));
}
else if (left !== right) {
  throw new Error(['Cannot bind', left, 'to', right].join(' '));
}
```

Ruben Verborgh ([@RubenVerborgh](github.com/RubenVerborgh/))

## Regex object value search

For wildcard searches Regex can be used to search in graphs/datasets for matching triples.

```
graph.match(null, null, new RegEx('.*test.*'))
```

Thomas Bergwinkl ([@bergos](https://github.com/bergos/))

## Gremlin language to query graphs/datasets

To traverse complex graphs the gremlin language could be used.

```
// Draft
gremlin> g.V().has('s:name','Die Hard').inE('s:rated').values('s:stars').mean()
```

Thomas Bergwinkl ([@bergos](https://github.com/bergos/))

## Parsers with debug information

Parsers can produce addition debug information, like line and column number or DOM element for HTML based formats, that should be attached to nodes/triples.

[ShExDemo](http://www.w3.org/2013/ShEx/FancyShExDemo.html?schemaURL=Examples%2FIssue-simple-annotated.shex&dataURL=test%2FIssue-pass-date.ttl&starting-nodes=%3CIssue1%3E&colorize=true), [Green Turtle](https://github.com/alexmilowski/green-turtle)

```
// TODO: example code
```

Thomas Bergwinkl ([@bergos](https://github.com/bergos/))

## Local copy of graph with post sync

A portion of a graph is copied to a non-persistent storage for modifications, either from a server or locally. After the modifications are done (probably validated by the user) it is possible to sync the portion back to the origin graph.

```
// TODO: example code
```

Michael Luggen ([@l00mi](https://github.com/l00mi/))

## Client graph in sync with server graph

Either per pull or through websockets per push the server keeps the local graph (or subgraph of it) in sync with persistent representation on the server.

```
// TODO: example code
```

Michael Luggen ([@l00mi](https://github.com/l00mi/))

## [Functional Reactive Programming](https://en.wikipedia.org/wiki/Functional_reactive_programming) for Graphs

Using a graph as a reactive data source. As a common data model for a JS application changes of the graph get propagated to all current active views in the interface. The graph representation needs for this use case to throw events for new changes.

### References:

https://www.meteor.com/tracker (Meteor Implementation in JS)

https://github.com/meteor/meteor/wiki/Tracker-Manual (Extensive Manual)

https://www.meteor.com/blaze (Templating on top of Tracker)

https://facebook.github.io/react/ (Facebook Implementation in JS)

```
// TODO: example code
```

Michael Luggen ([@l00mi](https://github.com/l00mi/))

## Persisting data indexed for fast searches

[LevelGraph](http://levelgraph.io) uses [hexastore](http://www.vldb.org/pvldb/1/1453965.pdf) approach for indexing stored triples. Following this approach, LevelGraph uses six indices for every triple, in order to access them as fast as it is possible.

Currently both [LevelGraph-N3](https://github.com/mcollina/levelgraph-n3) and [LevelGraph-JSONLD](https://github.com/mcollina/levelgraph-jsonld) use N3.js representation of triples when storing them. As of today LevelGraph doesn't provide free text search and matching literals requires providing exact datatype or language tag.

```js
var db = level('your_database')
var triple = JSON.stringify({
  subject: 'A', predicate: 'C', object: 'B'
})
db.batch([
  { key: 'spo::A::C::B', value: triple, type: 'put' },
  { key: 'sop::A::B::C', value: triple, type: 'put' },
  { key: 'ops::B::C::A', value: triple, type: 'put' },
  { key: 'osp::B::A::C', value: triple, type: 'put' },
  { key: 'pso::C::A::B', value: triple, type: 'put' },
  { key: 'pos::C::B::A', value: triple, type: 'put' }
])
```

```js
var db = level('your_database')
var stream = db.createReadStream({
  start: 'pso::C::',
  end:   'pso::C::\xff'
})

stream.on('data', function(data) {
  console.log(data.value)
})
```

elf Pavlik ([@elf-pavlik](https://github.com/elf-pavlik)) 

## Data-Aware CMS

*I heard about the call for use cases from a mail after the original post, misunderstood thinking it was for general rdfjs. Just discovered the actual purpose :) But most is still valid here I reckon, with minor tweaking*

**Tweak** - call it having the ability to pass data between two separate Data-Aware CMSs...

In its simplest form, a blog engine.

User launches page, enters content (HTML, markdown, whatever), adds data annotations, clicks __Post__.
System augments data as appropriate (e.g. from links embedded in content), publishes material on web.

- Danny Ayers ([@danja](https://github.com/danja))

## Templating Engine

*Not strictly a use case, but nice-to-have*

I've been getting a **lot** of mileage out of using Mustache templating (Hogan engine) inside SPARQL queries/inserts in the browser. Running those against a remote SPARQL 1.1 store. Already built a simple Wiki that way, currently working on a vocab editor, same technique. It actually bypasses the need for an RDF representation in-browser.

*But*, the mustache side of it is only really doing string replacement, with conditionals & simple loops. Given the way RDFJS seems to be headed, support for such operations is likely to be built into the API, at a more RDF/SPARQL-aware level. So flip out mustache, flip in RDFJS.

- Danny Ayers ([@danja](https://github.com/danja))

## Changelog Support

*Not strictly a use case, but nice-to-have*

An easy way of monitoring changes to the graph(s) in use, allowing for change reversion etc.

A prerequisite would be some form of **diff**. Somewhere - Apache libs? - RetoBG put a decent algorithm (RDF Molecules based think) for **rdfdiff**, implemented in Java. I've recently been toying with a quick & dirty approach: make a quasi-canonical representation as ntriples, do a line-by-line diff. (Bit stupid when it comes to bnodes, but probably adequate for my current needs). 

All stuff that could be a simple layer on top of what's already been proposed for rdfjs, hopefully done reasonably efficiently.

- Danny Ayers ([@danja](https://github.com/danja))

## Reasoning: asserted or inferred triple?

Keeping reasoners in mind, triple/quad representation could provide an easy way to distinguishing those asserted from inferred ones. 

elf Pavlik ([@elf-pavlik](https://github.com/elf-pavlik)) 

## Full text search

A full text search graph implementation with the graph interface and additional methods for full text search would keep the memory usage low, because there are no copy operations. That requires a way to give the constructor to any library that produces triples/graphs.

```
var parser = new Parser({rdf: FullTextSearchGraph})

parser.parse(textStream).then(function (graph) {
graph.textSearch('searchstring')
})
```

Thomas Bergwinkl ([@bergos](https://github.com/bergos/))

## Node type variable

SPARQL engines and also LDP Patch implementations require a special node type for variables.

```
//TODO
```

Thomas Bergwinkl ([@bergos](https://github.com/bergos/))

## Graph to object mapping

To handle graph data in a JS way, there should a wrapper around a graph that creates dynamically setters and getters to read/write the graph data. Prefixes can be also mapped to properties.

[SimpleRDF](https://github.com/nicola/simplerdf/)

```
var profile = new SimpleRdf(profileGraph, {'': 'http://xmlns.com/foaf/0.1/'})

console.log(profile.name)
```

Thomas Bergwinkl ([@bergos](https://github.com/bergos/))

## Graph traversing

It should be possible to traverse graphs in a JS way. Gremlin is a generic graph traversing language. A more RDF/JS specific implementation would allow more readable code.

[Clownface](https://github.com/rdf-ext/clownface)

```
var profile = new clownface.Graph(profileGraph, webId)

// lists all foaf:knows -> foaf:name in the same graph
console.log(profile.out('foaf:knows').out('foaf:name').literal().join())

var profile = new clownface.Store(ldpStore)

// lists all foaf:knows -> foaf:name, but jumps to the other profiles
profile.jump(webId).out('foaf:knows').jump().out('foaf:name').literal().then(function (names) {
  console.log(names.join())
})
```

Thomas Bergwinkl ([@bergos](https://github.com/bergos/))