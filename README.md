# Kiro Interactive Playbook: Environment Setup Guide

This guide explains how to set up the interactive environment to run the onboarding agent playbook ([kiro_onboarding_presentation.md](file:///home/mnanos/kiro_interactive/kiro_onboarding_presentation.md)).

The playbook uses **Runme** to make markdown code blocks executable, allowing you to run setups, generate configurations, and launch CLI commands directly from the documentation.

---

## 💻 1. VS Code Setup (Recommended)

To run the playbook inside VS Code with a notebook-like interface:

1. **Install the Runme Extension**:
   * Open the Extensions view (`Ctrl+Shift+X` or `Cmd+Shift+X`).
   * Search for **Runme** (by Stateful) and click **Install**.
2. **Open the Playbook**:
   * Open [kiro_onboarding_presentation.md](file:///home/mnanos/kiro_interactive/kiro_onboarding_presentation.md) in VS Code.
   * Click **Open with Runme** at the top right of the editor (or right-click the file and select *Open With...* -> *Runme Notebook*).
3. **Execute Commands**:
   * Click the **Run** (Play) button next to any code block to execute it interactively.

---

## 🐧 2. WSL & Linux / Bash CLI Setup

If you prefer working entirely in the terminal, you can install the `runme` CLI.

### Installation
Choose one of the following installation methods:

* **Using curl (Linux/WSL/macOS)**:
  ```bash
  curl -sSf https://runme.dev/install.sh | sh
  ```
  *(Make sure to move the downloaded binary to your PATH, e.g., `sudo mv bin/runme /usr/local/bin/`)*

* **Using npm**:
  ```bash
  npm install -g @stateful/runme
  ```

* **Using Homebrew**:
  ```bash
  brew install runme
  ```

### Running the Playbook in Terminal
Once the CLI is installed, navigate to the directory and run:

1. **Interactive TUI Mode**:
   ```bash
   runme run
   ```
   This opens an interactive terminal UI listing all named tasks (e.g., `create-agent-dir`, `generate-agent-config`) where you can select and run them using arrow keys.

2. **Direct Command Execution**:
   You can run specific tasks directly by name:
   ```bash
   runme run create-agent-dir
   runme run generate-agent-config
   ```

## 🔑 Prerequisites for Kiro CLI
The last steps of the playbook run commands using `kiro-cli`. Make sure you have the Kiro toolchain installed or active in your environment before executing those blocks.

### Setting up Python venv for Kiro CLI
To run the Kiro CLI commands within the playbook, set up your Python virtual environment:

1. **Create and Activate venv**:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
2. **Install Kiro CLI toolchain**:
   If you have the Kiro CLI package locally, install it in editable mode:
   ```bash
   pip install -e /path/to/kiro_credit_router_project
   ```
3. **Verify Installation**:
   Ensure `kiro-cli` is accessible in the active terminal session:
   ```bash
   kiro-cli --help
   ```
