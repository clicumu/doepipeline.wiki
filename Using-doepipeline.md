## Before you start
Decide first what tools and steps the data processing pipeline should consist of. The pipeline may be simple, and consist of only one step, or more complex and consist of many steps.

Then decide what parameters (aka **factors**) of the pipeline you wish to optimize, and what characteristic(s) you are going to use as **response**. A response is what *doepipeline* uses to evaluate the outcome of each pipeline run, i.e. how well the pipeline performed using a specific set of factor settings.

The factors may be both numerical and categorical in nature, and the numerical factors may be either ordinal (integer) or continuous (float).

Of course, you will also want to [install *doepipeline*].

## How *doepipeline* works
Essentially, *doepipeline* works iteratively. In each iteration, an experimental design is used to construct a set of pipelines that are subsequently executed and their outcomes evaluated. The factor settings used in each of the pipelines are governed by said experimental design. A simple experimental worksheet for investigating 2 quantitative factors may look like this:

```
Experiment no.    Factor A    Factor B
1                 0           1
2                 0           0
3                 1           1
4                 1           0
```

, which   is  a worksheet (aka experimental sheet) specifying with what factor settings to execute the pipeline. Each execution of a complete pipeline is refered to as an experiment. The run an (aka experimental sheet is constructed from 

The more factors investigated, the more experiments will have to be executed.

You may choose to measure more than one response. What will happen is that 



how you are going to measure the outcome (response)
doepipeline is used by following a number of steps, which are detailed below:

* Before you start
* Command

## Before you start

[install *doepipeline*]: https://github.com/clicumu/doepipeline/wiki/Installation