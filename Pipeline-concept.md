The core of the implementation is organized around a pipeline concept that models the different stages of interpolation and analysis as a directed acyclic graph (DAG) as visualized in the figure down below. Each node in this graph represents a computational component.

<img width="1400" height="500" alt="pipeline_concept" src="https://github.com/user-attachments/assets/9575644b-75be-4d17-98ab-27bc49432d96" />

# Pipeline Configuration

A pipeline configuration defines the structure of a pipeline. Pipeline configurations are loaded from `.ini` files, which specify the components in the pipeline to be executed, their dependencies, and additional execution parameters. At minimum, a configuration file must include the following keys:
* `name`
* `supported_program_version`
* `components`
* `runs_for_component_execution_time_measurements`

The `name` key provides a descriptive identifier for the pipeline run. The `supported_program_version` specifies which version of the software the configuration is compatible with. The `components` key defines the pipeline structure as a directed acyclic graph (DAG), including all components, their execution order, and dependencies. Finally, `runs_for_component_execution_time_measurements` indicates whether components should be executed multiple times to measure execution time. For concrete examples of pipeline configurations, see the [Research](https://github.com/JannikGabler/25ST-Bachelor-Researchproject/wiki/Research) section.



# Pipeline Input

A pipeline input contains all the data used as input when executing the pipeline. The pipeline input works very similarly to the pipeline configuration and is also loaded from `.ini` files. At minimum, an input file must include the following keys:
* `data_type`
* `node_count`
* `interpolation_interval`

The `data_type` key determines the numerical type used in all computations, `node_count` sets the number of interpolation nodes to be generated, and `interpolation_interval` defines the range over which these nodes are distributed. For concrete examples of pipeline inputs, see the [Research](https://github.com/JannikGabler/25ST-Bachelor-Researchproject/wiki/Research) section.


# Pipeline Builder

The PipelineBuilder is responsible for building the pipeline’s internal structure based on the information provided in the PipelineConfiguration.
It interprets the configuration’s component definitions and dependencies and creates the corresponding directed acyclic graph (DAG) of interconnected components.

# Pipeline Manager

The Pipeline Manager is responsible for executing the pipeline that was constructed by the Pipeline Builder. It manages the order of execution based on the directed acyclic graph (DAG) defined in the pipeline configuration, ensuring that each component is executed only after all its dependencies have completed.
During execution, the manager initializes each component, validates pre- and post-conditions, measures execution times, and collects component outputs and plots. It can execute all components at once or step through them individually, while maintaining detailed execution reports for each component.