The information to the doepipeline is specified in a YAML config file. 

Following key-value pairs are defined in the configuration file:

* [design](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#design)
* [result_file](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#results_file)
* [working_directory](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#working_directory)
* [pipeline](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#pipeline)
* [job-name](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#job-name)
* [before_run](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#before_run)

`constants` are optional. Key-value pairs of constants accessible for substitution. Keys written in upper-case are interpreted as directories and can be used for path-substitution.

doepipeline uses a simple templating system for substituting factors and other values into scripts. Factors 
that should be substituted is wrapped in `{% ... %}`.

Factors are substituted using their names specified in the design. 
An example, if the value of `FactorA` should be passed as argument to `my_script.sh` the script
specified in the job is written as `my_script.sh {% FactorA %}`. Special tags available for substitions
are:
* {% results_file %}: Will substitute the tag with the results-file for the current experiment.
* Other constants specified under `constants` not written in capital letters. 

Path-substitutions can be used to use files available during the current iteration
or other special directories. Values for path-substitution are indicated by capital letters
and are used as following `{% DIRNAME filename %}`. This will substitute the tag with `DIRNAME/filename`. 
Special paths available are:
* `BASEDIR`: Path to the root working-directory, i.e. `working_directory`.
* `WORKDIR`: Path to the current iterations working-directory.
* Other constants specified under `constants` written in capital letters.

## Example of configuration file

    design:
        # Design type is case insensitive
        type: BoxBehnken

        factors:
            # Factors are quantitiative unless specified otherwise. The factor
            # names probably works with spaces as well (Todo: test that).
            FactorA:
                # Minimum value.
                min: 0
                # Maximum value.
                max: 40
                # Low initial value.
                low_init: 0
                # High initial value.
                high_init: 20
            FactorB:
                min: 0
                max: 4
                low_init: 1
                high_init: 2
            FactorC:
                low_init: 140
                high_init: 160

        responses:  # One or more.
            ResponseA: 
                criterion: maximize

    # File where final results are dumped. One file per "experiment" will be
    # produced.
    results_file: my_results.txt

    working_directory: ~/my_work_directory

    pipeline:
        # Specifies order of jobs. These names must match the job-names below.
        - MyFirstJob
        - MySecondJob
        - MyThirdJob

    MyFirstJob:
        # The script can be multi-line.
        script: >
            bash first_script_command.sh {% FactorB %} -o $MY_DIR
        factors:
            # The factors must match factors in the design.
            FactorA:
                # If script_option is given, the current factor value will be
                # added as a option to the job-script.
                script_option: --factor_a
            FactorB:
                # If substitute is given (and true), the script's {% FactorC %}
                # will be replaced with the current factor value.
                substitute: true

    MySecondJob:
        script: >
            bash my_second_script.sh --expressionWithFactors {% FactorC %}
        factors:
            FactorC:
                substitute: true

    MyThirdJob:
        script: python make_output.py -o {% results_file %}
        
    before_run:  # Optional setup.
        environment_variables:
            # Variables which will be set in the execution environment of
            # the pipeline run.
            MY_DIR: ~/my/dir/
        scripts:
            - ./a_script_to_run_before_starting.sh
            - python a_second_one.py

