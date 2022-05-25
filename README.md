# FlowDirector

A system for directing dynamic workflows, managing real-time state, and controlling end-to-end operational execution. FlowDirector acts as the central orchestrator for complex operational sequences, enabling dynamic routing and real-time management of task states across multiple defined capabilities.

## Features

*   **Dynamic Workflow Management:** Configure and direct complex workflows in real-time, allowing for dynamic branching and routing based on operational state.
*   **Real-Time State Management:** Maintain a unified, real-time view of end-to-end operational state, session history, and task status.
*   **Capability Registry:** A centralized system for managing and registering operational capabilities and service endpoints used within the workflows.
*   **Operational Execution:** Execute end-to-end tasks by utilizing distributed runtimes and custom execution policies.
*   **Flexible Interface Design:** Provide robust user interfaces for defining worktrees, building operation requests, monitoring progress, and handling system events.
*   **Endpoint Control:** Facilitate interaction with external services and actions through custom networking and execution layers (e.g., real-time SSE and TCP interrogation).

## Architecture Overview

FlowDirector is built as a comprehensive system, combining robust backend data management, a dynamic runtime execution core, and a user-facing control layer.

The system orchestrates workflows by leveraging:

1.  **Data Layer:** Core definitions, schema constraints, and dynamic run-time state are meticulously managed and persisted via structured database operations and schema resolution logic.
2.  **Runtime Core:** Responsible for end-to-end operational execution. It uses a `runtime_executor` capable of routing processes based on capabilities.
3.  **Capability Layer:** A centrally managed registry that defines what operational services (capabilities) are available and how they can be utilized in a workflow context.
4.  **State and Session Management:** Components track real-time system status, manage user sessions, and ensure consistent state tracking during execution.

## Setup

FlowDirector is designed to be deployable within a containerized environment.

### Prerequisites

*   Node.js Environment
*   Docker (for containerized deployment)
*   Infrastructure providers (configured via `infrastructure.tf` templates)

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jbergen1231/FlowDirector.git
    cd FlowDirector
    ```

2.  **Build and Run Docker Image:**
    Using the provided `Dockerfile`, build the application image and launch the services via Docker:
    ```bash
    docker build -t flowdirector .
    docker compose up -d
    ```
    *(Assumes necessary configuration files are present, likely leveraging `dockerfile` and `infrastructure.tf` for full environment spin-up.)*

3.  **Configuration:**
    Review and adjust the infrastructure definitions (`infrastructure.tf`) if deploying to a specific cloud environment (e.g., AWS, GCP).

### Development

To run tests and build application components:

```bash
# Execute Unit and Integration Tests
npm test

# Build required artifacts and components
npm run build
```