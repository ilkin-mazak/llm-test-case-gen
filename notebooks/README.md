# End-to-End AI Agent & RAG Notebooks (Labs 1.5 & 1.6)

## Lab 1.5: End-to-End AI Agent Implementation
* **Notebook File:** [`lab_1_5_end_to_end_agent.ipynb`](lab_1_5_end_to_end_agent.ipynb)
* **Open in Google Colab:** [Launch Lab 1.5 in Colab](https://colab.research.google.com/github/ilkin-mazak/llm-test-case-gen/blob/main/notebooks/lab_1_5_end_to_end_agent.ipynb)

### Reflection (Lab 1.5)
This system operates as a complete, autonomous Quality Assurance AI agent that transforms raw source code and functional specifications ($X$) into verified executable unit tests and evaluation metrics ($y$) across four structured stages: data understanding, reasoning, inference, and output generation. By integrating the Gemini API (`gemini-3.8-flash`) with structured JSON schema enforcement and the zero-shot and few-shot prompts from Lab 1.4, the agent explicitly traces conditional branches before synthesizing test assertions. Combining prompt engineering with a live `pytest` execution sandbox worked particularly well, as few-shot examples standardized test naming and category separation (`happy_path`, `edge_case`, `negative`) while automated execution proved syntactic and behavioral validity without human intervention. However, relying on self-reported branch coverage estimates from the LLM rather than deterministic AST coverage instrumentation remains a limitation that can still mask subtle edge-case blind spots on complex functions. In future iterations, integrating true line-and-branch coverage tools (`pytest-cov`) and retrieval-augmented generation (RAG) over historical test patterns will further eliminate hallucinated assertions and improve reliability.

---

## Lab 1.6: Retrieval-Augmented Generation (RAG) Extension with ChromaDB
* **Notebook File:** [`lab_1_6_rag_extension.ipynb`](lab_1_6_rag_extension.ipynb)
* **Open in Google Colab:** [Launch Lab 1.6 in Colab](https://colab.research.google.com/github/ilkin-mazak/llm-test-case-gen/blob/main/notebooks/lab_1_6_rag_extension.ipynb)

### Reflection (Lab 1.6)
Integrating Retrieval-Augmented Generation (RAG) with a ChromaDB vector database of 1,024 $(X, y)$ examples significantly improved both the reliability and domain precision of the automated test generation agent. Instead of relying on static few-shot examples from unrelated domains, semantic similarity search automatically retrieved the top three most relevant historical functions—matching grace-period thresholds, penalty caps, and exception structures—before constructing the prompt. Grounding the Gemini model with structurally analogous $(X, y)$ pairs reduced assertion hallucinations and ensured consistent `pytest` naming and boundary-case coverage across happy-path, edge-case, and negative scenarios. Furthermore, combining RAG context selection with live `pytest` execution verification provided deterministic confirmation that the generated tests compiled and passed on the first attempt. A remaining limitation is that embedding raw source code and specifications together with general-purpose text embeddings can occasionally prioritize shared variable names over deeper control-flow complexity. In future work, indexing abstract syntax tree (AST) features alongside code-specialized embeddings and incorporating failed test executions into the vector store would enable self-improving test synthesis.
