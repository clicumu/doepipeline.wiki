# Before you start
Decide first what tools and steps the data processing pipeline should consist of. The pipeline may be simple and consist of only one step, or more complex and consist of many steps.

Then decide what parameters (**factors**) of the pipeline you wish to optimize, and what characteristic(s) you are going to use as **response**. A response is what *doepipeline* uses to evaluate the outcome of each pipeline run, i.e. how well the pipeline performed using a specific set of factor settings.

The factors may be both numerical and categorical in nature, and the numerical factors may be either ordinal (integer) or continuous (float).

Of course, you will also want to [install *doepipeline*].

# How *doepipeline* works
Essentially, *doepipeline* works iteratively. In each iteration, an experimental design is used to construct a set of pipelines that are subsequently executed and their outcomes evaluated. The factor settings used in each of the pipelines are governed by said experimental design. A simple experimental worksheet for investigating two quantitative factors may look like this:
```
Experiment no.    Factor A    Factor B
1                 0           1           
2                 0           0
3                 1           1
4                 1           0
```
For this very simple example above, a total of four instances of the pipeline will be executed, where the settings for factors A and B are set accordingly. Each execution of a pipeline is refered to as an *experiment*.

## The screening phase
Importantly, the first iteration of *doepipeline* is a screening phase where the applied experimental design is a generalized subset design (GSD) (Surowiec et al, Analytical Chemistry, 2017). Applying such a design here allows us to span a much larger search space without inflating the number of required experiments. This allows for the approximation of optimal factor settings, to be used as an initial anchor point in the subsequent optimization phase. 

Additionally, the GSD can handle qualitative (categorical/multi-level) factors. This feature is used by *doepipeline* to fixate the qualitative factors ahead of the optimization phase.

### *doepipeline* parameters
There are two parameters that can be manipulated by the user which affect the screening phase configuration.

#### reduction factor

#### 

### The optimization phase

The more factors investigated, the more experiments will have to be executed.

You may choose to measure more than one response. What will happen is that 



how you are going to measure the outcome (response)
doepipeline is used by following a number of steps, which are detailed below:

* Before you start
* Command

## Before you start

[install *doepipeline*]: https://github.com/clicumu/doepipeline/wiki/Installation
[**screening phase**]: https://github.com/clicumu/doepipeline/wiki/Screening-phase