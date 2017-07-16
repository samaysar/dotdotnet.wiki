### Simplest way to understand what this lib can do for you is to:
* Reference it in your project
* Take a string and type `.T`

DevFast stands for "Develop Fast" without compromising the code quality with extensive XML documentation. This library features set of simple to use extension methods any programmer requires almost all the time.

Naming convention of these methods make sure that code stays highly readable. In the v1, we cover simple extension methods on `string`, `ValueTypes`, `stream` and more... Let's have a look.

## String.T variants
Before we look are those methods, first let's see if we would like to write following program:

"Create a function which accepts a string, parses it as `DateTime`, if fails returns 12 Jan, 2000 as value"

To write such a simple program, we might need to consider `null` values, perform unit testing, maintain it throughout the project lifetime and so on... The interesting thing is we need to spend time writing it! It means during that time we CANNOT do something else! Furthermore, such parsing requirements are SELDOM project specific; so if you missed packetized it you need to reinvent the wheel again.

On the other hand, what if you can do all this in one-liner code? With DevFast added as reference, this code is as simple as:

**return myString.ToOrDefault(new DateTime(2000, 1, 12)).ToString("dd MMM, yyyy");**

(please check XML Docs on the method for detailed info)