## APIs

On the one hand, we want a powerful API that is close to the RDF model. On the other hand, it should be easy for JavaScript developers to get started with RDF. Perhaps this means we need a low-level API one the one hand (comparable to the DOM in browsers) and one or more high-level APIs on the other hand (like jQuery or MooTools).

### Low level
Audience: library and low-level developers, RDF experts

### High level
Audience: application and service developers, JavaScript developers

### interface choices

* triple/quad model
    * attribute access
        * s/p/o/g vs. [subject](http://www.w3.org/TR/rdf-interfaces/#widl-Triple-subject)/[predicate](http://www.w3.org/TR/rdf-interfaces/#widl-Triple-predicate)/[object](http://www.w3.org/TR/rdf-interfaces/#widl-Triple-object)(/graph)
        * graph:null vs. graph:undefined vs. graph:"" vs. no graph property
    * | function access
        * [RDF Interfaces](http://www.w3.org/TR/rdf-interfaces/) offers: [equals](http://www.w3.org/TR/rdf-interfaces/#widl-Triple-equals-boolean-Triple-otherTriple), [toString](http://www.w3.org/TR/rdf-interfaces/#widl-Triple-toString-stringifier-DOMString)
* graph API
    * can have attribute access to triples and function access to graphs
    * [RDF Interfaces](http://www.w3.org/TR/rdf-interfaces/) graph API:
        * [add](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-add-Graph-Triple-triple) triple, [addAction](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-addAction-Graph-TripleAction-action-boolean-run) (???), [addAll](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-addAll-Graph-Graph-graph) graph, [every](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-every-boolean-TripleFilter-callback) test all triples, [filter](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-filter-Graph-TripleFilter-filter) restrict triples, [forEach](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-forEach-void-TripleCallback-callback) different from '''every'''?, [match](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-match-Graph-any-subject-any-predicate-any-object-unsigned-long-limit) usual triplesMatching function, [merge](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-merge-Graph-Graph-graph) return concatenation, [remove](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-remove-Graph-Triple-triple) a triple, [removeMatches](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-removeMatches-Graph-any-subject-any-predicate-any-object) matches().forEach(), [some](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-some-boolean-TripleFilter-callback) does some triple match, [toArray](http://www.w3.org/TR/rdf-interfaces/#widl-Graph-toArray-sequence-Triple) plus JSON-LD manipulators.
        * other APIs: Jena, Sesame, Redland, ...
        * deciderata: familiarity, intuitiveness, appropriateness to javascript
