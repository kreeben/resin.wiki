Before going into collecting document postings and scoring, here are some definitions:

##Term

A term is something that identifies a word and a field.

Here's a term:

`title:rambo`

##QueryTerm

A query term is something that first of all identifies a term but also whether the results of the query should be concatenated, joined, intersected or unioned with the result of a parent or child query, i.e. whether the query is Fuzzy, Prefix, Exact and if it represents an And, Or or Not.

##Query

A query represents a query term and any child queries it might have.

This query will be parsed into one root query ("title:first") with one child query ("title:blood"):

`title:first blood`

##Collecting

At indexing time, Resin creates a character trie for each field in the lexicon and store them on the file system. A [Collector](https://github.com/kreeben/resin/blob/master/src/Resin/Collector.cs) performs a scan against those trie files, one sweap for each query term, fetches postings for each term that was found, which can be more than one in the case of a prefix or fuzzy scan, scores each posting and then reduces the query, which is a tree, into one node, joining the results of the child nodes based on their query term configuration.

##Scoring

The [default scoring implementation](https://github.com/kreeben/resin/blob/master/Resin/Analysis/Tfidf.cs) follows [tf-idf](https://en.wikipedia.org/wiki/Tf%E2%80%93idf).

You may implement your own scoring scheme by implementing [IScoringScheme](https://github.com/kreeben/resin/blob/master/src/Resin/Analysis/IScoringScheme.cs).