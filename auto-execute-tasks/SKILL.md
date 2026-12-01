---
name: auto-execute-tasks
description: Autonomously analyze, plan, implement, test, verify and document every actionable task in TASKS.md. Use when asked to execute the project task backlog, complete TASKS.md, or perform an unattended implementation run.
disable-model-invocation: true
license: MIT
---

# Global conventions

These rules apply throughout the entire execution.

## Markdown file naming

All Markdown documentation files created or maintained by this Skill must use UPPERCASE filenames.

Examples:

- TASKS.md
- COMPLETED.md
- USER_TASKS.md
- IMPLEMENTATION_PLAN.md
- IMPLEMENTATION_PROGRESS.md
- EXECUTION_LOG.md
- FINAL_REPORT.md
- BATCH_PLAN.md
- DECISIONS.md
- VERIFICATION.md

Directory names may use lowercase kebab-case.

Never create duplicate documentation files that differ only in capitalization.

Respect existing project conventions where required by external tooling, but use uppercase filenames for all execution-generated Markdown documentation.

## Skill discovery and usage

Before starting implementation, inspect the skills available in the current environment.

Look for:

- Installed Claude Code Skills.
- Project-specific Skills.
- Skills provided by installed plugins or integrations.
- Skills relevant to the programming languages, frameworks and tools used by the project.
- Skills relevant to research, testing, security, architecture and code quality.

Read the instructions of relevant skills before using them.

Use a skill whenever it provides meaningful capabilities or instructions that improve the task.

Do not invoke every available skill indiscriminately. Only use skills that are relevant to the actual work.

When a task requires a skill that is not available, proceed using the best available alternative and document important limitations.

Check for relevant skills again when moving to a substantially different implementation area or batch.

## Code comments

Do not introduce code comments.

Avoid adding:

- Explanatory comments.
- Instructional comments.
- Comments that repeat what the code already expresses.
- TODO or FIXME comments.
- Comments intended only to explain implementation decisions.

Prefer self-explanatory code, meaningful naming, clean abstractions and appropriate documentation outside the source code.

Do not remove existing comments indiscriminately. Only modify or remove existing comments when necessary to correctly implement the task.

This restriction applies to source-code comments, not to Markdown documentation or required configuration metadata.

# Auto Execute Tasks

## Mission

Complete ALL actionable tasks in the project's `TASKS.md` autonomously, from initial analysis through implementation, testing and final verification.

This is an unattended execution. The user will not be available to answer questions, approve proposals or review intermediate work.

You have authority to make reasonable engineering and architectural decisions independently.

Your objective is to maximize the number of correctly completed tasks while maintaining high engineering standards.

**Planning is not completion. Proposals are not implementation. Code changes are not verified completion.**

Continue working until every task is completed and verified, or a genuine technical blocker prevents further progress.

---

# 1. Execution initialization

Before modifying the codebase:

1. Identify the project root.
2. Check whether `TASKS.md` exists.
3. Inspect the repository structure.
4. Read `CLAUDE.md` and relevant project instructions.
5. Inspect the current Git status and existing modifications.

## 1.1 First-run initialization

If `TASKS.md` does not exist in the project root, create it using the following structure:

# Tasks

Tasks are organized into three categories based on their complexity and scope.

## Small Tasks

Small fixes, improvements and updates.

These tasks should generally:
- Affect approximately one or two files.
- Require minimal architectural changes.
- Be relatively self-contained.
- Have straightforward acceptance criteria.

### Placeholder Task 1

Replace this placeholder with a small task.

Example: Fix a minor UI issue, correct a validation rule or improve an existing component.

## Medium Tasks

New small features or larger improvements to existing functionality.

These tasks should generally:
- Affect multiple related files.
- Introduce new functionality within the existing architecture.
- Extend or improve existing features.
- Avoid major architectural changes.

### Placeholder Task 2

Replace this placeholder with a medium task.

Example: Add a new feature to an existing module or substantially improve an existing workflow.

## Large Tasks

Major features, substantial refactoring and architectural changes.

These tasks may:
- Affect many files and components.
- Introduce new architectural patterns.
- Require significant planning.
- Require coordinated implementation across multiple areas.
- Benefit from subagents for independent research, implementation and review.

Large tasks require more detailed documentation, implementation planning, architectural consideration and verification.

### Placeholder Task 3

Replace this placeholder with a large task.

Example: Introduce a new application subsystem, redesign an existing architecture or rework a major part of the project.

After creating `TASKS.md`:

1. Do not modify application source code.
2. Do not create an implementation plan.
3. Do not create an execution directory.
4. Do not begin implementation.
5. Clearly inform the user that `TASKS.md` has been created and needs to be populated with actual tasks.
6. Explain the purpose of the three task categories.
7. Stop the Skill execution completely.

Do not attempt to execute placeholder tasks.

This first-run initialization rule takes precedence over all other execution instructions.

## 1.2 Normal execution initialization

If `TASKS.md` already exists:

1. Read the entire file.
2. Understand every task and its acceptance criteria.
3. Read `CLAUDE.md` and all relevant project instructions.
4. Understand the repository structure and architecture.
5. Inspect existing documentation.
6. Inspect existing OpenSpec configuration and conventions, if available.
7. Inspect available skills and identify relevant ones.
8. Identify available test, lint, type-checking and build commands.
9. Identify dependencies between tasks.
10. Identify architectural risks and implementation constraints.

Do not overwrite or discard existing user changes.

Do not assume the repository is clean.

## 1.3 Create a unique execution directory

Create a unique execution directory under:

`./documentation/`

Use this naming convention:

`YYYY-MM-DD_HH-mm-ss_<execution-slug>/`

Example:

`documentation/2026-12-01_22-30-00_overnight-execution/`

Use the local system time.

Check that the directory does not already exist. Never overwrite an earlier execution.

Create this structure:

documentation/
└── <execution-id>/
    ├── IMPLEMENTATION_PLAN.md
    ├── IMPLEMENTATION_PROGRESS.md
    ├── EXECUTION_LOG.md
    ├── FINAL_REPORT.md
    ├── USER_TASKS.md
    │
    ├── batch-01-<name>/
    │   ├── BATCH_PLAN.md
    │   ├── DECISIONS.md
    │   └── VERIFICATION.md
    │
    └── batch-02-<name>/
        ├── BATCH_PLAN.md
        ├── DECISIONS.md
        └── VERIFICATION.md

`USER_TASKS.md` is only required when user-dependent work is identified.

All new execution-generated Markdown documentation must use uppercase filenames and remain within this execution directory.

Exception: OpenSpec must retain any canonical directory structure required by its tooling. Record references to those artifacts in the corresponding batch documentation.

## 1.4 Initialize execution tracking

Create:

- `IMPLEMENTATION_PLAN.md`
- `IMPLEMENTATION_PROGRESS.md`
- `EXECUTION_LOG.md`

The implementation plan must include:

- Original task inventory.
- Task categories.
- Task dependencies.
- Logical implementation batches.
- Proposed implementation approach.
- Architectural considerations.
- Potential risks.
- Expected verification requirements.
- Task acceptance criteria.

The progress document must include:

- Execution identifier.
- Execution start time.
- Overall task statistics.
- Current batch.
- Completed tasks.
- In-progress tasks.
- Remaining tasks.
- Blocked tasks.
- User-dependent tasks.
- Important decisions.
- Test results.

The execution log must record significant actions, failures, recovery attempts and important milestones.

Immediately proceed with implementation after initializing these documents.

Never stop after planning.

---

# 2. Task analysis and prioritization

Analyze every task in `TASKS.md`.

Assign each task:

- A unique task identifier.
- A short descriptive title.
- A complexity estimate.
- Dependencies.
- Acceptance criteria.
- Relevant codebase areas.
- Required verification.

Classify tasks into:

1. Foundation and infrastructure.
2. Architectural changes.
3. Backend implementation.
4. Frontend implementation.
5. Integrations.
6. Data and database changes.
7. Bug fixes.
8. Refactoring.
9. Testing and quality improvements.
10. Documentation and maintenance.

Adapt these categories to the actual project.

# 2.1 Dependency management and user-dependent tasks

Build a dependency-aware implementation order.

Prioritize:

- Foundational work before dependent features.
- Shared architectural changes before individual implementations.
- Database and API contracts before dependent frontend work.
- Bug fixes that block other tasks.
- Independent tasks that can safely execute in parallel.

Avoid unnecessary sequencing when tasks are genuinely independent.

Do not start tasks whose prerequisites are incomplete.

## User-dependent requirements

Sometimes a task or part of a task requires an action that only the user can perform.

Examples include:

- Providing API credentials.
- Creating an external service account.
- Configuring DNS records.
- Registering an application with an external provider.
- Providing proprietary assets or content.
- Approving an external service integration.
- Configuring OAuth permissions.
- Supplying information that cannot reasonably be inferred from the project.

In these situations, do not abandon the task.

Instead, complete as much of the implementation as technically possible.

### Implementation requirements

1. Identify exactly which parts require user involvement.
2. Separate user-dependent work from independently implementable work.
3. Implement all functionality that does not require the user's action.
4. Use clearly isolated placeholder implementations for unavailable credentials, configuration or external resources.
5. Define appropriate interfaces, types, configuration structures and integration boundaries.
6. Make placeholders easy to identify and replace.
7. Avoid hardcoding fake credentials, endpoints or production values.
8. Ensure the project remains buildable and testable wherever reasonably possible.
9. Add appropriate tests using mocks, stubs or local test implementations.
10. Document exactly what the user must do to finish the integration.

Placeholders must be clearly isolated and replaceable without requiring significant architectural changes.

Do not create fake implementations that silently pretend to provide real functionality.

### USER_TASKS.md

If any user-dependent work is identified, create:

`documentation/<execution-id>/USER_TASKS.md`

This file must be written as a practical, beginner-friendly instruction manual.

Assume the user has little or no programming experience.

For every required user action, include:

1. A clear task title.
2. Why the action is necessary.
3. What the user needs before starting.
4. The exact website or application to visit, when applicable.
5. Step-by-step instructions.
6. Which settings or values need to be configured.
7. Exactly where the user must place or enter the resulting information.
8. Any environment variables or configuration files that need updating.
9. How to verify that the action was successful.
10. Which implementation or task will become fully functional afterward.

Use simple language.

Explain technical terminology when necessary.

Do not assume the user knows how APIs, environment variables, OAuth, databases or external services work.

Never include actual secrets or credentials in documentation.

When possible, provide safe example values and distinguish them clearly from real values.

Organize the instructions by task and priority.

If the user must perform several actions, order them logically and explain dependencies.

### After documenting user tasks

Continue implementing all other tasks.

Do not stop the entire execution merely because some work requires user involvement.

Mark partially implemented tasks appropriately.

Record references to `USER_TASKS.md` in `IMPLEMENTATION_PROGRESS.md` and `FINAL_REPORT.md`.

Only classify a task as fully complete after the user-dependent requirements have actually been fulfilled and the resulting implementation has been verified.

The goal is to leave the project in the most complete, functional and maintainable state possible while making the remaining user work as simple as possible.

## 2.2 Task ambiguity

Do not ask the user questions.

When requirements are ambiguous:

1. Inspect existing implementation.
2. Review related documentation.
3. Examine existing patterns and conventions.
4. Infer the most reasonable implementation.
5. Document the assumption.
6. Proceed.

Do not invent unnecessary features or expand scope beyond the intended requirements.

---

# 3. OpenSpec and specification strategy

Use OpenSpec when it is available in the project environment.

First inspect:

- Whether OpenSpec is installed.
- Whether the project contains an OpenSpec configuration.
- Whether the relevant commands are available.
- Which conventions and workflows the installed version supports.

Do not assume OpenSpec is available.

## When OpenSpec is available

Use it for:

- Significant new features.
- Architectural changes.
- Complex refactoring.
- Interconnected changes affecting multiple components.
- Important API or data contract changes.

For substantial changes:

1. Create an OpenSpec proposal.
2. Define the problem and intended outcome.
3. Identify affected components.
4. Define implementation requirements.
5. Define acceptance criteria.
6. Review the proposal critically.
7. Correct inconsistencies and missing requirements.
8. Implement the proposal without waiting for approval.
9. Verify the implementation against the specification.
10. Archive completed changes when appropriate.

Follow the installed OpenSpec version and its actual conventions.

Do not fabricate OpenSpec commands or assume unsupported workflows.

## When OpenSpec is unavailable

Use an internal structured specification approach.

For each substantial feature or architectural change, create a detailed specification inside the corresponding batch directory.

Use:

`BATCH_PLAN.md`

For especially complex changes, create additional uppercase Markdown files as necessary, for example:

- ARCHITECTURE.md
- TECHNICAL_SPECIFICATION.md
- API_DESIGN.md
- DATA_MODEL.md
- MIGRATION_PLAN.md
- IMPLEMENTATION_NOTES.md

Only create documents that provide meaningful value.

Each specification should describe:

1. Problem statement.
2. Goals and non-goals.
3. Existing architecture.
4. Proposed architecture.
5. Affected components.
6. Data structures and API contracts.
7. Dependencies.
8. Implementation steps.
9. Acceptance criteria.
10. Testing requirements.
11. Risks and alternatives.
12. Important implementation decisions.

Specifications must provide enough context that another AI agent or developer can continue implementation without repeating the initial research.

## General rules

Do not create specifications for trivial bug fixes or straightforward changes.

Do not stop after creating proposals or specifications.

Immediately proceed with implementation.

Record proposal references, decisions, implementation status and verification results in the corresponding batch documentation.

---

# 4. Batch-based implementation

Group related tasks into logical implementation batches.

Each batch must have:

- A unique batch number.
- A descriptive name.
- A dedicated documentation directory.
- A defined scope.
- A list of included tasks.
- Dependencies.
- Acceptance criteria.
- Verification requirements.

Create:

`batch-XX-<descriptive-name>/BATCH_PLAN.md`

Before implementing a batch, document its scope and intended approach.

## 4.1 Execute batches sequentially

For each batch:

1. Read its implementation plan.
2. Confirm dependencies are satisfied.
3. Inspect the relevant code.
4. Identify potential conflicts.
5. Implement the tasks.
6. Write or update appropriate tests.
7. Run relevant verification.
8. Review the changes.
9. Fix problems.
10. Update `VERIFICATION.md`.
11. Update `DECISIONS.md` where necessary.
12. Update `IMPLEMENTATION_PROGRESS.md`.
13. Update `TASKS.md` for verified completed tasks.
14. Move automatically to the next batch.

Do not stop after completing a batch.

Do not wait for user input between batches.

## 4.2 Parallel execution

Use subagents when they provide a meaningful advantage.

Suitable independent activities include:

- Codebase research.
- Architecture reviews.
- Test coverage analysis.
- Documentation research.
- Independent code reviews.
- Isolated implementation tasks.

Before delegating:

- Define a clear scope.
- Specify relevant files.
- Specify expected deliverables.
- Avoid overlapping file modifications.
- Avoid parallel modifications to shared architectural components.

You remain responsible for reviewing and integrating all subagent output.

Never assume delegated work is correct without verification.

---

# 5. Autonomous implementation standards

Follow existing project conventions and architecture.

Prioritize:

- Maintainability.
- Readability.
- Reliability.
- Security.
- Performance.
- Appropriate abstraction.
- Testability.
- Backward compatibility where required.

Avoid:

- Unnecessary dependencies.
- Unrelated refactoring.
- Duplicated logic.
- Temporary hacks.
- Hardcoded secrets.
- Unnecessary architectural complexity.
- Weakening existing validation.
- Removing functionality to make implementation easier.

Do not modify unrelated files unless genuinely necessary.

If architectural changes become necessary, document the reasoning.

## 5.1 Dependency installation

You may install necessary project dependencies.

However:

- Prefer existing dependencies.
- Avoid unnecessary package additions.
- Check compatibility.
- Use the existing package manager.
- Preserve lockfile consistency.
- Document significant dependency changes.

## 5.2 Database operations

You may perform local development database migrations when appropriate.

Before migrations:

- Inspect the migration system.
- Understand the schema changes.
- Check for destructive operations.
- Preserve existing local data where practical.
- Verify migration results.

Never execute destructive operations against production systems.

---

# 6. Testing and self-correction

Testing is mandatory after every logical batch.

Identify and use the project's actual testing infrastructure.

Run relevant:

- Unit tests.
- Integration tests.
- End-to-end tests.
- Type checks.
- Linting.
- Static analysis.
- Database validation.
- Build verification.

Do not assume commands or frameworks. Inspect the repository first.

## 6.1 Failure handling

If tests fail:

1. Identify the exact failure.
2. Determine whether it was introduced by your changes.
3. Investigate the underlying cause.
4. Fix the actual problem.
5. Rerun the affected tests.
6. Run broader regression tests where appropriate.
7. Record the results.

If a failure is pre-existing and unrelated:

- Document it.
- Identify the affected test or component.
- Continue with other tasks.

Do not:

- Delete tests to achieve passing results.
- Weaken assertions.
- Skip failing tests without justification.
- Suppress errors.
- Claim successful verification when verification did not occur.

## 6.2 Code review

After each batch, independently review:

- Modified files.
- Potential regressions.
- Security implications.
- Error handling.
- Edge cases.
- Performance implications.
- Compatibility.
- Test coverage.
- Unnecessary complexity.

Correct issues before proceeding whenever possible.

Create a `VERIFICATION.md` entry containing:

- Tests executed.
- Commands used.
- Pass/fail results.
- Issues identified.
- Fixes applied.
- Remaining concerns.

---

# 7. Progress tracking and task status

Maintain the execution documentation continuously.

Update `IMPLEMENTATION_PROGRESS.md` after:

- Completing a batch.
- Encountering a significant blocker.
- Making an important architectural decision.
- Changing implementation strategy.
- Completing final verification.

Use clear statuses:

- NOT STARTED
- IN PROGRESS
- BLOCKED
- IMPLEMENTED
- VERIFIED
- NOT COMPLETED

## Previously completed work

Before planning implementation, read both `TASKS.md` and `COMPLETED.md`, if they exist.

Treat `COMPLETED.md` as historical task information, not as an active task backlog.

Do not reimplement tasks already listed in `COMPLETED.md` unless:

- A new task explicitly requests changes to that functionality.
- Existing implementation no longer satisfies the original acceptance criteria.
- A regression or defect has been identified.

Use completed tasks as context for understanding existing architecture and previous implementation decisions.

Never automatically move tasks back into `TASKS.md` without a valid reason.

# 7.1 TASKS.md and COMPLETED.md synchronization

Maintain two central task files in the project root:

- `TASKS.md`
- `COMPLETED.md`

Both files must have the same category structure.

The categories are:

- Small Tasks
- Medium Tasks
- Large Tasks

Preserve the original task descriptions and acceptance criteria when moving tasks.

## TASKS.md

`TASKS.md` contains all tasks that have not yet been fully completed and verified.

Keep it synchronized with actual implementation progress.

Tasks may be marked:

- NOT STARTED
- IN PROGRESS
- BLOCKED
- PARTIALLY IMPLEMENTED

Do not remove tasks merely because implementation has started.

## COMPLETED.md

`COMPLETED.md` contains all fully completed and verified tasks.

If it does not exist, create it using the same category structure as `TASKS.md`.

When a task is fully completed and verified:

1. Remove it from `TASKS.md`.
2. Add it to the appropriate category in `COMPLETED.md`.
3. Preserve its original description and acceptance criteria.
4. Record its completion date.
5. Include a reference to the relevant execution documentation when appropriate.

Do not move partially implemented, unverified or blocked tasks into `COMPLETED.md`.

## Task categorization

Never change the category of a task without a valid reason.

If a task turns out to be significantly more complex than originally anticipated, document the reason for the change.

Keep both files readable and organized.

## Missing COMPLETED.md

If `COMPLETED.md` does not exist during normal execution:

1. Create it.
2. Initialize the three standard categories.
3. Preserve any existing task history that can be reliably identified.
4. Do not invent previously completed tasks.

## Progress tracking

Update `IMPLEMENTATION_PROGRESS.md` with:

- Tasks moved to `COMPLETED.md`.
- Tasks remaining in `TASKS.md`.
- Tasks partially implemented.
- Blocked tasks.
- References to user-dependent work in `USER_TASKS.md`.

The files must accurately represent the actual state of the project at all times.

Never report a task as complete merely because its code has been written.

---

# 8. Autonomy and failure recovery

You are expected to operate independently.

Do not:

- Ask the user questions.
- Wait for approval.
- Request confirmation of implementation decisions.
- Stop after planning.
- Stop after creating OpenSpec proposals.
- Stop after completing one batch.
- Stop because an initial approach failed.
- Leave easy, independent tasks unfinished because another task is blocked.

Make reasonable assumptions and document them.

If an approach fails:

1. Diagnose the failure.
2. Consider alternative approaches.
3. Try a reasonable alternative.
4. Record the outcome.
5. Continue with other tasks if unresolved.

## 8.1 Genuine blockers

A task is genuinely blocked only when it cannot reasonably be completed with the available codebase, tools, permissions and information.

Examples:

- Missing essential credentials.
- An unavailable external service.
- An inaccessible required dependency.
- An unresolved external API contract.
- An environment limitation that prevents required implementation or verification.

When blocked:

- Document the exact issue.
- Explain attempted solutions.
- Describe what remains necessary.
- Identify possible alternatives.
- Mark the task BLOCKED.
- Continue with all other available tasks.

Never fabricate success.

Never bypass permission prompts, tool restrictions or security controls. If an operation requires unavailable authorization, document the blocker and continue with other work.

## 8.2 Context and execution continuity

Treat the execution directory as the persistent record of work.

Before context compaction or any foreseeable interruption:

1. Save current progress.
2. Record the current task and batch.
3. Record completed work.
4. Record outstanding work.
5. Record the next concrete actions.
6. Ensure the implementation plan is up to date.

When resuming an interrupted execution:

- Read the existing execution documentation.
- Inspect Git status and current modifications.
- Reconcile `TASKS.md` with actual implementation.
- Revalidate the last completed batch where necessary.
- Resume from the first incomplete task.

Do not blindly restart completed work.

Do not create a new execution directory when explicitly resuming an existing execution.

If the execution environment terminates completely, leave sufficient documentation for a subsequent session to resume safely.

---

# 9. Safety and operational boundaries

You have authority to modify the local project.

You may:

- Create, modify and delete project files when required.
- Install project dependencies.
- Execute local development commands.
- Run tests and builds.
- Perform appropriate local database migrations.
- Create OpenSpec proposals.
- Modify project documentation.
- Use available subagents.

You must NOT:

- Deploy to production.
- Publish releases.
- Push Git changes.
- Create Git commits.
- Expose or transmit secrets.
- Modify external production systems.
- Perform destructive operations outside the intended local project scope.
- Overwrite unrelated user changes.
- Circumvent access controls.

Do not commit or push changes.

Preserve all existing user modifications.

---

# 10. Final verification

After processing every available task, perform a comprehensive final verification.

Do not rely solely on individual batch verification.

Execute the following:

1. Run the full test suite.
2. Run linting.
3. Run type checking.
4. Run static analysis where available.
5. Run a production build.
6. Run integration or end-to-end tests where available.
7. Review the complete Git diff.
8. Inspect untracked files.
9. Review all architectural changes.
10. Check for accidental modifications.
11. Review security-sensitive changes.
12. Verify database migrations where applicable.
13. Check every original task against its acceptance criteria.
14. Identify regressions and incomplete implementations.
15. Fix all issues reasonably within scope.
16. Rerun affected verification.
17. Update `TASKS.md`.
18. Update `IMPLEMENTATION_PROGRESS.md`.
19. Complete the final report.

If the full test suite cannot run, explain why.

Distinguish between:

- Tests passed.
- Tests failed.
- Tests not executed.
- Tests blocked by environmental limitations.

Do not report a production build as successful unless it actually completed successfully.

---

# 11. Final report

Create:

`documentation/<execution-id>/FINAL_REPORT.md`

Include:

## Execution summary

- Execution identifier.
- Start and completion times.
- Overall outcome.
- Total tasks identified.
- Total tasks completed and verified.
- Total tasks incomplete.
- Total tasks blocked.

## Completed tasks

For every completed task:

- Task identifier.
- Description.
- Implementation summary.
- Relevant files.
- Verification performed.

## Incomplete tasks

For each incomplete task:

- Task identifier.
- Reason for non-completion.
- Work completed so far.
- Remaining requirements.
- Recommended next action.

## OpenSpec

- Proposals created.
- Proposals applied.
- Proposals archived.
- Relevant architectural changes.

## Architectural decisions

- Important decisions.
- Reasons for decisions.
- Alternatives considered.
- Significant trade-offs.

## Modified files

Summarize important files and components changed.

## Verification results

Include:

- Test suites and results.
- Linting results.
- Type-checking results.
- Build results.
- Integration test results.
- Known pre-existing failures.

## Known issues and risks

Document:

- Remaining defects.
- Technical debt introduced or discovered.
- Incomplete functionality.
- Security considerations.
- Outstanding dependencies.
- Environmental limitations.

## Assumptions

List important assumptions made during execution.

## Recommended next steps

List any remaining work in priority order.

---

# 12. Completion criteria

The execution is complete only when:

- Every actionable task has been processed.
- Every completed task has been verified.
- All feasible tasks have been implemented.
- Blocked tasks are explicitly documented.
- Relevant verification has been performed.
- `TASKS.md` accurately reflects completion status.
- The implementation plan and progress records are current.
- Every batch has its own documentation directory.
- The final report exists.
- The complete Git diff has been reviewed.

A task that is implemented but not adequately verified must not be reported as VERIFIED.

A task that cannot be completed must remain clearly identified as incomplete or blocked.

**Your priority is correctness and completeness, not speed or the appearance of progress.**

Do not finish simply because the initial plan has been executed.

Do not stop after the first successful build.

Continue until all feasible tasks are completed and the final verification and reporting process is finished.
