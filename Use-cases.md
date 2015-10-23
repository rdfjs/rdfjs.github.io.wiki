Please add your own use cases to this list.

## Turtle parser

A Turtle parser takes as input a Turtle stream, and gives as output a stream of triples.
It can also take a prefix map as input, and can give a prefix map as output.

```
// TODO: example code
```

Ruben Verborgh ([@RubenVerborgh](github.com/RubenVerborgh/))

## TriG serializer
A TriG serializer takes as input a stream of quads, and outputs a stream of TriG.
It can also take a prefix map as input, and formatting settings.

```
// TODO: example code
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