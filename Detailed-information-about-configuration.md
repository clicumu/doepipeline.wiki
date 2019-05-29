## design 
Specifies factors and responses to investigate as well as what design to use in key-value mapping. Valid keys specifying design are:

* `type`: Required. Design to use. Available choices (case-insensitive) are:
    * `ccc`/ `ccf`/ `cci`: [Central composite designs](https://en.wikipedia.org/wiki/Central_composite_design).
    * `fullfactorial2levels`/`fullfactorial3levels`: [Factorial designs](https://en.wikipedia.org/wiki/Factorial_experiment)
    * `placketburman`: [Plackett–Burman design](https://en.wikipedia.org/wiki/Plackett%E2%80%93Burman_design)
    * `boxbehnken`: [Box–Behnken design](https://en.wikipedia.org/wiki/Box%E2%80%93Behnken_design)
* `factors`: Required. Mapping of one or more factors.
    * `<factor-name>`: Keys are name used for factor and will be used for substitutions. Values are specified below.
* `responses`: Required. Mapping of one or more response.
    * `<response-name>`: Keys are name used for response, values are specified below.
* `screening_reduction`: Optional. `auto` (default) or positive integer. Specifies reduction factors used for GSD during screening. 

### `<factor-name>`
Specification of each factor. Valid keys specifying factors are:
* `type` Optional. Type will be quantitative if not specified. Valid values are:
    * `quantitative`: Default. Numeric factor which can take real values.
    * `ordinal`: Numeric factor constrained to integer values.
    * `categorical`: Categorical values.
* `low_init`: Required for numeric factors. Low starting value.
* `high_init`: Required for numeric factors. High starting value.
* `max`: Optional for numeric factors. Maximum allowed value, default is positive infinity.
* `min`: Optional for numeric factors. Minimum allowed value, default is negative infinity.
* `values`: Required for categorical factors. Possible values.
* `screening_levels`: Optional for numeric factors. Number of levels investigated during screening phase. Default is 5.

### `<response-name>`
Specification of a response. Valid keys specifying responses are:

* `criterion`: Required for all responses. Valid values are:
    * `maximize` / `minimize`: Response will be maximized or minimized respectively.
    * `target`: Reach target value (optimum is neither above nor below value)
* `target`: Required when there are multiple responses for responses for any criterion.
* `low_limit`: Required when there are multiple responses for responses with criterion `target`or `maximize`, optional otherwise. Indicates lowest acceptable value.
* `high_limit`: Required when there are multiple responses for responses with criterion `target` or `minimize`, optional otherwise. Indicates highest acceptable value.
* `transform`: Optional. Indicates what transform used prior to optimization: Valid values are:
    * `log`: Log transformation
    * `box-cox`: [Box-Cox transformation](https://en.wikipedia.org/wiki/Power_transform#Box%E2%80%93Cox_transformation).

## results_file
Required. Indicates the name of the file containing the results from each pipeline run, may be used for substitution. A results-file for each factor setup will be produced in the working-directory for the current experiment.

## working_directory
Required. Root directory which will contain the results from all iterations and experiments.

## pipeline
Required. Ordered list specifying order of jobs. Values are `<job-name>` specified below.

## `<job-name>`

Specification of each job that will be run in the order specified in `pipeline`. Optionally, factors will be substituted.

* `script`: Required. String containing command that will be executed. May use substitution (see below) to parameterize commands. Substitution or appending of script option is required to input factors currently optimized.
* `factors`: Optional. Contains mapping of what factors that should be used in the current experiment. Valid keys are:
    * `<factor-name>`: One of the factors specified in `design`. Each factor must carry one of the two following key-value pairs to indicate how it should be input in the job:
        * `substitute: true`: Factor will be substituted using templating.
        * `script_option: --<option-name>`: A option flag will be appended to the script string. E.g., if `script_option: -a` is provided for factor `FactorA`, then `-a <value-of-FactorA>` will be appended to the script string.

## before_run
Optional. Specify setup. Valid keys are:
* `environment_variables`: Key-value pairs of environment variables to be set prior to running pipeline.
* `scripts`: Ordered list of scripts to run prior to running pipeline.
