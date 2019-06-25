A configuration file that defines the pipeline to optimize needs to be supplied to *doepipeline* at runtime. The config file is written in YAML.

Following key-value pairs are required in the config file:

* [design](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#design)
* [result_file](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#results_file)
* [working_directory](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#working_directory)
* [pipeline](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#pipeline)
* [<pipeline step\>](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#job-name)


<!--* [before_run](https://github.com/clicumu/doepipeline/wiki/Detailed-information-about-configuration#before_run) -->

<!--`constants` are optional. Key-value pairs of constants accessible for substitution. Keys written in upper-case are interpreted as directories and can be used for path-substitution. -->

### Specifying factors within pipeline steps

*doepipeline* uses a simple templating system for substituting factors and other values into scripts. Factors that should be  substituted is wrapped in `{% ... %}`.

Factors are substituted using their names specified in the design. For example, if the value of `FactorA` should be passed as an argument to `my_script.sh`, the script specified in the pipeline step should be written as `my_script.sh {% FactorA %}` - *doepipeline* will then substitute the template with the value of the factor according to the experimental design.

<!-- Special tags available for substitions are:
* {% results_file %}: Will substitute the tag with the results-file for the current experiment.
* Other constants specified under `constants` not written in capital letters. -->

<!-- Path-substitutions can be used to use files available during the current iteration
or other special directories. Values for path-substitution are indicated by capital letters
and are used as following `{% DIRNAME filename %}`. This will substitute the tag with `DIRNAME/filename`. 
Special paths available are:
* `BASEDIR`: Path to the root working-directory, i.e. `working_directory`.
* `WORKDIR`: Path to the current iterations working-directory.
* Other constants specified under `constants` written in capital letters. -->

## Example configuration file

    design:
        # The type of design to use.
        type: ccf

        factors:
            # Specify each factor that you wish to use in the optimization.
            # Change the names to your liking.
            FactorA:
                min: 0.0                # Global minimum value.
                max: 40.0               # Global maximum value.
                low_init: 0.0           # Initial low setting.
                high_init: 20.0         # Initial high value.
                type: quantitative      # The type of factor.

            FactorB:
                min: 0
                max: 10
                low_init: 3
                high_init: 7
                type: ordinal

            FactorC:
                # For a categorical (qualitative) factor, 
                # specify the different categories like this:
                values:
                  - 'stringent_filter'
                  - 'lenient_filter'
                  - 'no_filter'
                type: categorical

        responses:
            # Specify each response that you wish to use in the optimization.
            # Change the names to your liking.
            ResponseA:
                criterion: maximize     # Maximize/minimize


    # File where final results are written.
    results_file: my_results.txt


    # The working directory where all run files will be written.
    working_directory: ~/my_work_directory


    pipeline:
        # Specifies order of pipeline steps/jobs.
        # These names must match the job-names below.
        - MyFirstJob
        - MySecondJob
        - MyThirdJob


    MyFirstJob:
        # The script that will be executed is specified here.
        script: >
            bash my_first_script.sh --parameter {% FactorA %}

        factors:
            # The factors must match the factors in the design section above.
            FactorA:
                substitute: true


    MySecondJob:
        # The script can be multi-line. First activate a conda environment, 
        # then execute my_program.
        script: >
            activate my_conda_env && \
            my_program \
                --parameter1 {% FactorB %} \
                --parameter2 {% FactorC}

        factors:
            FactorB:
                substitute: true
            FactorC:
                substitute: true

        # This pipeline step should be run through SLURM.
        # Set the slurm parameters as you would otherwise do.
        slurm:
            A: <PROJECT>
            c: 2
            t: 00:40:00
            o: second_job_slurm.out
            e: second_job_slurm.error


    MyThirdJob:
        # Make sure to save the response to the results_file.
        script: >
            python make_output.py -o {% results_file %}

<!--FactorA:
    # If script_option is given, the current factor value will be
    # added as a option to the job-script.
    script_option: --factor_a -->

<!-- before_run:  # Optional setup.
        environment_variables:
            # Variables which will be set in the execution environment of
            # the pipeline run.
            MY_DIR: ~/my/dir/
        scripts:
            - ./a_script_to_run_before_starting.sh
            - python a_second_one.py -->
