# runscope

A framework for executing and validating large-scale model architectures, focusing on robust testing, execution sandboxes, and performance monitoring of agent workflows.

Runscope provides the infrastructure needed to reliably execute complex, large-scale model pipelines and agent workflows. It integrates features for performance monitoring, cost control, secure execution sandboxing, and comprehensive result validation, making it ideal for rigorous testing and deployment of agentic systems.

## Features

*   **Execution Sandbox:** Secure execution environments to run agent workflows, ensuring isolation and stability.
*   **Performance Monitoring:** Tools to track execution time, resource utilization, and cost monitoring of model lifecycles.
*   **Workflow Validation:** Mechanisms to execute model architectures and validate the correctness and integrity of agent outputs against specified rules.
*   **Model & Configuration Management:** Tools for resolving assembly specifications, managing model configurations, and orchestrating complex processing steps.
*   **Provider Integration:** Connectors to external services, such as AWS, for scalable execution and resource management.
*   **Data & State Handling:** Components for processing structured data, handling prompt/response streams, labeling results, and managing conversation history (state).

## Getting Started

### Prerequisites

Ensure you have Python and related dependencies installed for all core components. Installation should be handled via `package.json`.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/hsignet927/runscope.git
    cd runscope
    ```

2.  **Install dependencies:**
    (Install dependencies using the defined package file, typically)
    ```bash
    npm install
    # or equivalent package installation command
    ```

### Running the Framework

Execution management involves initiating an agent or model workflow using the CLI entry points, alongside configuring the necessary environment and execution parameters defined in configuration files and model configurations.

## Core Components Overview

The repository is organized around specialized modules for execution, monitoring, and validation:

*   **`src/core`**: Houses the core logic for workflow execution and resolution, including the solver (`assembly_spec_resolver.py`), VM architecture integration (`smolvm_architecture`), and shared utilities.
*   **`src/api`**: Defines interfaces for server communication and orchestrating requests, such as the MCP Server (`mcp_server.py`).
*   **`src/cost_monitor` & `src/utils`**: Dedicated services for tracking operational costs and providing helper functions for cross-module functionality.
*   **Execution Sandbox**: Mechanisms are provided for securely executing jobs, often through container isolation (e.g., via Podman).
*   **Testing Suite**: Extensive unit and integration tests validate every stage of the execution flow, including prompt integration, data extraction logic, performance measurement, and state tracking.