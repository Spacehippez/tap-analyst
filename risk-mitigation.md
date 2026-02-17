# Risk Mitigation Plan: TAP Analyst Agent Rollout

**Objective**: Ensure the safe and scalable deployment of the "Analyst" agent (Diagnostic Specialist).

## 1. Safety & Accuracy Risks

### 1.1 Hallucination Risk ("False Diagnosis")
*   **Scenario**: Student makes a calculation error (2+2=5), but Analyst claims "Conceptual Error: Student doesn't understand addition."
*   **Mitigation**:
    *   **Strict Taxonomy**: Force the model to output *only* predefined error tags (e.g., `ERR_CALCULATION`, `ERR_CONCEPT_ADDITION`). No free text.
    *   **Auditor Layer**: A lightweight rule-based script checks if the diagnosis is plausible given the question type.
    *   **Confidence Score**: If model confidence < 80%, flag for human review (Teacher Dashboard).

### 1.2 Bias & Fairness Risk
*   **Scenario**: Model consistently misdiagnoses students from a specific region/language due to phrasing.
*   **Mitigation**:
    *   **Representative Training Data**: Ensure fine-tuning dataset includes diverse student inputs (Hindi, Marathi, English).
    *   **Continuous Monitoring**: Track error rates by demographic group.

## 2. Scalability & Performance Risks

### 2.1 Latency Spike ("The 6 PM Jam")
*   **Scenario**: 10,000 students submit homework at 6 PM. Model queue backs up.
*   **Mitigation**:
    *   **Async Processing**: Use RabbitMQ. Do *not* block the user response.
    *   **Batching**: Group similar errors and process in bulk (1 LLM call for 10 identical errors).
    *   **Cache**: If a specific error pattern (e.g., "1/2 + 1/3 = 2/5") is common, cache the diagnosis. Don't re-run the LLM.

### 2.2 Cost Explosion ("Token Burn")
*   **Scenario**: Using GPT-4 for every simple error diagnosis bankrupts the project.
*   **Mitigation**:
    *   **SLMs (Small Language Models)**: Use Llama 3 (8B) or Phi-3 (3B) for 90% of diagnoses. They are 100x cheaper/faster.
    *   **Router**: Use a tiny model (or regex) to filter out obvious cases (e.g., blank submissions) before calling the main LLM.

## 3. Operational Risks

### 3.1 Model Drift ("The Moving Target")
*   **Scenario**: Student slang/language evolves, or curriculum changes, and the model becomes less accurate over time.
*   **Mitigation**:
    *   **Feedback Loop**: Allow teachers to flag incorrect diagnoses in the dashboard. Use this data to re-train the model monthly.
    *   **Version Control**: Track model versions (`v1.0`, `v1.1`) and A/B test new deployments.

### 3.2 System Failure ("The Crash")
*   **Scenario**: The GPU server goes down.
*   **Mitigation**:
    *   **Fallback Mode**: If the Analyst fails, revert to simple rule-based feedback (e.g., "Incorrect, try again"). Don't block the student.
    *   **Queue Persistence**: Ensure RabbitMQ messages are durable so jobs aren't lost during a crash.

## 4. Rollout Strategy (Phased)

1.  **Phase 1 (Shadow Mode)**: Run the Analyst on live data but *do not show results to students*. Compare diagnoses with human expert labels.
2.  **Phase 2 (Pilot)**: Enable for 5% of users (1 Grade, 1 Subject). Monitor feedback closely.
3.  **Phase 3 (Full Launch)**: Roll out gradually to all users, monitoring metrics daily.
