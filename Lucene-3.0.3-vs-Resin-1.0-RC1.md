## An indexing and querying benchmark

To demonstrate some of the strengths and uncover the current weaknesses of [Resin v1.0 RC1](https://github.com/kreeben/resin/releases/tag/v1.0rc1) I'm comparing its indexing and querying performance with the market leader on the .net platform, [Lucene.Net v3.0.3](https://lucenenet.apache.org/).

As test data I have used an English Wikipedia JSON dump. I measured the indexing time when creating an index of 2M documents and then again when I indexed all of them, which is ~10M documents. I store and analyze all fields except the "id" field which is only stored.

As test machine #1 I have used a twelve year old dual core Intel machine with SSDs and 8GB RAM. 

Resin should suffer in such a hosting environment, since it tries to do things in parallel to the highest of extents, both when indexing and when responding to queries. Lucene and Resin both love SSDs because tree traversing and lookups are done from disk, not memory.

As test machine #2 I have used a Dell Precision 5510 iCore7 machine with SSD and 16 GB RAM.

### Resin has good indexing performance with mid-sized batches when data structures such as character tries and postings matrix, built up during indexing, fit in memory.

#### Indexing results, 2M documents, 2 cores, 8GB RAM

Resin 03:02:765 minutes (size: 541 MB)  
Lucene 05:42:344 minutes (size: 346 MB)

#### Indexing results, 2M documents, 8 cores, 16GB RAM

Resin 01:12:885 minutes (size: 541 MB)  
Lucene 05:30:664 minutes (size: 346 MB)

### To be faster indexing larger batches Resin needs a more memory-optimized postings matrix.

#### Indexing results, 10M documents, 2 cores, 8GB RAM

Resin 18:01:00 minutes (size: 1320 MB)  
Lucene 13:22:94 minutes (size: 972 MB)

### Resin's fuzzy, prefix and exact matches are fast

#### Querying 10M documents for "label:good bad~" -p 0 -s 30, 2 cores, 8GB RAM

Resin 0.2113606 seconds  
Lucene 0.3320628 seconds

#### Querying 10M documents for "label:good~ label:bad* +description:leon~" -p 0 -s 30, 2 cores, 8GB RAM

Resin 0.2342924 seconds  
Lucene 0.2928580 seconds

### With eight cores Resin outperforms Lucene with twice the querying speed.

#### Querying 2M documents for "label:good bad~" -p 0 -s 30, 8 cores, 16GB RAM

Resin 0.1504272 seconds  
Lucene 0.3262822 seconds

### How to reproduce this test
#### An introduction to the Resin CLI

1. Get [Resin](https://github.com/kreeben/resin) (includes Resin lib and CLI) from Github and build in Release mode.
2. Get [Resin.Tools](https://github.com/kreeben/resin.tools) (includes Wikipedia JSON parsing and benchmarking tools) from Github and build in Release mode.
3. Download a [Wikipedia JSON dump](https://www.wikidata.org/wiki/Wikidata:Database_download).
4. Transform the wikipedia file into something Resin can read, which is an array of Dictionary<string, string> (documents) serialized into JSON.

In a command prompt:

`cd [projects directory]\resin.tools\src\Resin.WikipediaJsonParser\bin\Release`  
`rnw.exe [wikipedia data directory]\latest-all.json c:\temp\wikipedia.json 0 10000000`

5. Create a Resin index

`cd [projects directory]\resin\src\resin.cli\bin\release\`  
`rn.exe write --file c:\temp\wikipedia.json --dir d:\resin\wikipedia --take 10000000`

6. Create a Lucene index

`cd [projects directory]\resin.tools\src\LuceneBenchmark\LuceneBenchmark\bin\Release`  
`lbm.exe --write --file c:\temp\wikipedia.json --dir d:\lucene\wikipedia --take 10000000`

7. Query a Resin index

In a command prompt:

`cd [projects directory]\resin\src\resin.cli\bin\release\`  
`rn.exe query --dir d:\resin\wikipedia -q "label:universe" -p 0 -s 10`

8. Query a Lucene index

`cd [projects directory]\resin.tools\src\LuceneBenchmark\LuceneBenchmark\bin\Release`  
`lbm.exe --query --dir d:\lucene\wikipedia -q "label:universe" -p 0 -s 10`
