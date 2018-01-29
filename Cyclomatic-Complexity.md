# Cyclomatic Complexity

## What is Cyclometric Complexity?

Okay the standard resources for this topic appear to be the [Thomas J McCabe paper](http://www.literateprogramming.com/mccabe.pdf) and good old [wikipedia](http://en.wikipedia.org/wiki/Cyclomatic_complexity).

But it seems to simplify as "number of decisions" + 1. With IL we have conditional branches, switch statements and we also have try/catch/fault/filter statements (I didn't include try/finally as this to me is part of the original path).

For now I have decided to leverage the Cyclomatic Complexity metric as produced by the Gendarme [AvoidComplexMethodsRule](https://github.com/mono/mono-tools/blob/master/gendarme/rules/Gendarme.Rules.Maintainability/AvoidComplexMethodsRule.cs). It also uses Mono.Cecil and so is easy to integrate into OpenCover.

## What is NPath Complexity?

[NPath complexity explained](https://modess.io/npath-complexity-cyclomatic-complexity-explained/)

[PMD documentation example of NPath complexity path](https://pmd.github.io/pmd-6.0.1/pmd_java_metrics_index.html#npath-complexity-npath)

[OpenCover NPath implementation](https://github.com/OpenCover/opencover/blob/master/main/OpenCover.Framework/Persistance/BasePersistance.cs#L414)
