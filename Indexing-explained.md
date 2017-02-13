[Querying](https://github.com/kreeben/resin/wiki/Querying-explained) is a process mostly centered around scanning file based character [tries](https://en.wikipedia.org/wiki/Trie). Indexing is very much centered around creating those files.

##Indexing pipeline

It goes:

* [Analyze](https://github.com/kreeben/resin/wiki/Usage-guide#analyze) document to get [terms](https://github.com/kreeben/resin/wiki/Querying-explained#term)
    * Tokenize
    * Build character tries out of tokens
    * Generate postings matrix (document postings by term)
* Serialize to storage
    * [postings](https://github.com/kreeben/resin/wiki/Querying-explained#posting) (i.e. term count per document)
    * documents
    * trees

##Indexing produces 3 types of files (plus an *.ix file)

*.doc contains documents in the shape they were in before analysis

*.pos contains postings

*.tri contains character trie nodes

*.ix contains document count by field