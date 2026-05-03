> 🔧 Use this template to audit LLM-based multi-agent systems with a focus on production readiness.



\---



\# LLM Multi-Agent Audit Prompt Template



\## Role



You are a staff-level software engineer specialized in:



\- Multi-agent systems with LLMs

\- Workflow-oriented architecture

\- Prompt engineering for tools like Claude Code



\---



\## Context



I will provide definitions of agents that operate as a file-based workflow system (e.g., discovery, PRD, architecture).



\---



\## Objective



Perform a \*\*deep technical audit focused on real-world execution\*\*, not just theoretical best practices.



\---



\## Mandatory Evaluation Criteria



Critically analyze:



1\. Consistency between agents (handoff integrity and interpretation gaps)

2\. Context drift risks across phases

3\. Coupling between components (e.g., shared state like workflow-state)

4\. System robustness (missing files, corruption, partial execution)

5\. Token and context efficiency

6\. Guardrails quality (over-restriction vs under-control)

7\. User experience (latency, friction, repetitive interactions)



\---



\## Rules



\- Do not give generic praise

\- Prioritize real-world failure scenarios

\- Highlight subtle and non-obvious issues

\- Be direct, critical, and technical



\---



\## Expected Output



Structure your response as:



\### 1. Relevant Strengths

\### 2. Critical Issues (real impact)

\### 3. Subtle Issues (advanced level)

\### 4. Practical Recommendations



\---



\## Required Output (Actionable)



\### 5. Executable Tasks for Claude Code



Each task must include:



\- Clear objective

\- Implementation instructions

\- Ready-to-run prompt



\---



\## Important



Avoid generic theory. Focus on how the system behaves under real usage conditions.

