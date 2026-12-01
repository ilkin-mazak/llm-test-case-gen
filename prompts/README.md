# Single AI Agent Architecture & Prompt Engineering (Lab 1.4)

## 1. End-to-End Single AI Agent Conceptualization
The thesis system (**Generating and Evaluating Test Cases Using LLM**) is implemented as a unified, single AI agent that transforms a raw software unit input $X$ into a verified test suite and evaluation report $y$ in a single structured execution flow.

### Agent Pipeline Stages
1. **Data Understanding:** Parses the input $X$ (programming language, test framework, functional specification, and source code) to identify function signatures, parameter types, conditional branches, and exception rules.
2. **Reasoning:** Maps out every execution path (happy paths, exact boundary conditions, and invalid/negative inputs) and cross-checks intended specification behavior against actual code logic to prevent semantic hallucinations.
3. **Inference:** Synthesizes executable unit tests covering all identified branches and performs a self-evaluation audit for syntactic validity, branch coverage percentage, and specification alignment.
4. **Output Generation ($y$):** Formats the verified unit test suite and structured evaluation metrics into a deterministic JSON payload ready for IDE or CI execution.

## 2. Prompt Artifacts in This Directory
* **`zero_shot_prompt.md` (Prompt 1 – Zero-Shot):** Provides the agent role, 4-stage pipeline instructions, output schema, and a single unseen input observation $X$ (`calculate_shipping`) with no prior examples.
* **`few_shot_prompt.md` (Prompt 2 – Few-Shot):** Extends Prompt 1 by injecting verified $(X, y)$ pairs (`TC-001` and `TC-002`) from `data/examples.json` (Lab 1.2) to enforce consistent test naming, category coverage, and evaluation formatting on the same new observation $X$.
