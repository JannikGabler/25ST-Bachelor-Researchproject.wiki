# input_components

The input components in our program are the following components:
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

The node generators in our program are the following:
* equidistant_node_generator.py
* first_type_chebyshev_node.generator.py
* second_type_chebyshev_node.generator.py

Node generator components are responsible for creating the interpolation nodes that serve as the foundation for all subsequent numerical computations within the pipeline.
Depending on the specific implementation, they generate either equidistant nodes or Chebyshev nodes of the first or second type across a user-defined interval.
Each generator uses compiled JAX functions to efficiently compute and store these nodes in the shared pipeline data structure, ensuring consistent data types for later interpolation and evaluation steps.



# interpolation_cores

The interpolation cores in our program are the following:
* aiken_neville_interpolation_core.py
* barycentric_first_interpolation_core.py
* barycentric_second_interpolation_core.py
* barycentric_second_chebyshev_interpolation_core.py
* chebyshev_interpolation_matrix_core.py
* newton_interpolation_core.py

Interpolation core components form the computational heart of the pipeline.
Their main responsibility is to construct the actual interpolant based on the nodes and function values provided by earlier components.
Each interpolation core implements a specific interpolation method — such as Newton, Aitken–Neville, or Barycentric interpolation — and computes the corresponding coefficients or weights.
The resulting interpolant objects are then attached to the shared pipeline data, enabling later components to perform further different steps.