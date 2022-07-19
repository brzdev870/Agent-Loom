# Agent-Loom

**Framework for managing complex agent workflows, content inference, and sequence validation.**

Agent-Loom is a specialized framework designed to architect, manage, and execute intricate, multi-step agent workflows. It provides the necessary structure for managing complex interactions between components, handling content inference, verifying the validity of executed sequences, and ensuring safe, traceable processing through integrated validation and safety pipelines.

## Features

*   **Agent Workflow Management:** Provides core components (like the `orbit_engine` and `buddy_event_bus`) to define, track, and orchestrate complex agent workflows.
*   **Content Inference & Processing:** Includes processors designed to analyze and translate content streams (e.g., `doctree_translator`, `storyboard_processor`).
*   **Entity Reranking:** Features services dedicated to analyzing and refining content relevance based on entity confidence (e.g., `entity_confidence_reranker`).
*   **Network Interaction:** Facilitates outward system communication via modular provider adapters (`provider_adapter`, `htcondor_launcher`).
*   **Safety and Validation:** Integrates a robust safety pipeline (`safety_pipeline`) and extensive testing suites to ensure the operational integrity and correctness of agent actions.
*   **Modular Configuration:** Utilizes structured configuration files (`module_config.toml`, `zero_native.toml`) for managing agent modules and environment setup.

## Setup and Installation

### Prerequisites

*   Docker is required to build and run the primary environment.

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/brzdev870/Agent-Loom.git
    cd Agent-Loom
    ```

2.  **Build the Environment:** Use the provided Dockerfile to spin up the Agent-Loom environment, which includes all necessary runtime components and dependencies.
    ```bash
    docker build -t agent-loom .
    ```

3.  **Run Agent-Loom:** Execute the Docker container. Specific agent configurations must be placed in the configuration directories:
    ```bash
    docker run --rm -v $(pwd)/module_config.toml:/app/module_config.toml -v $(pwd)/zero_native.toml:/app/zero_native.toml agent-loom
    ```

### Configuration

Agent-Loom functionality is heavily parameterized by configuration files located at the root:

*   `module_config.toml`: Defines operational settings for various modules and agent configurations.
*   `zero_native.toml`: Stores settings related to native interfacing and system zero-state definitions.

## Directory Structure

| Path | Description |
| :--- | :--- |
| `src/` | Contains all core source code logic for the framework. |
| `src/core/` | Essential foundational components including the operational engine, event bus, and core agent functionalities. |
| `src/process/` | Modules responsible for workflow execution, content manipulation, and sequence processing. |
| `src/network/` | Adapters responsible for communication with external providers and launchers. |
| `src/utils/` | Helper functions providing utilities for decoding, exception handling, diagnostics, typing, and module composition. |
| `tests/` | Comprehensive suite of tests verifying the correctness, safety, and functionality of all core mechanisms. |
| `operator_workflow_documentation` | Documentation for understanding advanced workflow specifications. |
| `agent_runtime_config.py` | Runtime configuration file detailing environment settings for the running agent. |
| `dockerfile` | Dockerfile used for building the reproducible runtime environment. |