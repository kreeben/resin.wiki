[Everybody](https://www.elastic.co/) [is](https://fauna.com/blog/a-database-built-like-an-operating-system) [building](https://ravendb.net/) [databases](https://mldb.ai/). Even [I](https://github.com/kreeben/resin). Whenever I read details about a new database stack I rejoice because it becomes obvious to me those teams all face the same problems I do and we take similar decision paths when we design our systems. To me it signals I'm on the right path. I do usually find I diverge from their paths a bit and the difference in our choices aggregate and produce quite different results at the leaf nodes.

The usual point where most database builders meet and also split, is at the question, what data structure or design provide:

- a way to represent large amounts of data using a low memory footprint (like humans do)
- a way for data to be represented on disk so that reading it is only insignificantly slower than reading from memory (also like humans, the analogy being long-term memory (disk), short-term memory and intuition (RAM))
- the facility to merge two datasets using little memory and few CPU cycles, while maintaining the promise * about data consistency you made to the client (simulating a process naturally intelligent humans perform quite easily, them being naturally intelligent from the fact they think about a problem space alot and have derived a natural sense of logic from doing so) 

_*) A promise to be ACID or to have eventual consistency or something in that area. You want to ensure to the client that the promise will be kept, because the client is a nervous wreck and does not trust you or anyone else. It wants proof. The proof you provide is documentation. At runtime, when you tell the client "ok, I got your data, it's been taken care of" that means you adhere to a paragraph in your documentation that states "when I say I got your data, it means I have done a flush to disk and released the file handle and confirmed the information is available in at least one more node", or similar._

Why are we building databases? Is it enrich ourselves by exploiting the world's love for buzz words? To learn? Or is it because there is something wrong with today's database technology?

All of the above is of course true. The bubble being: only those with a true mission will still be around tomorrow. Well, true mission and/or true customers. Having customers tend to make your technology a bit more sticky than having none of that.

## The problem with SQL Server, Oracle and Elastisearch
While your data grows, reads and writes take longer and longer time to finish. The problem SQL Server, Oracle, Elastisearch and everyone else eventually run into is, how do you archive away all that old data from the operational data but make it so that the archives are both small in size and queryable? If you master Hadoop, you solve it by adding it to the end of your data pipeline. Then you educate analysts on Map/Reduce. There's this problem though, being three people in the world master Hadoop and two of them work for Facebook.

If you do not keep Hadoop expertise in your inventory then your analysts are getting a weaker and weaker by the day, as old data degrades into non-queryability, when they should be getting stronger as even faint signals amplify with big data.

## Buzz words or a true mission
I want to build technology that give the power of Hadoop to those who do not master Hadoop. 

Only time will tell if those are drunken words or a true mission. But one thing is for sure. I want that power and I'm not willing to learn Hadoop to gain it.

Not that there is anything wrong with being a fan of Hadoop. Not saying that. I'm not a fan though. To me, solving a complex problem by offering only the theoretical possibility of solving it is pretty close to not solving it at all. I want this shit solved Microsoft-style but I also need to be in-charge of things at their lowest level.

## AI winter
Everybody is also building AI, but no [giant](https://techcrunch.com/2016/03/15/google-ai-beats-go-world-champion-again-to-complete-historic-4-1-series-victory/) [leaps](https://en.wikipedia.org/wiki/Word2vec) towards smarter machines have been taken in a while. I will not talk about how mindless the AI buzzword has become, so many have done so already. But it is mindless and the leader of mindlessness is OpenAI. How many biologists and medically trained people [work at OpenAI](https://openai.com/jobs/)? Yet they think they can invent General AI. I find that funny but also completely laughable. What we're inventing, folks', is a new species.

## The human promise

What's the human equivalent to the promise a database makes to a client?

My research is too weak for me to offer an alternative model of how I think General AI should be designed. Right now I just have a hunch. But one thing is obvious to me. Since Google and Facebook have trouble distinguishing fake facts from facts, we haven't even solved information retrieval. Can you feel that breeze? AI winter is already here.