# End-to-End Solution & Dataset Specification

## 1. End-to-End Solution Overview
This project implements an automated software quality assurance system titled **"Generating and Evaluating Test Cases Using LLM."** 

Given raw source code and its functional specification ($X$), an LLM-based pipeline automatically generates executable unit tests and evaluates them for syntactic validity, branch coverage, and semantic accuracy ($y$). Instead of relying on a single unverified LLM pass, the system validates generated assertions against code logic and refines flawed outputs to eliminate hallucinated test cases.

## 2. Input–Output $(X, y)$ Structure
Each data sample in `examples.json` represents one end-to-end test generation and evaluation cycle:
* **Input ($X$):** Target programming language, test framework, functional specification, and the source code unit under test.
* **Output ($y$):** 
  * **Generated Test Suite:** Executable unit tests covering happy paths, boundary/edge cases, and negative/error inputs.
  * **Evaluation Report:** Verification metrics assessing syntax/compilation readiness, logic alignment (no hallucinated behavior), and branch coverage.

## 3. Preliminary AI Process Model
1. **Input Ingestion & Parsing ($X$):** Extracts function signatures, conditional branches, constraints, and expected behaviors from the code and specification.
2. **Test Case Generation (LLM):** Prompts the LLM to synthesize structured unit tests targeting happy paths, boundary conditions, and exception handling.
3. **Automated Evaluation & Verification:** Checks generated tests for syntactic validity, detects semantic hallucinations against the specification, and scores branch coverage.
4. **Refinement Loop (Feedback):** If syntax errors, missing branches, or invalid assertions are detected, the evaluation feedback is fed back to the LLM to regenerate or patch the failing test cases.
5. **Final Output ($y$):** Outputs the validated, executable test suite alongside its quality evaluation summary.
