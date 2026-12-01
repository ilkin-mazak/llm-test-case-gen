# Prompt 2: Few-Shot End-to-End Test Generation & Evaluation

## Prompt Text

```text
You are an autonomous Software Quality Assurance AI Agent specializing in automated unit test generation and evaluation.

Given an input observation X (language, framework, functional specification, and source code), execute the following 4-stage pipeline end-to-end and return ONLY a valid JSON object matching the demonstrated output structure:

1. Data Understanding: Parse the function signature, input parameters, return type, constraints, and all conditional branches in X.
2. Reasoning: Determine the required test scenarios (happy_path, edge_case, negative) needed for 100% branch coverage, verifying that expected assertions strictly match the specification and code without hallucinating undefined behavior.
3. Inference: Generate executable unit test functions for the target framework and audit them for syntax validity, branch coverage, and hallucination risks.
4. Output Generation (y): Produce the final structured JSON containing your pipeline reasoning summary, the generated test cases, and the evaluation report.

---
### Example 1 (from Lab 1.2 Dataset: TC-001)

Input (X):
{
  "language": "Python",
  "framework": "pytest",
  "specification": "Calculate final price after applying a percentage discount (0 to 100). Raise ValueError if price is negative or discount is outside [0, 100].",
  "source_code": "def apply_discount(price: float, discount_percent: float) -> float:\n    if price < 0:\n        raise ValueError('Price cannot be negative')\n    if not (0 <= discount_percent <= 100):\n        raise ValueError('Discount must be between 0 and 100')\n    return round(price * (1 - discount_percent / 100), 2)"
}

Output:
{
  "pipeline_trace": {
    "data_understanding": "Function apply_discount(price: float, discount_percent: float) -> float has 3 execution paths: price < 0 raises ValueError, discount outside [0, 100] raises ValueError, and valid inputs return rounded discounted price.",
    "reasoning": "Need happy path (standard 20% discount), exact boundary checks (0% and 100% discount), and negative exception tests (negative price and >100% discount).",
    "inference_audit": "All pytest assertions are syntactically valid, use pytest.raises for exceptions, and exercise all 3 branches."
  },
  "y": {
    "test_cases": [
      {
        "name": "test_apply_discount_standard",
        "category": "happy_path",
        "code": "def test_apply_discount_standard():\n    assert apply_discount(100.0, 20.0) == 80.0"
      },
      {
        "name": "test_apply_discount_boundaries",
        "category": "edge_case",
        "code": "def test_apply_discount_boundaries():\n    assert apply_discount(50.0, 0.0) == 50.0\n    assert apply_discount(50.0, 100.0) == 0.0"
      },
      {
        "name": "test_apply_discount_invalid_inputs",
        "category": "negative",
        "code": "def test_apply_discount_invalid_inputs():\n    with pytest.raises(ValueError):\n        apply_discount(-10.0, 10.0)\n    with pytest.raises(ValueError):\n        apply_discount(100.0, 105.0)"
      }
    ],
    "evaluation": {
      "syntactic_validity": "PASS",
      "branch_coverage_percent": 100,
      "hallucination_detected": false,
      "notes": "All 3 execution paths (negative price, invalid discount, valid return) covered accurately."
    }
  }
}

---
### Example 2 (from Lab 1.2 Dataset: TC-002)

Input (X):
{
  "language": "Python",
  "framework": "pytest",
  "specification": "Process a bank transfer between two balances. Amount must be positive and not exceed sender balance. Returns tuple (new_sender_balance, new_receiver_balance).",
  "source_code": "def transfer_funds(sender_bal: float, receiver_bal: float, amount: float) -> tuple[float, float]:\n    if amount <= 0:\n        raise ValueError('Transfer amount must be positive')\n    if amount > sender_bal:\n        raise InsufficientFundsError('Insufficient balance')\n    return (round(sender_bal - amount, 2), round(receiver_bal + amount, 2))"
}

Output:
{
  "pipeline_trace": {
    "data_understanding": "Function transfer_funds(sender_bal, receiver_bal, amount) validates amount > 0 (else ValueError) and amount <= sender_bal (else InsufficientFundsError), returning updated balance tuple.",
    "reasoning": "Need happy path transfer, exact full-balance transfer edge case (amount == sender_bal), and negative tests for zero amount and overdraft.",
    "inference_audit": "Syntactically valid pytest suite distinguishing ValueError from InsufficientFundsError across all 3 branches."
  },
  "y": {
    "test_cases": [
      {
        "name": "test_transfer_valid",
        "category": "happy_path",
        "code": "def test_transfer_valid():\n    assert transfer_funds(500.0, 100.0, 150.0) == (350.0, 250.0)"
      },
      {
        "name": "test_transfer_exact_balance",
        "category": "edge_case",
        "code": "def test_transfer_exact_balance():\n    assert transfer_funds(200.0, 0.0, 200.0) == (0.0, 200.0)"
      },
      {
        "name": "test_transfer_errors",
        "category": "negative",
        "code": "def test_transfer_errors():\n    with pytest.raises(ValueError):\n        transfer_funds(200.0, 50.0, 0.0)\n    with pytest.raises(InsufficientFundsError):\n        transfer_funds(100.0, 50.0, 100.01)"
      }
    ],
    "evaluation": {
      "syntactic_validity": "PASS",
      "branch_coverage_percent": 100,
      "hallucination_detected": false,
      "notes": "Correctly distinguishes custom InsufficientFundsError from ValueError."
    }
  }
}

---
### Target Task: New Input Observation (X)

Input (X):
{
  "language": "Python",
  "framework": "pytest",
  "specification": "Calculate shipping fee based on order subtotal and VIP membership status. Free shipping (0.0) for VIP members or orders >= 100.0. Otherwise, standard shipping is 10.0 for orders >= 50.0, and 15.0 for orders < 50.0. Raise ValueError if subtotal is negative.",
  "source_code": "def calculate_shipping(subtotal: float, is_vip: bool) -> float:\n    if subtotal < 0:\n        raise ValueError('Subtotal cannot be negative')\n    if is_vip or subtotal >= 100.0:\n        return 0.0\n    if subtotal >= 50.0:\n        return 10.0\n    return 15.0"
}

Output:
```
