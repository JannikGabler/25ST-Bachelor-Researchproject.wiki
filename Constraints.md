Constraints define the rules and limitations for each pipeline component.
They are specified in the component's meta information and govern what the component is allowed to modify, what attributes must exist, and how the component interacts with the pipeline data and other components.

# component_meta_info

For each individual component x within a component type in [Components](https://github.com/JannikGabler/25ST-Bachelor-Researchproject/wiki/Components), there is a dedicated `x_component_meta_info.py` file that defines the constraints specific to that particular component. Such a file consists of the following attributes: 
* `attributes_modifying`
* `attributes_allowed_to_be_overridden`
* `pre_dynamic_constraints`
* `post_dynamic_constraints`
* `static_constraints`
* `allow_multiple_executions_for_time_measurements`

The `attributes_modifying` field specifies which attributes of the PipelineData the component needs to modify, while `attributes_allowed_to_be_overridden` lists the attributes that can be overridden during execution. `pre_dynamic_constraints` define conditions that must be satisfied before the component runs, whereas `post_dynamic_constraints` ensure that the component's output meets certain requirements. `static_constraints` enforce rules independent of the pipeline data and `allow_multiple_executions_for_time_measurements` indicates whether the component can be executed multiple times to collect timing information.



# pre_dynamic_constraints

These constraints ensure that certain conditions are met before a component is executed. They validate that the pipeline has the necessary inputs and that all required data is available for the component to operate correctly. Specifically, these constraints enforce that:
* required input keys are present in the pipeline input and have non-None values,
* specified attributes exist in the _PipelineData_ or in its additional values and are properly structured for downstream usage.

These checks prevent runtime errors and ensure that each component can safely perform its computation within the pipeline.



# post_dynamic_constraints

These constraints ensure that the output produced by the component is valid and consistent with the pipeline's requirements. Specifically, they enforce that a given attribute in the output _PipelineData_:
* exists either as a standard attribute or in the additional values,
* is properly structured for downstream usage, and
* matches the expected pipeline data type.

This guarantees that components produce outputs that are compatible with subsequent stages of the pipeline.


# static_constraints

These constraints ensure the structural integrity of the pipeline and that components are correctly connected within the pipeline's directed acyclic graph (DAG). Specifically, these constraints enforce that:
* required attributes are guaranteed to be set by the component itself or by its predecessors in the pipeline,
* each component has no more than a specified maximum number of predecessors,
* each component has at least a specified minimum number of predecessors.

These checks guarantee that the pipeline is correctly structured and that components can rely on their inputs being available from other components, preventing configuration errors before execution begins.