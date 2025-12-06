# Poetiq ARC-AGI Solver Analysis

This document provides a deep analysis of the Poetiq ARC-AGI solver codebase, methodology, and actionable insights for applying these techniques to other domains.

## 1. High-Level Methodology

The Poetiq solver uses a **Test-Time Training (TTT) / Iterative Refinement** approach wrapped in an **Ensemble** strategy. Instead of training a model to solve ARC tasks, it uses a frozen LLM (Gemini/OpenAI) as a reasoning engine to *write code* that solves the task.

### Core Logic: The Loop
The "superintelligence" claims come from a specific feedback loop:
1.  **Hypothesize**: The LLM analyzes the input/output pairs and generates python code (`transform(grid) -> grid`) to solve them.
2.  **Verify (Self-Correction)**: The generated code is immediately run against the *training* examples.
    - If it produces the correct output for all training examples, it is a candidate solution.
    - If it fails, the system captures **Scaffolded Feedback** (error messages, visual diffs of the grid, shape mismatches) and feeds this *back* into the LLM as a new prompt.
3.  **Iterate**: The LLM uses this feedback to refine its code. This happens for `N` iterations (default 10).
4.  **Selection**: Successful solutions (those that solve all training examples) are collected.

### The "Meta-System"
The blog mentions a "meta-system" that improves with every task. In the verified codebase, this is implemented via **In-Context Learning**.
- **Diversity**: It runs multiple parallel "experts" (configurations with different seeds/temperatures).
- **Feedback History**: The prompt explicitly includes "EXISTING PARTIAL/INCORRECT SOLUTIONS" with their scores. This teaches the model *what didn't work* and *how close it was*, effectively steering it towards the solution space.

---

## 2. Codebase Deep Dive

The codebase is structured around a central `solve` pipeline.

### Core Modules

#### `main.py`
- **Role**: Entry point/orchestrator.
- **Function**: Loads the ARC dataset (`data/`), manages asyncio event loops, and calls `solve()`.
- **Key Detail**: Handles result serialization (saving submissions and token usage).

#### `arc_agi/solve.py` & `arc_agi/solve_parallel_coding.py`
- **Role**: Concurrency and Voting.
- **Function**: `solve_parallel_coding` runs multiple instances of `solve_coding` (defined by `CONFIG_LIST`).
- **Voting Logic**: This is sophisticated. It doesn't just take the most common answer.
    - **Separate Buckets**: Groups results into "Passers" (solved all train examples) and "Failures".
    - **Diversity-First Ranking**: It tries to pick diverse solutions. If multiple experts find the same solution, it gets higher weight, but it also ensures different *types* of solutions are considered.
    - **Fallbacks**: If no solution passes all training examples, it ranks "Failures" by a "soft score" (how close the pixels were) and submits the best attempt.

#### `arc_agi/solve_coding.py` (The Brain)
- **Role**: The main iterative loop for a single "expert".
- **Key Function `solve_coding`**:
    - **Loop**: Runs `for it in range(max_iterations)`.
    - **Prompting**: Calls `_build_prompt`. It uses `create_examples` to inject *previous* best attempts into the prompt. **This is the critical "transfer" mechanism within a single problem.**
    - **Execution**: Uses `arc_agi.sandbox.run` to execute the generated Python code safely.
    - **Feedback**: `_build_feedback` acts as the environment reward signal. It constructs a textual representation of *why* the code failed (e.g., "Shape mismatch: predicted (3,3) vs actual (5,5)").

#### `arc_agi/prompts.py`
- **Role**: Prompt engineering.
- **structure**:
    1.  **Analyze**: "Identify key objects..."
    2.  **Hypothesize**: "Formulate transformation rule..."
    3.  **Implement**: "Write `transform` function..."
    4.  **Refine**: "Test and fix..."
- **Feedback Prompt**: Explicitly asks the model to "Study these solutions... and produce a new solution".

---

## 3. Actionable Insights & Transfer Learning

How to transfer this to your other use cases (e.g., specific agentic workflows or data processing):

1.  **Code-Based Reasoning**: Don't ask the LLM for the answer. Ask the LLM for *code that calculates the answer*.
    - *Why*: Code is deterministic and verifiable. If the code works on provided examples, it likely works on the unseen data (generalization).
2.  **Scaffolded Verification Loop**:
    - Build a "mini-test suite" for every request.
    - If you want the agent to "Find X", give it 3 examples of what "X" looks like.
    - Have the agent write a script, run it on the examples, and *automatically* feed the error/diff back if it fails.
3.  **Soft Scoring**:
    - Don't just Pass/Fail. Measure "how close" (e.g., % of correct pixels, Edit Distance for text). Use this to rank attempts and guide the model.
4.  **Ensemble via Diversity**:
    - Don't run the same prompt 5 times. Run it with different headers (e.g., "You are a creative thinker" vs "You are a strict logician") or random seeds.
    - Cluster the outputs. High agreement = High confidence.

---

## 4. Core Primitives & Prerequisites

To implement a system like this, you need to master:

1.  **Sandboxed Code Execution**: You must be able to run generated Python code securely and capture `stdout`, `stderr`, and return values reliably. (Poetiq uses a simple `subprocess` wrapper in `sandbox.py`, but for production, use Docker or gVisor).
2.  **AST/Regex Parsing**: Robustly extracting code blocks from LLM markdown responses (`_parse_code_from_llm`).
3.  **Feedback Serialization**: The ability to turn a program's failure (runtime error, wrong output) into a *textual description* the LLM can understand (e.g., "IndexError at line 5" or "Expected [1,2] but got [1,3]").
4.  **Async/Parallel Control Flow**: Managing multiple LLM calls in parallel is essential for time-bound performance (`asyncio` proficiency is required).
