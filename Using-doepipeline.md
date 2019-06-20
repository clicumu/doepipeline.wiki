## Before you start
Decide first what tools and steps the data processing pipeline should consist of. The pipeline may be simple and consist of only one step, or more complex and consist of many steps.

Then decide what parameters (**factors**) of the pipeline you wish to optimize, and what characteristic(s) you are going to use as **response**. A response is what *doepipeline* uses to evaluate the outcome of each pipeline run, i.e. how well the pipeline performed using a specific set of factor settings.

The factors may be both numerical and categorical in nature, and the numerical factors may be either ordinal (integer) or continuous (float).

Of course, you will also want to [install *doepipeline*].

## How *doepipeline* works
Essentially, *doepipeline* works iteratively. In each iteration, an experimental design is used to construct a set of pipelines that are subsequently executed and their outcomes evaluated. The factor settings used in each of the pipelines are governed by said experimental design. A simple experimental worksheet for investigating two quantitative factors may look like this:
```
Experiment no.    Factor A    Factor B
1                 0           1           
2                 0           0
3                 1           1
4                 1           0
```
For this very simple example above, a total of four instances of the pipeline will be executed, where the settings for factors A and B are set accordingly. Each execution of a pipeline is refered to as an *experiment*.

The more factors investigated, the more experiments will have to be executed.

You may choose to measure more than one response. What will happen is that...

### Screening phase
Importantly, the first iteration of *doepipeline* is a screening phase where the applied experimental design is a so called Generalized Subset Design (GSD) (Surowiec et al, Analytical Chemistry, 2017). Applying such a design here allows us to span a much larger search space without inflating the number of required experiments. This allows for the approximation of optimal factor settings, to be used as an initial anchor point in the subsequent optimization phase. 

Additionally, the GSD can handle qualitative (categorical/multi-level) factors. This feature is used by *doepipeline* to fixate the qualitative factors ahead of the optimization phase.

#### reduction factor
The reduction factor dictates what fraction of the full design that the GSD should represent. From the number of factors (k), and the number of levels at which they are investigated (l), we can calculate the number of experiments (n) in a full factorial design as such: n=l^k. The number of experiments in a GSD of reduction factor (r) can be approximated as such: n=(l^k)/r. As an illustration, imagine an experimental design including 4 factors that are each investigated at 5 levels. The number of experiments would, for a full factorial design, amount to 5^4=625. A corresponding GSD with a reduction factor of 5 would then consist of 625/5=25 experiments. Note that this is an approximation, as using another setting for the reduction factor can result in an uneven fraction.

### Optimization phase

#### shrinkage

[install *doepipeline*]: https://github.com/clicumu/doepipeline/wiki/Installation
[**screening phase**]: https://github.com/clicumu/doepipeline/wiki/Screening-phase