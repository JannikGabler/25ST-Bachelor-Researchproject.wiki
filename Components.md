All components described below form the building blocks of the pipeline.
As described in [Pipeline concept](https://github.com/JannikGabler/25ST-Bachelor-Researchproject/wiki/Pipeline-concept), the implementation is structured around a directed acyclic graph (DAG), where each node represents a computational component performing a specific stage of the interpolation or analysis process. 
Together, these components define the data flow and execution order, from input preparation and node generation to interpolation, evaluation, and plotting.

# input_components

The input components in our program are the following:
* `base_input_pipeline_component.py`
* `function_callable_input_component.py`
* `function_expression_input_component.py`
* `interpolation_values_input_component.py`
* `piecewise_function_expression_input_component.py`

Input components represent the entry point of the pipeline.
Their primary purpose is to collect, prepare, and transfer all input data required for the interpolation process into the shared pipeline data structure.
Depending on the specific type, they may initialize basic configuration values, attach callable functions, or convert symbolic function expressions into compilable representations.
In doing so, they ensure that all subsequent components in the pipeline have access to the correctly structured and type-consistent input information.


# node_generators

The node generators in our program are the following:
* `equidistant_node_generator.py`
* `first_type_chebyshev_node.generator.py`
* `second_type_chebyshev_node.generator.py`

Node generator components are responsible for creating the interpolation nodes that serve as the foundation for all subsequent numerical computations within the pipeline.
Depending on the specific implementation, they generate either equidistant nodes or Chebyshev nodes of the first or second type across a user-defined interval.
Each generator stores these nodes in the shared pipeline data structure, ensuring consistent data types for later interpolation and evaluation steps.



# interpolation_cores

The interpolation cores in our program are the following:
* `aiken_neville_interpolation_core.py`
* `barycentric_first_interpolation_core.py`
* `barycentric_second_interpolation_core.py`
* `barycentric_second_chebyshev_interpolation_core.py`
* `chebyshev_interpolation_matrix_core.py`
* `newton_interpolation_core.py`

Interpolation core components form the computational heart of the pipeline.
Their main responsibility is to construct the actual interpolant based on the nodes and function values provided by earlier components.
Each interpolation core implements a specific interpolation method — such as Newton, Aitken–Neville, or Barycentric interpolation — and computes the corresponding coefficients or weights.
The resulting interpolant objects are then attached to the shared pipeline data, enabling later components to perform further different steps.



# evaluation_components

The evaluation components in our program are the following:
* `aitken_neville_evaluator.py`
* `interpolant_evaluator.py`
* `interpolation_values_evaluator.py`

Evaluation components are responsible for computing numerical values from functions and interpolants within the pipeline.
They take the interpolants or original functions produced by preceding components and evaluate them at specified nodes or arbitrary evaluation points.
Depending on the specific evaluator type, these components can compute interpolation values, interpolant evaluations, or Aitken–Neville-specific results.
The computed values are then written back into the shared pipeline data, making them available for subsequent steps.



# plotting_components

The plotting components in our program are the following:
* `absolute_error_plot_component.py`
* `absolute_round_off_error_plot_component.py`
* `relative_error_plot_component.py`
* `relative_round_off_error_plot_component.py`
* `interpolant_evaluation_plot_component.py`
* `interpolant_plot_component.py`

Plotting components generate visual representations of the pipeline’s results.
They can produce plots for interpolants, interpolation errors (absolute or relative), round-off errors, or evaluation points, depending on the specific component.
Each plot component reads the processed pipeline data and uses dedicated utility and configuration classes to standardize figure layout, labels, and styling.
These components provide graphical insights into the numerical behavior of the interpolation methods, while leaving the underlying data unchanged.