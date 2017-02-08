I am not a young developer but I am naive. I'm only 17 years into my career but I started late. I had to first try to be a student of sociology, psychology, medicine and life before realizing I could become a programmer. Here's a story about when I built an [information retrieval](https://en.wikipedia.org/wiki/Information_retrieval) system and found out about features of [linked lists](https://en.wikipedia.org/wiki/Linked_list).

##Creating a Lucene clone

When I was prototyping Resin, a [Lucene](https://lucene.apache.org/) clone, to be able to look up if a term belonged to a document I started out with dictionaries and further on began working with [tries](https://en.wikipedia.org/wiki/Trie) where references to each node's children were kept in dictionaries. The trie data structure was a revelation to me and it´s fit into the IR problem domain was clearly stated on Wikipedia. This gave me confidence I was on the right path.

My dictionary-based implementation was screamingly fast. I was surprised no one had designed such a trie before. I had read about linked list implementations of tries. With a dictionary-based trie there was no need to traverse all of a node's children in order to find a path, but with a linked list implementation there was. I thought I had a winner. My reasoning was off I later realised. 

I posted my trie implementation on the Stackexchange code review site. They gave me pointers and said mostly good things. I got anxious, finished up an almost MVP and started asking for code reviews. I contacted [Oren Eini](https://ayende.com/blog) and [Scott Hanselman](http://www.hanselman.com/). I told Scott how I loved [Hanselminutes](http://hanselminutes.com/). Scott told me he'd have a read-through of the code at some point, and gave me a star on Github. Because of that star, my repo went to the C# top 10 list of highest risers. It was me, Nancy, Asp.Net MVC and some other ones. Thank's Scott :) I should have taken a screen shot of that top 10 list, but I really though I was on my way to fame and this was only the beginning. 

Oren also responded, telling me that (1) I am not solving the right problem, (2) that a dictionary is not the data structure I should be looking into but that (3) I should continue improving because the whole thing doesn't look completly like a pile of turds. It's got promise. That's kind of what he meant, I think.

##The trie

A character trie is an ordinary tree where the data is a character and where each node has a EndOfWord flag. Usually it has a root that has the value NULL or \0 and the EndOfWord flag set to false. It´s children is a set of characters constituting the first character in every word in a lexicon. The deeper you go into the tree the higher is the chance you will end up on your first EndOfWord. The path up (or down (or left or right), depending on how you visualize a tree) to such a node is a word. 

Representing a lexicon as a character trie is very memory-efficient. To start with, a lexicon is a distinct list, a dictionary or a set of all words in all documents known to a system. In other words, it is a reduction of terms. A trie reduces things further. Compared to a hash table, for example, where each word is represented once, in a trie each word is represented once at worst but very often less than once. Furthermore, when you are scanning a character trie you are basically scanning all document vectors at once, one character at a time, to find out if they contain a certain word, which is a path from the root to a child at some level that has the EndOfWord flag set to true, identifying that yes, this word is a term that belongs to one or more documents in the lexicon.

##Neither memory-efficient nor fast

When I was indexing the first million English json Wikipedia documents from a dump I had downloaded I realised a dictionary based trie is not that memory-efficient, because of the extra weight of Dictionary<TKey,TVal>. I also realized that before even answering the first query I would have to deserialize the whole tree. With 1M documents that's around 20 seconds, but after that, once it was loaded into memory, boy was my trie fast. But only for exact matches. Fuzzy and prefix was way slower. I thought long and hard about the use-cases for such an information retrieval system. There weren't many, so I went back to the drawing board. 

I decided long ago not to take influence directly from the Lucene code base. That would be too much of reading the answers to a quiz I actually should study for, like a driver´s exam. For several months I surfed Wikipedia for answers. How do you represent a trie as a string? I wondered about my algorithms for the prefix and fuzzy scan scenario. I read an article about how two guys working on Lucene solved the fuzzy scan, how it was no longer a "full table scan" because they did smart things with depth-first search and Levenshtein. It was an enjoyable read. I found several lectures about path finding on youtube, they were enlightening. I signed up to a Coursera course, machine-learning. I wanted to crack this problem more than I ever wanted to crack anything in my life.

What I set out to achieve was to be able to scan a trie by reading a file sequentially, line by line, simulating stepping through a tree, instead of first deserializing it completely and then doing a scan in-memory. I tried several ways of representing the trie in a text file and began working on new algorithms for the three types of scans I needed (exact, fuzzy, prefix). I thought I could re-use the algorithms from the in-memory scanner that walked the dictionary-based trie, but quickly found out I needed to think about traversing in a whole new way now, once the trie was on disk.

For a good couple of nights in a row I sat in front of a dusty Visual Studio window in the background, a Sublime Text window in the foreground, looking at a serialized trie, trying to figure out how (the f***) to do a fuzzy scan straight out of that mess of a file.

I couldn't do it. What a disappointment. Was I not smart enough? That was probably it, right there. Fuck. I thought I was pretty smart. I was very apparently not.

Back to Wikipedia. Paths. What's a path anyway, really? Trees. Graphs. Vectors. Matrices. Should I be doing semantic latent analysis instead? Am I out of my mind? Am I the only one in the whole world on this quest? I feel so alone.

##The linked list

I had the Trie Wikipedia page open for weeks. I read it years ago. Now it made more sense. I looked at the illustrations. These was a link to a doubly-chained tree, another Wikipedia article. I bought a good amount of MJ, fired up, and starred at those two Wikipedia pages for two days. Did you know that you can represent a trie as a a doubly-chained tree? Well, now you do. Did you also know (or not) that you can transform a tree, virtually any type of tree, into a binary tree? It's called the Knuth manouvre. Think of the Heimlich manouvre but instead of Heimlich the guy doing the manouvering is Knuth and instead of a piece of meat in your throat you have a tree. Right? It should be a given then, that because you can transform any tree into a binary tree, that you can also _represent_ any tree as a binary tree. Aha!

I did not want to learn the Knuth manouvre. I think I know the other one. I saved a guy from choking once. Seriously. We were playing poker. He choked on a piece of candy. He pointed to his throat. I did the manouver thing. First time I did it. Things worked out fine.

Instead I thought about how similar a linked list is to a binary tree. Then, after a while, I started thinking about how exactly identical they are. Precisely the same, in facto. To traverse them you would use the same kind of moves, same algorithms.

##The doubly-chained tree

It became obvious to me that I needed a doubly-chained tree. I was already in love with the name and I knew the scanning algorithms would be a blast to figure out. My old but neglected friend Visual Studio was activated once again. Yes! It's coding time (LOL)!

First I wrote the algorithms for scanning the in-memory tree representation. That was fun. And scanning, even very fuzzy scans, was very fast. 

Then I serialized the tree depth-first and began working on the algorithms needed for a file-based scan. I learned I could re-use the three algorithms from the in-memory scanner. Time saved, always good.

I felt like a champ right up until the 1M document mark. Exact scans were in Lucene's league. Prefix and fuzzy scans took up to 15 seconds. That feeling of not being very smart came back again.

##The Google-barrier

Learn [how](https://github.com/kreeben/resin/commit/e8c6a1d4ef13323b49c3ce43354e27e320ac5c95) I took that number down to 1 second.

Please join the Resin project if you found any of this interesting. I might need help breaking the 1-second barrier. Then there's the Lucene-barrier. They're at 0.7 seconds. I might need some help breaking that too. Then there's the Google-barrier, the whole "how do you respond as fast as a DNS to the problem of information retrieval that is orders of magnitude more complex compared to what a DNS solves (resolving IP addresses)" problem. I love those problems. Give me one of those. Before I die.

In order to find a path you need to walk the path. I'm like that. The only way to learn for me is to do.

Cheers!