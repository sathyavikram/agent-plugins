## Phase 1 - Create constitution

We are desining clothes drying rack 3D models. Look in the README.md for input from stakeholders.
Let's create a "constitution" in a specs directory:
- `mission.md`
- `tech-stack.md`
- `roadmap.md` for high-level implementation order, in very small phases of work.

Important: You *must* Ask User Question, grouped on these 3, before writing to disk.

## Phase 2 - Create spec

Find the next phase on specs/roadmap.md and make a branch, ask me about the feature spec.
Create:
 - A new directory YYYY-MM-DD-feature-name under specs for this feature work
 - In there:
  - `plan.md` as a series of numbered task groups.
  - `requirements.md` for the scope, decisions, context
  - `validation.md` for how to know the implementation succeeded and can be merged

Refer to specs/mission.md and specs/tech-stack.md for guidance.

Important: You *must* Ask User Question, grouped on these 3, before writing to disk.

## Phase 3 - Implementation & validation
Use the  freecad-project  agent to design
Implement the remaining task groups.
Update specs/2026-03-30-hello-hono/plan.md with changes and implement
Mark this specs/roadmap.md phase as complete, Use your changelog skill to update the changelog with work done on this branch and commit this work, switch to main, and merge this branch, then delete it. Push changes to upstream

## Phase 4 - Re-planning
Re-plan if needed . Update constution, spec/mission, roadmap, tech-stack
Use your changelog skill to update the changelog with work done on this branch.
commit

## Phase 5 - Implementation & validation GoTo Phase 2
GoTo Phase 2