The [default scoring implementation](https://github.com/kreeben/resin/blob/master/Resin/Analysis/Tfidf.cs) follows the basic concepts of [tf-idf](https://en.wikipedia.org/wiki/Tf%E2%80%93idf).

You may implement your own scoring schemes by implementing [IScoringScheme](https://github.com/kreeben/resin/blob/master/src/Resin/Analysis/IScoringScheme.cs).