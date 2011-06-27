# Cyclomatic Complexity

## What is Cyclometric Complexity?

Okay the standard resources for this topic appear to be the Thomas J McCabe paper (http://www.literateprogramming.com/mccabe.pdf) and good old wikipedia (http://en.wikipedia.org/wiki/Cyclomatic_complexity).

But it seems to simplify as "number of decisions" + 1. With IL we have conditional branches, switch statements and we also have try/catch/fault/filter statements (I didn't include try/finally as this to me is part of the original path).

