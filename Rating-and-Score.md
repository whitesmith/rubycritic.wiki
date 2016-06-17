# Rating and Score 

When RubyCritic runs, each analysed class or module gets assigned a **rating** - a letter from A to F, A being the best.
This serves as a baseline to tell you how *smelly* the code is.
Generally A's & B's are good enough, C's serve as a warning and D's & F's are the ones you should be fixing.

Similarly, a global **score** that ranges from 0 to 100 is calculated, where higher values are better - less code smells detected.
This provides a quick insight about the overall code quality.

RubyCritic's **rating** system was inspired by Code Climate's, you can [read more about how that works here][1].
Note that the global **score** is fairly different from Code Climate's GPA, although it serves the same purpose.


## How are ratings calculated?

As you know RubyCritic wraps around static analysis gems such as [Reek][2], [Flay][3] and [Flog][4] to provide a quality report of your Ruby code.

Each of these gems are considered an **Analyser** that have a list of **AnalysedModule**s, which have the notion of **cost** and **rating**. 

**Rating** is simply [a convertion][5] from a number (**cost**) to a letter.
So we need to understand what defines the **cost** of an **AnalysedModule**:

### Cost

Each **AnalysedModule** basic goal is to catalog **smells** in the code analysed, assiging a number defined as **cost**.
The definition of this **cost** varies from tool to tool, but it's always a non-negative number, with high values indicating more cost (worse smells).


## How is the global score calculated?

This is basically an average of the **cost** of each **AnalysedModule**, scaled to the range [0..100].
There is a [threshold][6] to avoid very bad modules from having excessive impact.


[1]: https://gist.github.com/brynary/21369b5892525e1bd102
[2]: https://github.com/troessner/reek
[3]: https://github.com/seattlerb/flay
[4]: https://github.com/seattlerb/flog
[5]: https://github.com/whitesmith/rubycritic/blob/master/lib/rubycritic/core/rating.rb
[6]: https://github.com/whitesmith/rubycritic/blob/master/lib/rubycritic/core/analysed_modules_collection.rb