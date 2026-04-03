# 🔍 DeepAudit AI - Advanced Code Analysis

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**DeepAudit AI** is a professional-grade, hybrid analysis system that combines traditional **static structural analysis** with **LLM-driven semantic audits**. It detects syntax errors, structural flaws (like dead code and circular dependencies), and complex logic bugs across entire codebases.

---

## 🏗️ Architecture

The system follows a multi-phase analysis pipeline to ensure 100% accuracy in syntax while leveraging AI for deep semantic reasoning.

```mermaid
graph TD
    A[📁 Source Code] --> B[🔍 File Scanner]
    B --> C[⚙️ Static Syntax Analyzer]
    C --> D{Syntax Valid?}
    D -- ❌ No --> E[🤖 LLM Syntax Fixer]
    E --> C
    D -- ✅ Yes --> F[📊 Symbol Table & Call Graph]
    F --> G[🧠 LLM Semantic Audit]
    G --> H[🔄 Redundancy Detector]
    H --> I[🌐 Interactive HTML Report]
```

---

## 🌟 Key Features

*   ✅ **Static-First Syntax Analysis**: High-speed, 100% accurate syntax checking for Python.
*   ✅ **Structural Intelligence**: Automatic building of Symbol Tables and Call Graphs to find **Dead Code**, **Unused Variables**, and **Circular Imports**.
*   ✅ **AI-Driven Semantic Audits**: Deep logic analysis powered by models like `Qwen2.5-Coder` to find security leaks, performance issues, and edge-case errors.
*   ✅ **Auto-Fix Generation**: One-click executable patches for both syntax and semantic issues.
*   ✅ **Interactive Dashboard**: Modern, gradient-rich HTML reports summarizing all findings.

---

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Start your LLM Server (vLLM or Ollama)
Ensure you have a local model running (e.g., `Qwen2.5-Coder-7B-Instruct`).
```bash
python -m vllm.entrypoints.openai.api_server --model Qwen/Qwen2.5-Coder-7B-Instruct --port 8000
```

### 3. Run Analysis
```bash
python main.py analyze /path/to/your/code
```

---

## 📂 Project Structure

| Component | Description |
| :--- | :--- |
| `core/` | Structural analysis, Symbol Table, and Call Graph builders. |
| `analyzers/` | Static syntax, LLM bug detectors, and fix generators. |
| `llm/` | Optimized client for OpenAI-compatible local LLM servers. |
| `utils/` | HTML report generation and JSON serialization. |
| `main.py` | Interactive CLI for orchestrating the analysis pipe. |

---

## 📄 License
DeepAudit AI is released under the **MIT License**.
