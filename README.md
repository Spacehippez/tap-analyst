# Self-Optimizing Analyst Agent (with Agent Lightning)

**Vision**: A diagnostic agent that learns to identify student misconceptions by optimizing itself against expert labels, rather than relying on static prompts.

## 1. The Core Loop (Agent Lightning)
Instead of manual prompt engineering, we use **Automatic Prompt Optimization (APO)** or **Reinforcement Learning (RL)**.

### The Agent
- **Base Model**: Llama 3 (8B) or similar SLM.
- **Task**: Given `(Student Answer, Question)`, output `Diagnosis Tag`.
- **Initial Prompt**: "You are a math tutor. Diagnose the error in this student's answer."

### The Optimizer (Agent Lightning)
- **Algorithm**: `APO` (Automatic Prompt Optimization) or `PPO` (Proximal Policy Optimization).
- **Metric**: Accuracy on the "Golden Dataset" (Expert Labels).
- **Action**: The optimizer rewrites the prompt or adjusts weights to maximize the metric.

## 2. Data Requirements (The "Fuel")

To make this work Day 1, we need a **Golden Dataset** of labeled examples.

**Format (JSONL):**
```json
{"question": "1/2 + 1/3", "student_answer": "2/5", "diagnosis": "ERR_ADD_DENOMINATORS"}
{"question": "Simplify 4/8", "student_answer": "2/4", "diagnosis": "ERR_INCOMPLETE_SIMPLIFICATION"}
... (50+ examples)
```

## 3. Implementation Steps

### Phase 1: Setup & Data
1.  **Install**: `pip install agentlightning`.
2.  **Collect Data**: Gather 50-100 real student errors from TAP logs.
3.  **Label Data**: Have a math expert (or GPT-4) tag the correct diagnosis for each.

### Phase 2: Optimization (Training)
1.  **Define Task**: Create a Python script using `agentlightning.Task`.
    - Input: `student_answer`, `question`.
    - Output: `diagnosis`.
    - Reward: `1.0` if matches label, `0.0` otherwise.
2.  **Run Optimization**:
    ```bash
    agentlightning train --task diagnosis_task --model llama3 --algorithm apo
    ```
3.  **Result**: A highly optimized prompt file (e.g., `prompts/analyst_v1.txt`).

### Phase 3: Deployment (OpenClaw)
1.  **Load Optimized Agent**: The OpenClaw Skill (`skills/analyst`) loads the *optimized prompt*.
2.  **Feedback Loop**:
    - As students use the system, teachers flag wrong diagnoses.
    - These flagged examples are added to the "Golden Dataset".
    - Re-run optimization weekly (`agentlightning train`).

## 4. Why This Wins
- **Adaptability**: If the curriculum changes, just update the dataset and re-train. No code changes.
- **Performance**: The agent learns the *nuances* of your specific student population (e.g., common Hindi-English mix errors) that a generic prompt misses.
