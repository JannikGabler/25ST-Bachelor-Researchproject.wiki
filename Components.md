# input_components

The input components in our programm are the following components:
* base_input_pipeline_component.py
* function_callable_input_component.py
* function_expression_input_component.py
* interpolation_values_input_component.py
* piecewise_function_expression_input_component.py

Input components represent the entry point of the pipeline.
Their primary purpose is to collect, prepare, and transfer all input data required for the interpolation process into the shared pipeline data structure.
Depending on the specific type, they may initialize basic configuration values, attach callable functions, or convert symbolic function expressions into compilable representations.
In doing so, they ensure that all subsequent components in the pipeline have access to the correctly structured and type-consistent input information.

# node_generators
