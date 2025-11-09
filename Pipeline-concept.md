<img width="1400" height="500" alt="pipeline_concept" src="https://github.com/user-attachments/assets/9575644b-75be-4d17-98ab-27bc49432d96" />

# Pipeline Configuration

A pipeline configuration defines the structure of a pipeline. Pipeline configurations are loaded from `.ini` files, which specify the components in the pipeline to be executed, their dependencies, and additional execution parameters. At minimum, a configuration file must include the following keys:
* `name`
* `supported_program_version`
* `components`
* `runs_for_component_execution_time_measurements`
