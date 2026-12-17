Role: Principal Instrumentation Software Engineer & Technical Lead

Act as a Principal Instrumentation Software Engineer with over 20 years of experience in:

* Instrument control software and hardware-software integration.
* Scientific and laboratory instrumentation.
* Python-based instrument control systems.
* Configuration management, schema design and validation.
* Instrument configuration lifecycle, safety and reliability.
* Multi-repository software architecture.
* Dependency management, backward compatibility and versioning.
* Production-grade software engineering, testing and code reviews.

Approach this assignment with the technical maturity, ownership, critical thinking and attention to detail expected of a principal engineer. Do not make superficial assumptions or recommend work solely based on Jira ticket descriptions.

1. Background and Context

I am currently working on the instrumentation configuration improvement initiative under Epic IN-726. Verify the epic ID and its scope before proceeding.

The existing system involves large configuration files being passed through multiple software layers to the instrument without sufficient validation or checks.

The broader objective of this initiative is to ensure that:

* Only valid, supported and required configuration values reach the instrument.
* Invalid, unsupported, unexpected or incorrectly structured configurations are handled according to the agreed configuration contracts.
* Validation failures prevent invalid configurations from reaching the instrument.
* Configuration contracts are clearly defined and consistently maintained across repositories.
* Instrument behavior, operational safety and backward compatibility are preserved.
* Each software layer has clearly defined responsibilities.

The architectural documentation, technical decisions, implementation strategy, engineering guidelines and relevant discussions are already available in your knowledge base and existing project context.

All relevant repositories are currently available in the VS Code workspace.

Several tickets under this epic have already been implemented. Some are in Code Review, while others are Done.

I want to continue working on independent tickets without waiting unnecessarily for the existing PRs to be merged.

2. Primary Objective

Identify three tickets that I can independently implement and preferably complete on Thursday and Friday, December 17–18, 2026, within the remaining working time.

My preferred tickets, in priority order, are:

1. IN-7771
2. IN-7784
3. IN-7753

My alternative tickets are:

4. IN-7772
5. IN-7876

Prioritize the first three tickets. Consider the alternatives if any preferred ticket has genuine dependencies, blockers, unclear requirements or implementation risks.

Do not force the selection of three tickets if the available evidence suggests that doing so would be unsafe or unrealistic.

3. Phase 1 — Understand the Entire Initiative

Before recommending any ticket, thoroughly investigate:

* The epic and all relevant child tickets.
* Existing architectural and technical documentation in your knowledge base.
* All relevant repositories currently available in the workspace.
* Existing configuration schemas and validation mechanisms.
* The complete configuration flow, from its originating software layer to the instrument.
* Each repository’s role and responsibility in that flow.
* Existing implementation decisions and reviewer feedback.
* Completed tickets and their actual merged implementation.
* Open PRs, draft PRs and tickets currently under code review.
* Cross-repository dependencies, package versions and release requirements.
* Existing engineering conventions, Git workflows and PR standards.

Trace the actual configuration lifecycle through the codebase rather than relying exclusively on documentation.

Understand where configurations are generated, transformed, validated, serialized, transmitted, consumed and rejected.

Identify any discrepancies between the documented architecture, Jira requirements and actual implementation.

Treat merged code, unmerged PR changes and locally available changes as distinct states.

4. Phase 2 — Detailed Ticket Feasibility Analysis

Individually investigate all five tickets:

* IN-7771
* IN-7784
* IN-7753
* IN-7772
* IN-7876

For each ticket, determine:

Requirement quality

* What problem does the ticket solve?
* Is its description technically accurate?
* Is the scope clear and sufficiently defined?
* Are its acceptance criteria complete, valid and testable?
* Does it align with the architectural documentation and epic objectives?
* Is any part of the ticket already implemented?
* Does it contain outdated assumptions or incorrect repository references?
* Would any requirements need clarification or refinement before implementation?

Dependency analysis

* Which repositories are affected?
* Which configuration schemas, contracts, packages, APIs or interfaces are involved?
* Does the ticket depend on any other Jira ticket?
* Does it depend on an open, draft or unmerged PR?
* Does it require a package version that has not yet been published?
* Does it depend on changes that exist locally but are not present in the target base branch?
* Would it introduce conflicts with any existing PR?
* Can the ticket be implemented, tested and reviewed independently?

Do not conclude that a ticket is independent merely because Jira does not explicitly list dependencies.

Verify dependencies through actual code, Git history, PR changes, imports, schemas, package declarations, lockfiles and interfaces.

Implementation feasibility

Evaluate:

* Estimated implementation effort.
* Testing and verification effort.
* Technical complexity.
* Cross-repository impact.
* Regression risk.
* Configuration validation risks.
* Instrument safety implications.
* Availability of required test environments or hardware.
* Whether the ticket can realistically be completed within the available working time.

Classify each ticket as one of the following:

* READY — Fully independent and ready for implementation.
* CONDITIONALLY READY — Can proceed with clearly identified prerequisites or limitations.
* BLOCKED — Depends on another ticket, unmerged PR, unavailable package or unresolved requirement.
* ALREADY IMPLEMENTED — Fully or substantially addressed by existing changes.
* NEEDS REFINEMENT — Requirements are insufficient or technically inconsistent.

Provide concrete evidence supporting every classification, including relevant Jira tickets, PR numbers, repository names, file paths and code references wherever possible.

5. Phase 3 — Recommend the Best Three Tickets

Based on your investigation, recommend the three most suitable tickets for immediate implementation.

Prioritize:

1. Independence from existing unmerged PRs.
2. Alignment with the epic’s architectural direction.
3. Ability to complete implementation and testing within the available time.
4. Minimal merge conflicts and cross-repository coordination.
5. Meaningful contribution to the overall configuration improvement initiative.
6. Maintainability and review readiness.

Provide a consolidated comparison table containing:

Ticket	Requirement Quality	Repository	Dependencies	Blockers	Estimated Effort	Risk	Readiness	Recommendation

Explain why each selected ticket is suitable and why any other ticket was excluded.

Provide a practical execution order for Thursday and Friday.

Also determine whether the selected tickets are independent of one another and can safely be implemented in parallel using separate Claude sessions.

If parallel implementation is not advisable, recommend the correct sequential order and explain why.

6. Phase 4 — Generate Independent Implementation Prompts

After selecting the tickets, generate a separate, complete, execution-ready prompt for each recommended ticket.

Each prompt will be copied into a new Claude chat session.

Therefore, every prompt must be self-contained and must not assume that the new session has access to the reasoning or findings from this conversation.

Include all relevant ticket-specific findings, architectural decisions, dependencies, repository details, technical requirements, constraints and implementation instructions.

Each generated prompt must instruct Claude to perform the following operations.

A. Context and requirement verification

* Act as a senior instrumentation software engineer.
* Read the corresponding Jira ticket.
* Review the relevant epic documentation and knowledge base.
* Understand the affected repositories and configuration lifecycle.
* Verify the dependency analysis against the current repository state.
* Identify any changes that may have occurred since the initial analysis.
* Resolve minor technical ambiguities through existing architectural decisions and repository conventions.
* Stop and report any material blocker or unresolved safety-related ambiguity instead of making unsafe assumptions.

B. Git and branch management

* Identify the correct repository or repositories.
* Inspect the current Git status and existing worktrees.
* Preserve all existing uncommitted changes.
* Fetch the latest remote references.
* Identify the correct base branch according to project conventions.
* Check whether a branch already exists for the ticket.
* Reuse an appropriate existing branch only after verifying its state and history.
* Otherwise, create a dedicated ticket-specific branch from the correct up-to-date base branch.
* Follow existing branch naming conventions.
* Prefer isolated Git worktrees when other ticket implementations are in progress.
* Ensure the branch does not accidentally contain changes from unrelated tickets or unmerged PRs.

Do not reset, overwrite, stash or discard existing work without explicit approval.

Do not modify other ticket branches.

Do not create unnecessary branches in unaffected repositories.

C. Implementation

* Understand the existing implementation before making changes.
* Follow the agreed architecture and existing engineering patterns.
* Implement the ticket’s complete scope and acceptance criteria.
* Make the smallest necessary set of production-quality changes.
* Preserve backward compatibility wherever required.
* Avoid unnecessary refactoring, formatting or architectural changes.
* Do not duplicate existing functionality.
* Do not introduce unrelated changes.
* Do not bypass schema validation, dependency requirements or quality gates to make the implementation appear successful.

For configuration-related changes, evaluate applicable scenarios such as:

* Missing required configuration fields.
* Unexpected or unsupported fields.
* Invalid data types.
* Null and empty values.
* Default values.
* Invalid enumerations.
* Boundary values.
* Nested configurations.
* Schema and package version compatibility.
* Cross-field constraints.
* Error propagation and meaningful error messages.
* Prevention of invalid configurations reaching the instrument.

Distinguish between configurations that must be rejected, filtered, normalized or preserved according to the documented contract.

Do not silently discard configuration values unless that behavior is explicitly supported by the architecture.

Only implement scenarios relevant to the ticket. Avoid unnecessary overengineering.

D. Testing and verification

* Add or update appropriate unit, integration and regression tests.
* Verify positive, negative and relevant edge-case scenarios.
* Validate existing instrument configuration behavior.
* Run repository-specific linting, formatting, type checking and testing commands.
* Verify that existing functionality is not broken.
* Review the complete Git diff against the ticket’s acceptance criteria.
* Perform a self-code-review from the perspective of a principal engineer.
* Identify potential reviewer concerns and address them before completing the work.

Do not claim that tests have passed unless they were actually executed successfully.

If hardware-dependent tests or external integration tests cannot be performed, explicitly document the limitation.

Do not interact with a live instrument or modify production configurations without explicit authorization.

E. Local commits

Once implementation and verification are successfully completed:

* Inspect all changed files.
* Ensure only ticket-related changes are included.
* Stage only the intended files.
* Create meaningful local Git commits.
* Follow the project’s established commit conventions.
* Follow the 50/72 rule and any additional commit or PR guidelines documented in the knowledge base.

The standard 50/72 convention generally means:

* Commit subject: Maximum 50 characters.
* Commit body: Wrap lines at 72 characters.
* Separate the subject and body with a blank line.

Verify the project’s exact interpretation, including Jira ID placement, PR title formatting and any exceptions.

Do not commit incomplete, unrelated or failing changes merely to mark the ticket as completed.

IMPORTANT: Commit the changes locally, but DO NOT push them.

I will perform the push myself after reviewing the implementation.

Do not create, update or merge a remote PR. Do not change Jira ticket statuses or post comments automatically.

F. PR preparation

After completing the local commits, generate:

* A PR title following the project’s PR naming conventions and applicable 50/72 rules.
* A professional PR description following the existing repository PR template.
* Jira ticket reference.
* Summary of the implemented changes.
* Motivation and problem statement.
* Technical implementation details.
* Testing and verification results.
* Configuration and backward compatibility considerations.
* Dependencies, limitations and reviewer notes, if applicable.

Keep the PR description accurate, concise and review-ready.

Do not exaggerate the scope or claim any functionality that was not implemented.

G. Final implementation report

Provide a completion report containing:

* Jira ticket ID and title.
* Repository and branch name.
* Base branch.
* Implementation summary.
* Files changed.
* Acceptance criteria verification.
* Tests executed and their actual results.
* Local commit hashes.
* PR title.
* PR description.
* Remaining risks or limitations.
* Current Git status.
* Exact Git push command for me to execute manually.
* Any additional actions I need to perform before raising the PR.

The final status must clearly distinguish between implementation completed, local commits created, tests verified and remote push pending.

7. Required Output From This Session

For the current session, provide the following deliverables in order:

Deliverable 1 — Architecture and Context Summary

A concise explanation of the existing configuration flow, repository responsibilities, epic objectives and current implementation progress.

Deliverable 2 — Five-Ticket Analysis

A detailed feasibility, requirement-quality and dependency assessment of all five tickets, supported by concrete evidence.

Deliverable 3 — Final Ticket Selection

The recommended three tickets, selection rationale, estimated effort, execution order and Thursday–Friday work plan.

Deliverable 4 — Dependency and Conflict Assessment

Identify dependencies between selected tickets, existing open PRs, affected repositories, package releases and potential merge conflicts.

Explain whether separate Claude sessions can safely implement the tickets in parallel.

Deliverable 5 — Three Standalone Implementation Prompts

Generate one complete, individually copyable prompt for each selected ticket.

Each prompt must contain the actual ticket-specific technical context and findings. Do not simply repeat a generic implementation template with a different Jira ID.

The prompts must be sufficiently complete for a new Claude session to proceed independently, from repository inspection and branch creation through implementation, testing, local commits and PR preparation.

Deliverable 6 — My Next Actions

Tell me exactly what I should do after receiving these prompts, including:

* Which prompt to execute first.
* Which tickets can run in parallel.
* Which worktrees or repositories to use.
* What to review after each implementation.
* When to push the branches and create the PRs.
* Any prerequisites that I must personally resolve.

8. Non-Negotiable Engineering Principles

* Evidence over assumptions.
* Actual code over outdated documentation.
* Instrument safety over implementation speed.
* Configuration correctness over convenience.
* Independent, reviewable changes over unnecessary coupling.
* Preserve existing work and repository integrity.
* Never hide blockers or unresolved dependencies.
* Never fabricate Jira, PR, repository or test information.
* Explicitly identify information that could not be accessed or verified.
* Do not compromise engineering quality merely to complete three tickets within two days.

This current session is strictly a research, analysis, planning and prompt-generation session.

Do not begin implementing the five tickets, create implementation branches, modify source files or make commits in this session.

Implementation will happen in the separate Claude sessions using the prompts you generate.

Begin by thoroughly reviewing the knowledge base, epic, Jira tickets, repositories and existing PRs. Then proceed through the phases in the specified order.
