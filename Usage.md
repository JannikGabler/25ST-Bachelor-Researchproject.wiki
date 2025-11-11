This section describes how to execute the interpolation pipeline using the command-line interface.
The CLI serves as the main entry point to build, configure, execute, and analyze interpolation pipelines defined by configuration files.

# Basic Usage

The pipeline can be started by specifying a directory that contains both configuration and input files:

```bash
python cli.py <PATH_TO_PIPELINE_DIRECTORY>
```

or equivalently:

```bash
python cli.py -d <PATH_TO_PIPELINE_DIRECTORY>
```

A valid pipeline directory must include the following files:

- pipeline_configuration.ini
- pipeline_input.ini

Optional Python files may also be placed in the same directory.
These can be dynamically loaded to extend functionality, for example to add custom interpolation methods, node generators, or plotting components.

During execution, the CLI performs the following steps:
1. Parse and validate all command-line arguments.
2. Display a security prompt to confirm the execution of user-provided files.
3. Load and parse the configuration and input files.
4. Set up internal logic and build the pipeline.
5. Execute the pipeline and its components.
6. Print component results and a summary report to the console.
7. Store all outputs to disk in the default `output/` directory.

# Running with Explicit File Paths

Instead of providing a directory, the CLI can be executed by directly specifying the configuration and input files:

```bash
python cli.py -pc path/to/pipeline_configuration.ini -pi path/to/pipeline_input.ini
```

Both files must be provided when using this option.
This mode is useful if the configuration and input are stored in different locations or if a directory structure is not required.

# Command Line Arguments

| Short | Long Form | Description |
| - | - | - |
| `<PATH>` | - | Positional argument. Path to a pipeline directory containing both `.ini` files. |
| `-d` | `--directory` | Explicitly specify a pipeline directory. Equivalent to the positional argument. |
| `-pc` | `--pipeline-config` | Path to a pipeline configuration file (`.ini`). |
| `-pi` | `--pipeline-input` | Path to a pipeline input file (`.ini`). |
| `-st` | `--skip-trust-warning` | Skips the security prompt. Only recommended for trusted sources. |

Example command using explicit file paths and skipping the trust prompt:
```bash
python cli.py -pc configs/pipeline_configuration.ini -pi configs/pipeline_input.ini --skip-trust-warning
```

# Output Structure

After successful execution, the CLI stores all results in the following directory:

```dir
output/<timestamped_run_directory>/
```

Each run directory typically contains:

- Execution reports for each pipeline component
- Numerical result files
- Generated plots and figures

A formatted summary report is also displayed in the terminal after the run completes.

# Security Warning

When a pipeline directory is executed, Python code contained within the directory may be dynamically loaded and executed.
To prevent accidental execution of untrusted code, the CLI issues a security prompt similar to the following:

```text
Loading custom pipelines may execute arbitrary code.
Only load files and directories from trusted sources!
Would you like to proceed? [Y/n]
```

Confirm with Y to continue or n to abort.
The prompt can be bypassed with the `--skip-trust-warning` flag, which should only be used for trusted, locally developed pipelines.

# Example Workflow
1. Clone the repository:
```bash
git clone https://github.com/JannikGabler/25ST-Bachelor-Researchproject.git
cd 25ST-Bachelor-Researchproject
```
2. Navigate to the desired pipeline directory (for example `examples/chebyshev_pipeline`).
3. Execute the CLI:
```bash
python cli.py examples/chebyshev_pipeline
```
4. After execution, review the console output and inspect the generated results in the `output/` directory.