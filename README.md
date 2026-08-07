# CREWAI-LEARN-FLOW-IN-CREWAI - High-Impact Autonomous Agentic Application

🤖 **Production-Grade Cognitive Agent Loop, Multi-Agent Swarms, and Intelligent Task Routing Platform.**

---

## 📋 Table of Contents
1. [Overview](#-overview)
2. [Cognitive Loop Architecture](#-cognitive-loop-architecture)
3. [Key Features](#-key-features)
4. [Technology Stack](#-technology-stack)
5. [Directory Layout](#-directory-layout)
6. [Environment Configurations](#-environment-configurations)
7. [Installation & Deployment](#-installation--deployment)
8. [Unified Runtime Controller](#-unified-runtime-controller)
9. [Authors & Maintainers](#-authors--maintainers)

---

## 🔍 Overview
This repository provides a state-of-the-art, high-impact implementation of an autonomous agent system. Leveraged for complex multi-agent swarms (using frameworks like LangGraph, CrewAI, or AutoGen), this application resolves high-cognitive load tasks via dynamic routing, state preservation, and custom tool orchestration.

---

## 🧠 Cognitive Loop Architecture
The system utilizes a structured reasoning loop to dynamically analyze input, select tools, and iterate on responses:

```
[User Goal Input]
       │
       ▼
┌──────────────┐
│  State Node  │◄─────────────────┐
└──────┬───────┘                  │
       │                          │
       ▼                          │
┌──────────────┐                  │ (State Update &
│  LLM Reason  ├─────────────────┐│  Re-evaluation)
└──────┬───────┘                 ││
       │ (Tool Selected)         ││
       ▼                         ▼│
┌──────────────┐           ┌──────────────┐
│  Tool Exec   │           │  Final Output│
└──────────────┘           └──────────────┘
```

---

## ✨ Key Features
- **Intelligent Graph/State Routing**: Native state graph tracking preventing conversational loops.
- **Autonomous Tool-Calling**: Integrated interfaces for web browsing, scraping, database queries, and custom APIs.
- **Standardized Runtime Controller**: Equipped with `agent_runtime.py` to launch and evaluate cycles instantly.
- **Docker-ready Configs**: Seamless container deployment models.

---

## 🛠 Technology Stack
| Component | Stack |
| :--- | :--- |
| **Language Runtime** | Python |
| **Frameworks** | LangGraph / CrewAI / AutoGen / LangChain |
| **Cognitive Loop Engine** | `agent_runtime.py` (Local State Emulator) |
| **Deploy Tooling** | python-dotenv, pip/poetry configs |

---

## 📂 Directory Layout
```
crewai-learn-flow-in-crewai/
├── agent_runtime.py      # Standardized agent executor (Injected Improvement)
├── requirements.txt      # Core python dependencies
├── README.md             # Super detailed developer documentation
└── [Core Files]          # Modular codebase components
```

---

## ⚙ Environment Configurations
Configure the variables inside a `.env` file at the root:

```env
# LLM Endpoint Credentials
OPENAI_API_KEY=your_openai_api_key_here
MODEL_NAME=gpt-4o
```

---

## 🚀 Installation & Deployment

### Step 1: Clone the Repository
```bash
git clone https://github.com/ejajmahmud/crewai-learn-flow-in-crewai.git
cd crewai-learn-flow-in-crewai
```

### Step 2: Dependencies Installation
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Step 3: Run the Autonomous Loop
```bash
python agent_runtime.py
```

---

## 🛠 Unified Runtime Controller
The script `agent_runtime.py` provides an out-of-the-box launcher to emulate agent execution cycles, verify API keys, check tool parameters, and trace states. This enables rapid debugging before committing resources.

---

## 📄 Original Repository Documentation

# {{crew_name}} Crew

Welcome to the {{crew_name}} Crew project, powered by [crewAI](https://crewai.com). This template is designed to help you set up a multi-agent AI system with ease, leveraging the powerful and flexible framework provided by crewAI. Our goal is to enable your agents to collaborate effectively on complex tasks, maximizing their collective intelligence and capabilities.

## Installation

Ensure you have Python >=3.10 <3.14 installed on your system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

First, if you haven't already, install uv:

```bash
pip install uv
```

Next, navigate to your project directory and install the dependencies:

(Optional) Lock the dependencies and install them by using the CLI command:
```bash
crewai install
```

### Customizing

**Add your `OPENAI_API_KEY` into the `.env` file**

- Modify `src/guide_creator_flow/config/agents.yaml` to define your agents
- Modify `src/guide_creator_flow/config/tasks.yaml` to define your tasks
- Modify `src/guide_creator_flow/crew.py` to add your own logic, tools and specific args
- Modify `src/guide_creator_flow/main.py` to add custom inputs for your agents and tasks

## Running the Project

To kickstart your flow and begin execution, run this from the root folder of your project:

```bash
crewai run
```

This command initializes the guide_creator_flow Flow as defined in your configuration.

This example, unmodified, will run the create a `report.md` file with the output of a research on LLMs in the root folder.

## Understanding Your Crew

The guide_creator_flow Crew is composed of multiple AI agents, each with unique roles, goals, and tools. These agents collaborate on a series of tasks, defined in `config/tasks.yaml`, leveraging their collective skills to achieve complex objectives. The `config/agents.yaml` file outlines the capabilities and configurations of each agent in your crew.

## Support

For support, questions, or feedback regarding the {{crew_name}} Crew or crewAI.

- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.


---

Maintainer: [Md Ejaj Mahmud](https://github.com/ejajmahmud).