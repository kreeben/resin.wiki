## Suppose you have a large amount of documents with this strucure:

	{
		"_id": "Q1",
		"label":  "universe",
		"description": "totality of planets, stars, galaxies, intergalactic space, or all matter or all energy",
		"aliases": "cosmos The Universe existence space outerspace"
	}

A document is essentially a Dictionary<string, string>.

(Fields with names that start with "_" (underscore) will not be [analyzed](#analyze). Don't analyze a primary key.)

What you want to achive is to be able to calculate the relevance of a document based on a query composed of one or more terms.

## Add the documents to a Resin index

	var docs = GetDocuments().Take(20*1000*1000);
	var dir = @"C:\Users\Yourname\Resin\wikipedia";
	using (var upsert = new DocumentUpsertOperation(dir, new Analyzer(), compression:true, primaryKey:"_id", docs))
	{
		upsert .Commit();
	}

## Query the index
<a name="inproc" id="inproc"></a>

	var searcher = new Searcher(dir);
	var result = searcher.Search("description:matter or energy");

#### Prefix query

	var result = searcher.Search("label:univ*");

#### Fuzzy

	var result = searcher.Search("label:univerze~");

#### Fuzzy phrase

	// Expands into ´+label:cosmic~ label:univerze~´
	var result = searcher.Search("label:cosmic univerze~");

#### And

	var result = searcher.Search("label:universe +aliases:cosmos");

#### Or

	var result = searcher.Search("label:universe aliases:cosmos");

#### Not

	var result = searcher.Search("label:universe -aliases:cosmos");

#### Only a few at a time
	
	var page = 0;
	var size = 10;
	var result = searcher.Search("label:univ*", page, size);
	var totalNumberOfHits = result.Total;
	var docs = result.Docs.ToList(); // Will contain a maximum of 10 docs

#### Only one

	var result = searcher.Search("_id:Q1", 0, 1);
	var doc = result.Docs.First();

## Text analysis
<a name="analyze" id="analyze"></a>

A document contains one or more fields. Fields have string names and they have string content.

Before Resin can index information contained within a set of documents it needs to analyze them and tokenize the content of each field into their smallest part, a term (i.e. a word plus a field).

Fields with names that start with "_" (underscore) are not analyzed.

Analyzed fields can be part of a prefix or fuzzy query statement. Unanalyzed fields can only be part of exact statements.
