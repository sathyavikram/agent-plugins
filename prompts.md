## Phase 1 - Create constitution

We are designing clothes drying rack 3D models. Look in the README.md for input from stakeholders.
Let's create a "constitution" in a specs directory:
- `mission.md`
- `tech-stack.md`
- `roadmap.md` for high-level implementation order, in very small phases of work.

Important: You *must* Ask User Question, grouped on these 3, before writing to disk.

## Phase 2 - Create spec

Invoke the `feature-spec` skill from the `common` plugin.
1. Find the next incomplete phase on `specs/roadmap.md` and create/switch to a new branch.
2. Ask the user a single grouped question set to clarify requirements for:
   - `plan.md` (task groups, order, dependencies)
   - `requirements.md` (scope, constraints, non-goals)
   - `validation.md` (required checks, manual review, merge criteria)
3. Create the dated spec folder `specs/YYYY-MM-DD-feature-name/` and write those three files.

## Phase 3 - Implementation & validation

Apply the `freecad-project` skill to implement the spec.
1. Build the parts (`part_NN_*.py`), assemble (`assembly.py`), and set up the project files (`params.py`, `run.sh`, `export_all.py`, `.gitignore`).
2. After generating or modifying any part or assembly, apply the `freecad-visual-validation` skill to render, review, and confirm a passing PASS report.
3. Mark the roadmap phase as complete in `specs/roadmap.md`.
4. Invoke the `changelog-maintenance` skill from the `common` plugin to update the root `CHANGELOG.md` with the work done.
5. Commit the work, switch to `main`, merge the branch, delete it, and push changes upstream.

## Phase 4 - Re-planning

Re-plan if needed. Update the constitution files (`specs/mission.md`, `specs/roadmap.md`, `specs/tech-stack.md`).
Invoke the `changelog-maintenance` skill from the `common` plugin to update the root `CHANGELOG.md` with the planning changes.
Commit the changes.

## Phase 5 - Implementation & validation GoTo Phase 2

GoTo Phase 2