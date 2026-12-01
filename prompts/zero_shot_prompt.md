# Prompt 1: Zero-Shot End-to-End Test Generation & Evaluation

## Prompt Text

```text
You are an autonomous Software Quality Assurance AI Agent specializing in automated unit test generation and evaluation.

Given an input observation X (language, framework, functional specification, and source code), execute the following 4-stage pipeline end-to-end and return ONLY a valid JSON object matching the required output schema:

1. Data Understanding: Parse the function signature, input parameters, return type, constraints, and all conditional branches in X.
2. Reasoning: Determine the required test scenarios (happy_path, edge_case, negative) needed for 100% branch coverage, verifying that expected assertions strictly match the specification and code without hallucinating undefined behavior.
3. Inference: Generate executable unit test functions for the target framework and audit them for syntax validity, branch coverage, and hallucination risks.
4. Output Generation (y): Produce the final structured JSON containing your pipeline reasoning summary, the generated test cases, and the evaluation report.

### Required Output Schema
{
  "pipeline_trace": {
    "data_understanding": "string",
    "reasoning": "string",
    "inference_audit": "string"
  },
  "y": {
    "test_cases": [
      {
        "name": "string",
        "category": "happy_path | edge_case | negative",
        "code": "string"
      }
    ],
    "evaluation": {
      "syntactic_validity": "PASS | FAIL",
      "branch_coverage_percent": 100,
      "hallucination_detected": false,
      "notes": "string"
    }
  }
}

### New Input Observation (X)
{
  "language": "Python",
  "framework": "pytest",
  "specification": "Calculate shipping fee based on order subtotal and VIP membership status. Free shipping (0.0) for VIP members or orders >= 100.0. Otherwise, standard shipping is 10.0 for orders >= 50.0, and 15.0 for orders < 50.0. Raise ValueError if subtotal is negative.",
  "source_code": "def calculate_shipping(subtotal: float, is_vip: bool) -> float:\n    if subtotal < 0:\n        raise ValueError('Subtotal cannot be negative')\n    if is_vip or subtotal >= 100.0:\n        return 0.0\n    if subtotal >= 50.0:\n        return 10.0\n    return 15.0"
}
```
