# Packrat parsing

## About packrat parsing
Parseq is implemented as a backtracking recursive descent parsers.
In the worst case, this kind of parser requires exponential execution time.
Packrat parsing is a method which guarantees linear execution time for a backtracking recursive decent parser.
It was introduced together with parsing expression grammars (PEG) by [Bryan Ford](http://bford.info/packrat/) in 2002.

To enable packrat parsing in a backtracking recursive descent parser, immediate parsing results have to be memoized.
This means that each time an parsing expression (PE) is evaluated at a given position in the sequence, the position and the result are stored in a table.
If (later on) the same expression is again about to be evaluated at the same position, the previous result is recalled instead of actually evaluating the PE.
The obvious drawback is, that the parser has to store data during parsing.
This amount of data is proporitional to the length of the input sequence.

There are other challenges:

* The parsing result may be a large tree or other structure.
* The parsing result should be copied for storage (unless the code is fully functional).
* Side effects of parsing expressions will break.

## Parseq as a packrat parser
Parseq is not ideally suited for packrat parsing for the following reasons:

* Parseq uses more than a pointer into the sequence, because it allows parsing of trees. Therefore the storage key for the memoization includes a tree pointer (which is a tuple).
* Parsing expressions in parseq can have arguments. These affect the behaviour and/or the result of the expression. Therefore, the arguments need to be part of the memoization storage key as well.
* Variables declared with (:external ...) may also affect the result of the expression, therefore these variables must be part of the memoization key too.
* Processing options allow parsing to be non-functional. Memoization would break the operation of the parser in this case.

The first three items mean that the storage key is a compound object that potentially contains a lot of data. Key lookup (which must be done each time a call to a parsing expression is made) requires the comparison of keys. With the key being a compound object, the comparison between keys may be just as expensive as evaluating the parsing expression instead.

## Implementation
An experimental version of parseq with *optional* packrat parsing actually exists.
It was not at all difficult to make the necessary changes.
Because of the above reasons the feature was not yet released.

Keeping packrat parsing optional may be the way to go.
The problem at the moment with the current implementation is that there is a small overhead, even if packrat parsing is disabled.
This is because the option is run-time checked.
It is conceivable to make this check at compile time to eliminate the overhead.

## Cases that lead to exponential processing time
It is unclear to me how frequent cases occur (in real world examples) where exponential time is required.
I am also unsure as to whether these cases could be avoided by changing the parsing expression grammar.

I have made an [example](https://github.com/mrossini-ethz/parseq/wiki/Packrat-parsing:-Exponential-time-example) which appears to require exponential time.
Packrat parsing reduces the number of processing steps significantly.
However, I am still unsure whether it is really worth it.

## Feedback
Please feel free to contact me about the feature.
If you want it released, you may be given a load of work to verify the implementation correctness and to benchmark it.