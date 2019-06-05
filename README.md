# TaskOrchestrationVisualizer

A comprehensive system for orchestrating workflows, running tasks, and visualizing contextual data flows in a visual environment.

## Description

TaskOrchestrationVisualizer is a sophisticated platform designed to manage complex, multi-step workflows. It provides a visual interface where users can define, execute, and monitor task chains, enabling a clear, contextual understanding of data movement and process execution.

The system integrates workflow orchestration logic with advanced data visualization, allowing developers and operators to observe the entire lifecycle of a task, from initiation through execution and approval.

### Key Features

*   **Workflow Orchestration:** Define and manage complex task workflows, including task execution and conditional routing.
*   **Visual Data Flow Visualization:** Display contextual data flows graphically, providing an intuitive view of how data moves through the orchestrated tasks.
*   **Task Management:** Tools to run specific tasks, handle approvals, and manage worker uploads.
*   **Contextual Testing:** Mechanisms for testing and validating task contexts before execution.
*   **Configuration Management:** Centralized settings provider for system configuration and user preferences.
*   **Visualization Controls:** Advanced charting capabilities (e.g., radar grids, circle charts) to present performance and flow metrics visually.

## Setup and Installation

Due to the nature of this project, the environment setup typically involves dependency installation and configuration of the backend API routes.

### Prerequisites

*   Node.js and npm/yarn
*   A working database connection (implied by `settings_provider.tsx` and data management).

### Installation Steps

1.  **Clone the Repository:**
    ```bash
    git clone [repository-url]
    cd TaskOrchestrationVisualizer
    ```

2.  **Install Dependencies:**
    ```bash
    npm install
    # or
    yarn install
    ```

3.  **Environment Configuration:**
    Configure environment variables necessary for connecting to external services, defining API routes, and setting up necessary system parameters (e.g., Istio gateway setup, port forwards).

4.  **Run the Application:**
    The application is typically run via the main entry point, which initializes the visual editor and backend services. (Specific run commands depend on the main configuration, typically defined in `package.json`).

## System Architecture Overview

The system is built around a layered architecture, connecting the front-end visualization layer with the backend orchestration logic.

*   **Data Layer (`schema_types.ts`, `settings_provider.tsx`):** Defines the structure for tasks, workflows, and system settings.
*   **Orchestration Layer (`run_task_tool.ts`, `approvals.ts`, `context_testing.ts`):** Handles the core logic of task execution, state management, and approval workflows.
*   **API Layer (`api_route.ts`):** Provides endpoints for the frontend to interact with the orchestration system.
*   **Visualization Layer (`visual_editor.tsx`, chart files):** Renders the workflow structure and data flows in a visual manner.
*   **Infrastructure Integration (`istio_gateway_renderer.tsx`, `port_forwards_section.tsx`):** Integrates with underlying network or container orchestration layers to manage task execution environments.