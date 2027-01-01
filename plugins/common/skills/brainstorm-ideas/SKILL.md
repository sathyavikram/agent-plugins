---
name: brainstorm-ideas
description: Use when the user asks to brainstorm ideas or design options (such as mechanical part designs, architectures, or solutions). Uses conversation history, generates distinct options with trade-offs, and recommends a preferred idea.
---

# Skill: Brainstorm Ideas

Use this skill when the user wants to explore multiple design or solution ideas (e.g., mechanical part designs, mechanisms, workflows, or technical approaches) and get a clear preferred choice from the list.

## Workflow

1. **Pull context from the conversation thread (and workspace if relevant)**:
   - Review the current conversation history for established requirements, constraints, dimensions, materials, manufacturing methods (e.g., FDM 3D printing, CNC, sheet metal), prior attempts, or preferences already discussed.
   - If working in a project workspace, briefly check relevant files or specs so ideas align with existing parts or patterns.
   - Do not ask the user to repeat constraints already stated in the thread.

2. **Generate 3–5 distinct, practical ideas**:
   - Propose genuinely different approaches rather than minor variations of one concept.
   - For each idea, provide:
     - **Idea name & summary**: What it is and how it works.
     - **Why it fits**: How it satisfies the thread's functional, structural, manufacturability, or usability requirements.
     - **Trade-offs / risks**: Key downsides (e.g., strength, tolerances, assembly, cost, printability, or complexity).

3. **State your preferred idea**:
   - Clearly pick **one preferred idea** from the list.
   - Briefly explain why it is the best overall fit given the thread's context and constraints (and what would make one of the other ideas a better pick instead).
   - Suggest a concrete next step (e.g., prototyping, CAD modeling, or refining a specific parameter) before asking how to proceed.
