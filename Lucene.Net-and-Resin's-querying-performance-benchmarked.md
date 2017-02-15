(This wiki post is in progress.)

In order to verify the product milestone "Scan at least as fast as .Net version of Lucene" had been reached, two tests were designed comparing the query performance of [Lucene.Net](https://blogs.apache.org/lucenenet/entry/lucene_net_3_0_3) and [Resin](https://github.com/kreeben/resin).

## Setup

CORE i7, 16 GB RAM and a SSD.

## Preparing the data

1. [Download](https://www.wikidata.org/wiki/Wikidata:Database_download#JSON_dumps_.28recommended.29) a wikimedia dump.
2. Extract a large chunk of documents (2M documents were used in the test). The [Resin.WikipediaJsonParser](https://github.com/kreeben/resin/blob/master/src/Resin.WikipediaJsonParser/Program.cs) was used to extract documents from the wikimedia file.

##Test 1: Indexing

A Lucene index was created by processing the data file with a [write test utility](https://github.com/kreeben/resin.tools/blob/master/src/LuceneBenchmark/LuceneBenchmark/Program.cs).

The same file was used in [this](https://github.com/kreeben/resin/blob/master/src/Resin.Cli/Program.cs) write process to produce a Resin index.

The Lucene index took 6 minutes and 30 seconds to complete. Resin took 8 minutes and 30 seconds, 30% longer than Lucene which is basically telling us Lucene's writing performance is 30% higher than Resin's.

##Test 2: Fuzzy scan 

The [lucene test util](https://github.com/kreeben/resin.tools/blob/master/src/LuceneBenchmark/LuceneBenchmark/Program.cs) was again used, this time to perform a fuzzy phrase query: "label:make porn~".

Same type of scan was done with the [Resin CLI](https://github.com/kreeben/resin/blob/master/src/Resin.Cli/Program.cs).

...



