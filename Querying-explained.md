## [Term](https://github.com/kreeben/resin/blob/master/src/Resin/IO/Term.cs)
<a name="term" id="term"></a>

A term is something that identifies a word and a field.

Here's a term:

`title:rambo`

## [QueryTerm](https://github.com/kreeben/resin/blob/master/src/Resin/Querying/QueryTerm.cs)

A query term is something that first of all identifies a term but also whether the results of the query should be concatenated, joined, intersected or unioned with the result of a parent or child query, i.e. whether the query is Fuzzy, Prefix, Exact and if it represents an And, Or or Not.

## [Query](https://github.com/kreeben/resin/blob/master/src/Resin/Querying/QueryContext.cs)

A query is a tree of query terms.

## [QueryParser](https://github.com/kreeben/resin/blob/master/src/Resin/Querying/QueryParser.cs)

Creates a query tree from a string representation. 

This query will be parsed into one root query term ("title:first") and one child term ("title:blood"):

`title:first blood`

## Lexicon

A set of all terms known to the system.

## [Posting](https://github.com/kreeben/resin/blob/master/src/Resin/IO/DocumentPosting.cs)
<a name="posting" id="posting"></a>

The number of times a term exists in a document.

## Collecting

At [indexing](https://en.wikipedia.org/wiki/Inverted_index) time, Resin creates character [tries](https://en.wikipedia.org/wiki/Trie) from the terms in the lexicon. The trees are stored as files on the file system. A [Collector](https://github.com/kreeben/resin/blob/master/src/Resin/Collector.cs) performs a scan against them, one sweap for each query term, then fetches postings for each term that was found, which can be more than one per query term in the case of a prefix or fuzzy scan, then scores each posting and finally reduces the query tree into a node, in the process reducing the results of the nodes into one combined result.

## Scoring

The [default scoring implementation](https://github.com/kreeben/resin/blob/master/Resin/Analysis/Tfidf.cs) follows [tf-idf](https://en.wikipedia.org/wiki/Tf%E2%80%93idf).

You may implement your own scoring scheme by implementing [IScoringScheme](https://github.com/kreeben/resin/blob/master/src/Resin/Analysis/IScoringScheme.cs).