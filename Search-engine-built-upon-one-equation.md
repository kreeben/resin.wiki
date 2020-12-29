# Search engine built upon one equation

[![NuGet version (Newtonsoft.Json)](https://img.shields.io/nuget/v/Resin.Search.svg?style=flat-square)](https://www.nuget.org/packages/Resin.Search/) 

[Overview](https://github.com/kreeben/resin/blob/master/README.md) | [How to install](https://github.com/kreeben/resin/blob/master/USER-GUIDE.md) | [User guide](https://github.com/kreeben/resin/blob/master/USER-GUIDE.md) 
 
So as to not become overloaded, since I wanted to build a search engine right away but couldn't remember the math, I settled on a single equation:

`cos angle = a.b / a.a * b.b`  

where `a` and `b` represent two vectors of the same dimensional and `.` represents the [dot product](https://en.wikipedia.org/wiki/Dot_product).

This formula gives us a number that represents how similar two vectors are, but what if you have many?

TBC