# Adding Temporal to Your Gen-AI Application Tutorial

This repository demonstrates how to build a durable AI application using Temporal workflows. The application generates research reports by making LLM calls and creating PDF documents with built-in fault tolerance and observability.

## Overview

This project creates a research report generator that:
- Accepts a research topic or question from the user
- Uses an LLM to generate comprehensive research content
- Creates a PDF report from the generated content
- Leverages Temporal workflows for durability and reliability

## Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.13+** - [Download Python](https://www.python.org/downloads/)
- **uv** - Python package manager - [Install uv](https://docs.astral.sh/uv/getting-started/installation/)
- **Temporal CLI** - For running the Temporal development server - [Install Temporal CLI](https://docs.temporal.io/cli)
- **OpenAI API Key** - Get one from [OpenAI Platform](https://platform.openai.com/api-keys)

## Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd edu-durable-ai-tutorial-template
```

### 2. Install Dependencies

Use `uv` to install all required dependencies:

```bash
make install
```

Or manually:

```bash
uv sync
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```bash
touch .env
```

Add your LLM API key to the `.env` file:

```env
LLM_API_KEY=your-openai-api-key-here
LLM_MODEL=openai/gpt-4o
```

You can use other LLM providers supported by LiteLLM by changing the `LLM_MODEL` variable.

## Running the Application

You have two options for running the application:

### Option 1: Run Everything at Once (Recommended for Quick Start)

This command starts the Temporal server, worker, and client in sequence:

```bash
make run
```

This will:
1. Start the Temporal development server in the background
2. Start the worker process
3. Launch the client and prompt you for a research topic
4. Clean up processes when complete

### Option 2: Run Components Separately (Recommended for Development)

For better control and debugging, run each component in a separate terminal:

**Terminal 1 - Start Temporal Server:**
```bash
make temporal-start
```

**Terminal 2 - Start the Worker:**
```bash
make worker
```

**Terminal 3 - Run the Client:**
```bash
make client
```

When prompted, enter your research topic or press Enter to use the default topic.

## Viewing the Temporal UI

Once the Temporal server is running, you can access the Temporal Web UI to monitor your workflows:

1. Open your browser and navigate to: **http://localhost:8233**
2. You'll see the Temporal Web UI dashboard
3. Click on "Workflows" to see all workflow executions
4. Click on a specific workflow to view:
   - Workflow execution history
   - Activity logs and results
   - Retry attempts
   - Input and output data
   - Event history timeline

The UI provides complete visibility into your workflow execution, making it easy to understand what's happening and debug any issues.

## Output

Generated research reports are saved as PDF files in the `reports/` directory. Each report includes:
- A formatted title
- The generated research content
- Professional styling

## Project Structure

```
.
├── temporal/
│   ├── __init__.py
│   ├── activities.py      # Activity definitions (LLM calls, PDF generation)
│   ├── client.py          # Client to start workflows
│   ├── models.py          # Data models for workflow inputs
│   ├── worker.py          # Worker that executes workflows
│   └── workflow.py        # Workflow definition
├── .env                   # Environment variables (create this)
├── .gitignore
├── Makefile              # Convenient commands
├── pyproject.toml        # Project dependencies
├── README.md
└── uv.lock              # Dependency lock file
```

## Available Make Commands

- `make help` - Display all available commands
- `make install` - Install project dependencies
- `make temporal-start` - Start Temporal development server
- `make temporal-stop` - Stop Temporal development server
- `make worker` - Run the Temporal worker
- `make client` - Run the client to start a workflow
- `make run` - Start everything (server, worker, client)
- `make clean` - Clean up generated files and logs

## Cleaning Up

To stop the Temporal server if running in the background:

```bash
make temporal-stop
```

To remove generated files and logs:

```bash
make clean
```

## Tutorial Reference

This repository contains the code for the [Adding Durability to AI Applications with Temporal](https://learn.temporal.io/tutorials/ai/building-durable-ai-applications/durable-ai-with-temporal/) tutorial. Please reference that tutorial for detailed explanations of how the code works.

## GitHub Codespaces

You can launch an exercise environment for this tutorial using GitHub Codespaces by following [this](codespaces.md) walkthrough.

## Troubleshooting

**Issue: "Temporal server not running" error**
- Solution: Make sure the Temporal server is started with `make temporal-start`

**Issue: "Worker not connected" error**
- Solution: Ensure the worker is running with `make worker` and the Temporal server is accessible

**Issue: LLM API errors**
- Solution: Verify your `LLM_API_KEY` is correctly set in the `.env` file and has sufficient credits

**Issue: PDF generation fails**
- Solution: Check that the `reports/` directory has write permissions

## License

[Add your license here]
