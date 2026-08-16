# AI Agent Pipeline: Writer to Editor

A two-agent AI system demonstrating **agentic orchestration** — the shift from "one prompt, one answer" to specialized AI agents collaborating on a task.

## What It Does

| Agent | Role | Persona |
|-------|------|---------|
| **Agent 1: Writer** | Research & draft | Expert research writer. Prioritizes completeness and depth. |
| **Agent 2: Editor** | Critique & refine | Senior editor. Elevates content from "good" to "exceptional." |

**Flow:** `Topic → Writer → Raw Draft → Editor → Final Output`

## Tech Stack

- **Language:** Python 3.14
- **API:** Groq (OpenAI-compatible)
- **Models:** Llama 3.3 70B, Mixtral 8x7B

## Results

| Topic | Model | Raw Draft | Final Output | Expansion |
|-------|-------|-----------|--------------|-----------|
| Quantum Computing | Llama 3.3 | 7,186 chars | 9,692 chars | **+35%** |
| Sustainable Agriculture | Llama 3.3 | 6,927 chars | 10,153 chars | **+47%** |
| Sustainable Agriculture | Mixtral | 7,263 chars | 9,136 chars | **+26%** |

## What the Editor Actually Improved

Not grammar fixes. Real strategic upgrades:

| Improvement | Example |
|-------------|---------|
| **Compelling hooks** | "Imagine a world where complex problems are solved in seconds..." |
| **Specific data** | "Crop rotation increased maize yields by 20%" |
| **Concrete examples** | SwissQuantum network, CSP/EQIP programs |
| **New sections** | Future Prospects, Policy Framework |
| **Stronger conclusions** | "The time to act is now" |

## Files
ai-agent-pipeline/
├── pipeline.py              # Main pipeline (Llama 3.3)
├── Quantum_Computing_Current_State_raw.txt
├── Quantum_Computing_Current_State_final.txt
├── Sustainable_Agriculture_Practi_raw.txt
├── Sustainable_Agriculture_Practi_final.txt
├── .gitignore
└── README.md
