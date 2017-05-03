## Comparing the indexing and querying performance of Lucene and Resin with small, Twitter-sized documents

To demonstrate some of the strengths of [Resin v1.0 RC2](https://github.com/kreeben/resin/releases/tag/v1.0rc2) I'm comparing its indexing and querying performance with the market leader on the .net platform, [Lucene.Net v3.0.3](https://lucenenet.apache.org/).

In the [last test](https://github.com/kreeben/resin/wiki/Lucene-vs-Resin-1.0-RC1) Resin beat Lucene hands-down when it came down to querying speed on a eight-core system, but struggled when indexing a large batch of 10M wikimedia documents.

Same test data was used as before, an English Wikimedia JSON dump. I measured the indexing time when creating an index of 10M documents. I store and analyze all fields except the "id" field which is only stored.

As test machine I have used a twelve year old dual core Intel machine with SSDs and 8GB RAM. 

While indexing I read from one disk and wrote to another.

***

#### Indexing results, 10M documents

Resin 05:37:850 minutes (size: 1360 MB)  
Lucene 13:52:369 minutes (size: 972 MB)

##### Conclusion 1: Resin achieves good indexing performance through careful memory and threading management. That's more than twice as fast as the market leader. All that time should probably be spent compressing the data. In the next release, RC3, the index size on disk must be lower than Lucene's. Not at all sure how that will be achieved, yet, but hoping for a compression miracle.

***

#### Querying 10M documents for "label:good bad~" -p 0 -s 30

Resin 0.180 seconds  
Lucene 0.319 seconds

#### Querying 10M documents for "label:good~ label:bad* +description:leon~" -p 0 -s 30

Resin 0.205 seconds  
Lucene 0.280 seconds

##### Conclusion 2: More than slightly faster this time around, compared to Lucene's already pretty good numbers. The reason for faster querying times in this version compared to Resin RC1 is a simpler file format for the index info file (*.ix) holding the document count for each field.

***

### How to reproduce this test

1. Get [Resin](https://github.com/kreeben/resin) (includes Resin lib and CLI) from Github and build in Release mode.
2. Get [Resin.Tools](https://github.com/kreeben/resin.tools) (includes Wikipedia JSON parsing and benchmarking tools) from Github and build in Release mode.
3. Download a [Wikimedia JSON dump](https://www.wikidata.org/wiki/Wikidata:Database_download).
4. Reduce the Wikimedia file so that it contains only the documents and fields that are to be indexed.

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