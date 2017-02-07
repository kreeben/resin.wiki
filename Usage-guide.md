##Here's a document

	{
		"_id": "Q1",
		"label":  "universe",
		"description": "totality of planets, stars, galaxies, intergalactic space, or all matter or all energy",
		"aliases": "cosmos The Universe existence space outerspace"
	}

Fields prefixed with `_` are not analyzed. The `_id` field is mandatory.  

##Here's a huge number of documents
	
	var docs = GetHugeNumberOfDocs();

##Add them to a Resin index

	var dir = @"C:\Users\Yourname\Resin\wikipedia";
	using (var writer = new IndexWriter(dir, new Analyzer()))
	{
		foreach (var doc in docs)
		{
			writer.Write(doc);
		}
	}

##Query that index (matching the whole term)
<a name="inproc" id="inproc"></a>

	var searcher = new Searcher(dir);
	var result = searcher.Search("label:universe");

<a name="jquery" id="jquery"></a>
###JQuery (if you have [Sir](https://github.com/kreeben/sir) running on http://localhost:1234)

	$("#searchbtn").click(function() {
	
	  var token = $("#query").val();
	  var url = "http://localhost:1234/wikipedia/?callback=?";
	  var q = "label:" + token;
	  var params = {"query":q, "page":"0", "size":"20"};
	  var result = $("#result");
	  result.empty();
	
	  $.getJSON(url, params, function(data) {
	    for(var i = 0;i < data.docs.length;i++){
	      result.append( "<li>" + data.docs[i].label + "</li>");
	    }
	  });
	});

####Prefix query

	var result = searcher.Search("label:univ*");

####Fuzzy

	var result = searcher.Search("label:univerze~");

####And

	var result = searcher.Search("label:universe +aliases:cosmos");

####Or

	var result = searcher.Search("label:universe aliases:cosmos");

####Not

	var result = searcher.Search("label:universe -aliases:cosmos");

####Only a few at a time
	
	var page = 0;
	var size = 10;
	var result = searcher.Search("label:univ*", page, size);
	var totalNumberOfHits = result.Total;
	var docs = result.Docs.ToList(); // Will contain a maximum of 10 docs

####Only one

	var result = searcher.Search("_id:Q1");
	var doc = result.Docs.First();

####All fields queryable, whole document returned

	// Find document "Q1" and print "cosmos The Universe existence space outerspace"
	var result = searcher.Search("_id:Q1");
	var doc = result.Docs.First();
	Console.WriteLine(doc.Fields["aliases"]);
