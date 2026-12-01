# Target Company & GAI Architecture (Lab 1.3)

## 1. Best-Fit Target Company: JetBrains
**JetBrains** (specifically **JetBrains AI Assistant** inside PyCharm / IntelliJ IDEA and **TeamCity CI**) is the ideal target company and product ecosystem for this solution:

* **Direct Workflow Fit:** Developers and QA engineers already write code and run `pytest` / `JUnit` suites inside JetBrains IDEs, allowing one-click test generation and verification right in the editor.
* **Built-In Execution & Coverage Sandbox:** JetBrains IDEs natively integrate test runners and branch-coverage analyzers, providing the exact deterministic feedback loop needed to catch LLM hallucinations and compilation errors before tests are accepted.
* **Enterprise CI/CD Extension:** Validated test suites can automatically run as quality gates in TeamCity pipelines on every pull request.

## 2. GAI Integration UML Diagrams

### System Component Diagram
![Component Diagram](component_diagram.png)

### End-to-End Generation & Evaluation Sequence Diagram
![Sequence Diagram](sequence_diagram.png)
