# *System Requirements Specification (SRS)*

### *Project:* Chebyshev Polynomials with Floating-Point Numbers of Low Precision

*Authors:* Jannik Gabler, Jonathan Lippss, Hasan Tuzcu
*Institution:* University of Stuttgart
*Date:* November 2025

---

## *1. Introduction*

### *1.1 Purpose*

This document specifies the system requirements for the research software developed in the Bachelor’s Research Project Chebyshev Polynomials with Floating-Point Numbers of Low Precision.
The purpose of the software is to serve as a *reproducible experimental framework* for investigating how low-precision floating-point formats (such as float16 and bfloat16) influence the accuracy, stability, and numerical behavior of various interpolation methods, including Newton, Aitken–Neville, and barycentric formulations.

The SRS defines the system’s functionality, non-functional characteristics, input/output structure, and usage context. It is intended for academic evaluation, future maintenance, and reproducibility of the conducted experiments.

### *1.2 Scope*

The system is a *Python + JAX-based research tool* designed to:

* Perform polynomial interpolation using various node distributions and numerical precisions.
* Evaluate numerical accuracy under reduced precision.
* Generate reproducible plots and metrics for comparison.
* Support mixed-precision configurations for analysis of sensitivity in different computation phases.

The system is *not a production-ready performance library*, but an experimental environment emphasizing numerical correctness, modularity, and reproducibility.

### *1.3 Definitions and Abbreviations*

| Term               | Definition                                         |
| ------------------ | -------------------------------------------------- |
| FP                 | Floating-point                                     |
| JAX                | Just-In-Time compiled numerical library for Python |
| Node generator     | Component producing interpolation nodes            |
| Interpolation core | Component executing interpolation numerics         |
| Pipeline           | Directed acyclic graph defining computation stages |
| CI                 | Continuous Integration                             |

### *1.4 References*

Key references include:

* L. N. Trefethen, Approximation Theory and Approximation Practice (SIAM, 2013).
* N. J. Higham, “The numerical stability of barycentric Lagrange interpolation,” IMA J. Num. Anal., 2004.
* JAX and NumPy documentation (2025 versions).
* GitHub repository: [https://github.com/JannikGabler/25ST-Bachelor-Researchproject](https://github.com/JannikGabler/25ST-Bachelor-Researchproject).

---

## *2. Overall Description*

### *2.1 Product Perspective*

The software consists of a *configurable interpolation pipeline* implemented in Python, structured as a directed acyclic graph (DAG). Each pipeline node represents a computation or visualization component.

Key architectural layers:

* *Pipeline Manager* — executes the DAG according to configuration.
* *Pipeline Builder* — parses configuration and constructs component instances.
* *Components* — perform node generation, interpolation, evaluation, and plotting.

### *2.2 Product Functions*

At a high level, the system provides:

1. *Pipeline construction and execution*

   * Read configuration and input files.
   * Build and run interpolation pipelines.
2. *Node generation*

   * Produce equidistant, Chebyshev-I, or Chebyshev-II nodes.
3. *Interpolation computation*

   * Execute Newton, Aitken–Neville, barycentric I, barycentric II, and optimized Chebyshev barycentric interpolation.
4. *Evaluation*

   * Compute interpolant values and compare to analytic reference functions.
5. *Error analysis*

   * Compute absolute, relative, and floating-point error metrics.
6. *Visualization*

   * Produce plots (interpolant, absolute/relative errors, floating-point errors).
7. *Precision control*

   * Assign different FP types (float32, float16, bfloat16) per computational phase.

### *2.3 User Characteristics*

Intended users are researchers or students with knowledge of:

* Numerical analysis and interpolation theory.
* Python programming and JAX environment.
  The system assumes the user can edit configuration files and interpret numerical plots.

### *2.4 Constraints*

* Execution depends on Python 3.x and JAX with compatible hardware (GPU/TPU recommended for native 16-bit support).
* Numerical results may differ on systems without native half-precision execution.
* Performance optimization and hardware benchmarking are outside the system’s scope.

### *2.5 Assumptions and Dependencies*

* Reproducibility relies on deterministic behavior of JAX computations.
* Fractional arithmetic via fractions.Fraction is used for exact reference results.
* The GitHub repository and wiki provide installation and usage instructions.

---

## *3. System Features and Functional Requirements*

### *3.1 Pipeline Configuration and Management*

*Description:*
Users define experiments through a pipeline configuration file and an input file specifying function, interval, node count, and data types.
*Requirements:*

* FR-1.1: The system shall parse YAML/JSON pipeline configuration files.
* FR-1.2: The system shall instantiate components as a DAG based on configuration.
* FR-1.3: The system shall execute components in topological order.
* FR-1.4: The system shall support dynamic addition of custom components via Python code.

### *3.2 Node Generation*

*Requirements:*

* FR-2.1: The system shall generate nodes for:

  * Equidistant distribution
  * Chebyshev I (roots of (T_n))
  * Chebyshev II (extrema of (T_n))
* FR-2.2: Node generation shall accept interval bounds ([a,b]) and node count (n).
* FR-2.3: Generated nodes shall be representable within the chosen FP format.

### *3.3 Interpolation Methods*

*Requirements:*

* FR-3.1: The system shall provide implementations for:

  * Newton interpolation (divided differences).
  * Aitken–Neville interpolation.
  * Barycentric formula I and II.
  * Optimized barycentric formula for Chebyshev II nodes.
* FR-3.2: Methods shall be selectable at runtime via configuration.
* FR-3.3: Mixed-precision mode shall allow specifying separate data types for weight computation and evaluation.

### *3.4 Evaluation and Error Computation*

*Requirements:*

* FR-4.1: The system shall evaluate interpolants over a dense grid on ([a,b]).
* FR-4.2: The system shall compute:

  * Overall numerical error (vs. source function).
  * Floating-point error (vs. exact fractional arithmetic).
* FR-4.3: The system shall classify “significant FP error” when exceeding 10 % of the function’s total variation.

### *3.5 Visualization*

*Requirements:*

* FR-5.1: The system shall produce plots for:

  * Interpolants vs. source functions.
  * Absolute and relative errors.
  * Floating-point error distributions.
* FR-5.2: Plot components shall be configurable and exportable (e.g., PNG, PDF).
* FR-5.3: Out-of-range and NaN values shall be visually marked.

---

## *4. Non-Functional Requirements*

| Category            | Requirement                                                                     |
| ------------------- | ------------------------------------------------------------------------------- |
| *Performance*     | Designed for research accuracy; not optimized for speed.                        |
| *Reproducibility* | Deterministic execution via JAX; reproducible configs and seeds.                |
| *Modularity*      | Components loosely coupled with defined interfaces.                             |
| *Usability*       | Configuration-based interface, documented via GitHub wiki.                      |
| *Reliability*     | Verified through unit and integration tests in CI pipelines.                    |
| *Maintainability* | Version control via GitHub; modular pipeline design.                            |
| *Portability*     | Compatible with Linux, Windows, macOS environments supporting Python 3 and JAX. |
| *Documentation*   | Comprehensive wiki with experiment examples and methodology.                    |

---

## *5. System Architecture*

### *5.1 Architectural Overview*

The system follows a *pipeline architecture*:


InputComponent → NodeGenerator → InterpolationCore → EvaluationComponent → PlottingComponent


Each component:

* Implements a defined interface.
* Can be replaced or extended independently.
* Exchanges data via JAX arrays with defined precision.

### *5.2 Major Components*

| Component               | Function                                 |
| ----------------------- | ---------------------------------------- |
| *PipelineBuilder*     | Parses configuration and constructs DAG. |
| *PipelineManager*     | Executes pipeline and manages data flow. |
| *NodeGenerator*       | Creates node distributions.              |
| *InterpolationCore*   | Executes interpolation numerics.         |
| *EvaluationComponent* | Evaluates interpolants, computes errors. |
| *PlottingComponent*   | Visualizes results.                      |

---

## *6. External Interface Requirements*

### *6.1 User Interface*

* CLI-based execution via Python script.
* Parameters provided through configuration files.
* Output: textual logs, numerical data files, and plots.

### *6.2 Software Interfaces*

* Python 3.x, JAX, NumPy, Matplotlib, and fractions library.
* YAML/JSON configuration parser.
* GitHub CI integration for automated testing.

### *6.3 Hardware Interfaces*

* CPU execution supported; GPU/TPU optional for native 16-bit arithmetic.

---

## *7. Verification and Validation*

* *Unit testing:* Verification of core interpolation routines.
* *Integration testing:* Ensuring correct data flow through pipeline stages.
* *Black-box validation:* Comparing numerical outputs against analytic or high-precision reference.
* *CI testing:* Automated on each commit to ensure reproducibility and correctness.

---

## *8. Future Work and Extensions*

Possible extensions include:

* Native hardware benchmarking for half-precision performance.
* Adaptive precision control based on local numerical sensitivity.
* Support for additional interpolation or approximation schemes.
* Graphical user interface for experiment configuration.

---

## *9. Appendices*

* *Repository:* [GitHub Project](https://github.com/JannikGabler/25ST-Bachelor-Researchproject)
* *Documentation:* [Project Wiki](https://github.com/JannikGabler/25ST-Bachelor-Researchproject/wiki)
* *License:* Open-source for academic and research purposes.