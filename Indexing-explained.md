[Querying](https://github.com/kreeben/resin/wiki/Querying-explained) is a process mostly centered around scanning file based character [tries](https://en.wikipedia.org/wiki/Trie). Indexing is very much centered around creating those files.

##Indexing pipeline

It goes:

1. Store document on disk
2. [Analyze](https://github.com/kreeben/resin/wiki/Usage-guide#analyze) document to get [terms](https://github.com/kreeben/resin/wiki/Querying-explained#term)
3. Store [postings](https://github.com/kreeben/resin/wiki/Querying-explained#posting) (term count per document)
4. Build character tries out of analyzed terms
5. Store trees

##Indexing produces 3 types of files (plus an *.ix file)

*.doc contains documents in the shape they were in before analysis

*.pos contains postings

*.tri contains character trie nodes

*.ix contains document count by field