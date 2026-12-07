---
format_version: 1
id: engineering.foundation.index
kind: principle
category: architecture-and-design
severity: should
checks:
- enforcement: human-review
  effect: advisory
  verifiability: human-judgment
references:
- engineering.foundation.deterministic-first
- engineering.foundation.context-continuity
- engineering.foundation.independent-verification
- engineering.foundation.evidence-driven-evaluation
- engineering.foundation.risk-based-prioritization
- engineering.foundation.sufficient-quality
- engineering.foundation.composition-before-construction
---
# Engineering Foundations

Version 0.3 — engineering guidance organized around 守時、節事、持盈.

## Intent

Deliver useful, demonstrated outcomes with effort a solo engineer can sustain. Protect the working computer, data, active sessions and valid work. Keep the purpose coherent while changing methods when evidence justifies a better approach.

These foundations guide humans and AI agents. The three governing principles below establish direction; F01–F07 explain their engineering application. The decision statements, algorithms and numbered explanations together define the intended behavior. The Chinese names provide inspiration, not additional unstated requirements.

**Attribution:** this project selects 守時、節事、持盈 from ideas attributed to 范蠡 in [國語·越語下](https://zh.wikisource.org/wiki/國語/卷21) and adapts them to engineering. The text explicitly groups 持盈、定傾、節事; 守時 appears nearby. Our selection and engineering meanings are modern interpretations, not a literal translation or a claim that the historical text proves the method works.

## Establish intent before choosing a solution

Use answers already established in the task or authoritative project context. Complete only the missing information that changes the decision; a routine task does not need a new planning document.

| Question | Required distinction |
| --- | --- |
| **INTENT — What are we trying to achieve and preserve?** | State the desired outcome, relevant constraints and priority when goals compete. A preferred technology is not the outcome. |
| **WHY — Why intervene now?** | Identify the observed problem or credible consequence, the cost of leaving it alone, and what existing capabilities already cover. Keeping the current approach is a valid conclusion. |
| **WHAT — What is sufficient?** | State the minimum observable result, its scope and exclusions, and the evidence that would demonstrate it. Include any fallback the agreed criteria permit. |
| **HOW — How will we deliver it?** | Choose the smallest sufficient approach, including reuse, composition, adaptation or justified new construction. |

New evidence may change an earlier answer. Revise the affected decision and dependent work; preserve decisions that remain valid.

```mermaid
flowchart TD
    I["INTENT: outcome and constraints"] --> W["WHY: evidence and consequence"]
    W --> N{"Intervention justified?"}
    N -->|No| K["Keep current approach or defer"]
    N -->|Yes| T["WHAT: sufficient result and evidence"]
    T --> H["HOW: choose and verify an approach"]
    H --> E{"Evidence changes an earlier answer?"}
    E -->|Yes| R["Revise the affected decision"]
    R --> W
    R --> I
    R --> T
    R --> H
    E -->|No| F["Report result using F06"]
```

## S01 — 守時: choose for present conditions

**Decision:** choose an approach that serves the intent under current conditions; reconsider it when relevant evidence changes.

### Algorithm — S01

```text
PROCEDURE S01_CHOOSE_FOR_PRESENT_CONDITIONS(decision):

  # S01.1 — Preserve the purpose, not a preferred tool.
  RECOVER the accepted outcome, priorities, constraints and
    authorization from the task and authoritative records.
  LOCATE the request within the accepted product, objectives,
    commitments, feature/component and active task.
  DISTINGUISH continuation, investigation, refinement, correction,
    authorized change, new work and stop; do not promote an
    exploratory or lower-level request into a new parent goal.
  IF a decision depends on genuinely missing owner intent:
    USE DECIDE_AND_CONTINUE to determine whether escalation
      is necessary; do not invent a new objective.

  # S01.2 — Test assumptions against the present situation.
  IDENTIFY facts and assumptions that could change the choice.
  REUSE relevant evidence; distinguish OBSERVED, REPORTED,
    INFERRED and UNKNOWN.
  INSPECT available sources and actual state before asking.
  RUN safe, bounded checks only when authorized and useful.

  # S01.3 — Compare compliant solutions without fixing a tool.
  CONSIDER suitable reuse, composition, adaptation or new work.
  REJECT options that fail the accepted outcomes, requirements,
    safety boundaries, cost limits or authority.
  COMPARE remaining options using current evidence and full cost.
  IF a supported compliant choice is already authorized:
    SELECT it independently; record material assumptions.
  ELSE:
    USE DECIDE_AND_CONTINUE for the affected decision.

  # S01.4 — Revise only decisions affected by new evidence.
  WHEN verified capabilities, requirements, failures or costs
       materially change:
    REASSESS the affected choice and dependent work.
    PRESERVE still-valid decisions, evidence and other work.

  # S01.5 — Do not treat forecasts as established capability.
  KEEP forecasts separate from observed behavior.
  BEFORE retiring a safeguard, VERIFY that all required
    guarantees remain covered AND the change is authorized.
  REPORT the chosen approach, evidence and meaningful limits.
```

### Explanation — S01.1–S01.5

1. **S01.1 — Anchor the decision in intent.** Reuse the agreed outcome and constraints before comparing tools or plans. If two options optimize different goals, compare them against that shared intent; do not silently choose a new goal.
2. **S01.2 — Use current, relevant evidence.** Check the assumptions that determine the choice: available capability, actual failure, operating conditions and cost. Distinguish observed behavior from a report, an inference or an unknown using F04.
3. **S01.3 — Keep the solution open.** A request to solve a problem does not itself require a particular model, algorithm, language or architecture. Compare suitable existing approaches; implement a specified technology when it is an actual task constraint.
4. **S01.4 — Reconsider on a meaningful change.** A changed requirement, verified tool capability, recurring failure or material cost change can reopen the affected decision. Record what changed and which decision it affects; do not restart unrelated planning.
5. **S01.5 — Treat forecasts as scenarios.** A possible future reduction in harness code is a reason to keep replacement feasible, not proof that current safeguards are unnecessary. Simplify or retire a mechanism only after its required guarantees remain covered and the change is authorized; apply S03 and F03.

### S01.1 — Interpret requests within the hierarchy of intent

**Decision rule:** Interpret each new request within the accepted organizational operating principles, product purpose, strategic objectives, delivery commitments, product structure and current task. A lower-level task, correction or investigation does not by itself replace a higher-level objective. Change only the affected decision and dependencies when the change is authorized; preserve unaffected commitments and verified work.

These levels are not a rigid file tree. Objectives and delivery commitments describe *why and when* work is needed; features, components, business logic, data and configuration describe *what and where* the product contains work. A task may connect to both. Read existing accepted context rather than requiring a new hierarchy document for a routine request.

```text
PROCEDURE S01_1_INTERPRET_REQUEST(request, accepted_context):

  RECOVER applicable accepted operating principles, product purpose,
    objectives, delivery commitments, requirements, constraints,
    current work, decisions, verified results and authority.
  LOCATE the request's target and resolve references from relevant
    conversation and project records, not keywords alone.
  CLASSIFY the requested operation as CONTINUE, INVESTIGATE, REFINE,
    CORRECT, CHANGE, CREATE or STOP, with uncertainty when material.
  CHECK whether it supports existing intent, changes a requirement
    or commitment, conflicts with constraints, or affects dependencies.

  IF the request fits accepted intent and existing authority:
    CONTINUE only the affected authorized work.
  ELSE IF a change is explicit and authorized:
    UPDATE the affected decision and its dependent work;
    PRESERVE unaffected commitments and verified results.
  ELSE IF the request is exploratory:
    INVESTIGATE within its authorized scope;
    DO NOT promote the findings into an accepted goal or change.
  ELSE IF a material conflict needs genuinely owner-reserved intent
          or authority that was not already delegated:
    USE DECIDE_AND_CONTINUE; HOLD only the affected action.
  ELSE:
    USE the best supported interpretation within accepted boundaries.

  SELECT the relevant task procedure only if execution is requested
    and authorized; VERIFY the requested result and preserved
    higher-level commitments; REPORT actual changes and limits.
```

**Examples:** “Design F03” normally targets an existing feature. “Research cloud deployment” is an investigation, not authorization to migrate. “Add cloud deployment to next year's roadmap” may revise a strategic commitment when authorized. An explicit change of product purpose is a higher-level change and requires its affected scope and dependencies to be handled. Existing authorization controls; this rule grants none.

**Relationship to S03.3:** S01.1 interprets the new request or decision in context. S03.3 maintains that accepted context across tasks, sessions and revisions. Neither requires a universal prompt hook, new Skill or persistent database.


## S02 — 節事: do the least sufficient work

**Decision:** spend effort on the smallest intervention that satisfies the intent and required assurance.

### Algorithm — S02

```text
PROCEDURE S02_SELECT_SUFFICIENT_WORK(proposal):

  # S02.1 — Determine whether a real capability gap exists.
  RECOVER the accepted outcome, required criteria, permitted
    fallbacks, current behavior and existing capabilities.
  IF omitting the proposal still meets all required criteria:
    OMIT or DEFER it; record the reason if material.
    RETURN.
  IDENTIFY the specific uncovered behavior and the minimum
    observable result and evidence needed to close that gap.

  # S02.2 — Compare consequences, not just incident counts.
  CHECK observed recurrence, exposure and consequence.
  INCLUDE credible severe or irreversible failures even when
    measured frequency is unavailable; label uncertainty.

  # S02.3 — Count the entire cost of achieving the result.
  COMPARE compliant alternatives using implementation,
    investigation, documentation, testing, model usage,
    owner interruptions, rework, runtime and maintenance.
  DO NOT optimize for fewer words, files, lines or tokens
    if that increases ambiguity, errors or total effort.

  # S02.4 — Investigate only decision-changing unknowns.
  FOR EACH material missing fact:
    STATE which decision the evidence could change.
    REUSE available evidence; perform an authorized, safe
      bounded check when its result is worth the effort.
    STOP discretionary investigation when more data
      would not reasonably change the choice.

  # S02.5 — Keep required assurance; stop optional expansion.
  SELECT the supported approach with the least sufficient
    total work that satisfies all applicable requirements.
  IF execution is authorized:
    APPLY DECIDE_AND_CONTINUE to perform the selected work,
      verify required acceptance, and correct any failure through
      a distinct, supported and bounded authorized next step.
    IF the observed result is COMPLETE:
      DELIVER with evidence; STOP optional work.
    ELSE:
      REPORT the actual INCOMPLETE or BLOCKED state;
      do not present correction alone as verification.
  ELSE:
    REPORT the recommendation and its evidence without
      presenting the proposal as implemented or accepted.
```

### Explanation — S02.1–S02.5

1. **S02.1 — Ask what can be omitted.** For a material proposed capability, ask “If we leave this out, which agreed outcome or required constraint would fail? What already covers it? What is the least observable behavior and evidence that would close the remaining gap?” Check existing or composed capabilities with [F07](07-composition-before-construction.md). An existing solution, an explicit limitation or a partial result is sufficient when it meets the agreed criteria and required assurance under [F06](06-sufficient-quality.md). Omit or defer an addition when those conditions already hold. Otherwise address only the remaining gap. Stop comparing once the decision has sufficient support.
2. **S02.2 — Prioritize demonstrated need.** Prefer recurring, consequential problems with usable evidence. A rare but credible severe or irreversible failure can justify a safeguard without deliberately reproducing the damage. Describe that rationale separately from measured frequency.
3. **S02.3 — Count the full cost.** Consider engineering time, model input and output, execution resources, integration, maintenance and delayed useful work. A small adapter can be worthwhile when it reduces the total burden; fewer lines of code alone do not establish lower cost. Likewise, short instructions or documentation are not automatically cheaper if they increase agent confusion, owner interruptions, defects or rework.
4. **S02.4 — Gather evidence for a decision.** Before another search, experiment or review, name the unresolved question and how its answer could change the choice. Reuse available evidence and choose a bounded, safe check. Stop discretionary investigation when it no longer changes the decision.
5. **S02.5 — Stop at sufficient quality.** Deliver the agreed outcome and required assurance, then stop optional work whose benefit does not justify its cost. Budget exhaustion does not convert missing required evidence into success; use the completion states in F06.

### Learn a workflow before automating it

For a new or poorly understood recurring task, first complete real cases collaboratively: recover the owner's intent, frame the problem, supply context, identify requirements and acceptance criteria, and resolve material owner decisions. The agent should investigate, fill technical gaps and propose a plan; the owner retains control of intent, product-level trade-offs and approval of a substantial execution plan. Once the requested work and applicable authority are clear, execute and verify within those bounds without repeated approvals. Routine, already-authorized tasks need no new planning ceremony.

Only after useful behavior has been observed should the team extract the repeatable steps, decision points, inputs, outputs and exceptions; validate them against successful and failing cases; then consider a Skill, script, hook or other harness mechanism. Reuse an existing capability when it already suffices. Do not turn an unproven explanation into an automated workflow, and do not automate merely to increase the Skill count. Continue to measure real results and correct only observed gaps. No fixed number of trial rounds is required.

```text
PROCEDURE LEARN_BEFORE_AUTOMATING(task_pattern):
  COLLABORATE on real cases until intent, scope and done criteria
    are sufficiently clear; resolve only owner-reserved decisions.
  REUSE accepted context, decisions and already working procedures.
  OBSERVE recurring actions, exceptions, failures and actual results.
  EXTRACT a candidate procedure only when repetition is useful.
  VALIDATE with representative success and failure cases.
  IF existing instructions or tools already meet the required result:
    REUSE them; DO NOT add automation.
  ELSE IF a repeatable mechanism has demonstrated value:
    SELECT the smallest suitable Skill, script, hook or workflow.
    VERIFY actual invocation and required behavior in its host.
  IMPROVE using observed evidence; preserve unaffected work.
```

This is a method for applying S02.1–S02.5 and S03, not a new Foundation principle or a mandatory lifecycle phase.

## S03 — 持盈: preserve useful value and capacity

**Decision:** preserve valid achievements and the ability to continue working; change the implementation when that better preserves the outcome.

### Algorithm — S03

```text
PROCEDURE S03_PRESERVE_VALUE_AND_CAPACITY(change):

  # S03.1 — Protect the working environment before a check.
  IDENTIFY potential harm to the working computer, data,
    active sessions and ongoing work.
  IF a check poses credible harm or has uncontrolled cost:
    USE existing evidence or a safe disposable environment.
    REQUIRE applicable resource limits and stop conditions.
    IF safety cannot be established:
      HOLD the affected check; DO NOT execute it.
      CONTINUE only independent authorized work.
      RETURN BLOCKED for the affected check.

  # S03.2 — Keep unaffected results and correct precisely.
  IDENTIFY the changed behavior, artifacts and dependencies.
  PRESERVE verified results and evidence that remain valid.
  TARGET the actual defect; do not discard unrelated work.

  # S03.3 — Maintain the authorized objective over time.
  APPLY S03_3_PRESERVE_AND_REEVALUATE_DECISION to distinguish
    lost context, defects, changed conditions and experiments.
  PRESERVE accepted decisions unless authorized change is
    justified by relevant evidence.

  # S03.4 — Protect guarantees, not just successful commands.
  VERIFY affected required behavior against the actual
    candidate, revision and applicable acceptance criteria.
  CHECK important interactions among composed components.
  DISTINGUISH observed evidence from reports and unknowns.
  IF verification fails:
    PRESERVE valid findings and still-supported evidence.
    IF a safe, bounded and authorized correction is supported:
      CORRECT only the affected defect; REVERIFY the changed result.
    IF required guarantees remain unverified:
      REPORT INCOMPLETE or BLOCKED, not success.
      DO NOT retire the safeguard on that evidence.

  # S03.5 — Remove scaffolding only when replacement is safe.
  IF retiring or simplifying an existing mechanism:
    CONFIRM its required guarantees and any recovery needs
      remain covered, and the removal is authorized.
    PRESERVE useful evidence and the needed recovery path.
  REPORT actual results, residual risks and limitations.
```

### Explanation — S03.1–S03.5

1. **S03.1 — Protect the working environment.** Do not reproduce a failure by putting the working computer, valuable data or active sessions at credible risk of loss or interruption. Use existing evidence or a bounded disposable test. Before resource-intensive work, establish resource limits and stop conditions; if these cannot be established, leave that experiment blocked.
2. **S03.2 — Preserve valid work.** Identify the affected behavior or artifact and make the targeted correction. Retain verified results that remain relevant to the changed revision; do not discard the entire result because one part failed.
3. **S03.3 — Preserve intent and decisions.** Keep the main goal, current task, constraints, accepted decisions and authoritative source visible. Reuse existing authorization. Update obsolete decisions explicitly rather than preserving them as permanent instructions.
4. **S03.4 — Preserve demonstrated guarantees.** Bind results to the actual candidate and check. Verify the guarantees affected by a change, including the composition of reused tools. Model agreement, a clean Git diff or a green test count alone does not establish every promised property.
5. **S03.5 — Retire what no longer earns its cost.** Preserve the useful behavior, evidence and any needed recovery path when removing obsolete scaffolding. Existing code is not a reason to keep a mechanism, and expected future capability is not a reason to remove it prematurely.

### S03.3 — Preserve decisions while learning from evidence

**Decision rule:** Recover before reconsidering. A forgotten decision, new conversation, isolated defect, recurring failure, new idea and authorized change are different events. Preserve accepted decisions and their supporting evidence, evaluation criteria, test datasets, relevant tracking and verified outcomes. Investigating or testing an alternative does not authorize adopting it. The newest discussion, test result, implementation or agent report does not automatically supersede an accepted decision.

```text
PROCEDURE S03_3_PRESERVE_AND_REEVALUATE_DECISION(event, context):

  RECOVER the accepted product purpose, objectives, active task,
    constraints, requirements, decisions and prior authority.
  FIND the applicable accepted baseline and its rationale,
    evaluation function, test data, results, revision and
    relevant execution/failure tracking when available.
  IF records conflict:
    DISTINGUISH proposed, accepted, superseded, implemented
      and verified states using their actual authority and evidence.
    DO NOT use recency alone to choose the governing decision.
    IF a material owner-reserved conflict remains:
      HOLD only dependent work through DECIDE_AND_CONTINUE.

  IDENTIFY why reconsideration arose:
    IF context was forgotten, missing or resumed in a new session:
      RESTORE the accepted context; DO NOT redesign by default.
    ELSE IF an isolated defect or failed check appeared:
      CORRECT the affected behavior and REVERIFY;
      DO NOT reopen unrelated choices by default.
    ELSE IF failures recur or expose a systemic cause:
      INVESTIGATE the cause using relevant tracked evidence;
      REOPEN only decisions the findings materially affect.
    ELSE IF a credible severe or irreversible consequence appears:
      APPLY necessary safeguards immediately and investigate safely;
      DO NOT wait for repeated failures.
    ELSE IF conditions, requirements or verified capabilities change:
      IDENTIFY affected decisions and dependencies under S01.4.
    ELSE IF an interesting new idea or performance claim appears:
      TREAT it as a candidate for evaluation, not as an adopted change.
    ELSE IF the owner requests a new goal or decision:
      CHECK the requested scope and authority using S01.1.
    ELSE:
      PRESERVE the current decision; CONTINUE authorized work.

  FOR EACH candidate alternative worth evaluating:
    ASK which required outcome, risk or total cost it could improve.
    REUSE the baseline, evaluation function and representative
      repository test data when they remain applicable.
    IF criteria, environment or datasets differ materially:
      IDENTIFY the differences; DO NOT claim directly comparable
        results without a justified comparison.
    IF a safe bounded experiment is authorized and worthwhile:
      TEST in isolation without replacing the accepted baseline.
      RECORD the candidate, conditions, results, failed cases,
        uncertainty and evidence for later comparison.
    ELSE:
      REPORT what is unknown and why testing was skipped or blocked.

  COMPARE the candidate with the baseline against accepted
    outcomes, required assurance, risk, full cost and evidence.
  IF no supported improvement justifies change:
    KEEP the accepted decision and verified implementation.
  ELSE IF adoption is requested and authorized, and necessary
          criteria and plan approvals are satisfied:
    UPDATE only the affected accepted decisions and dependencies.
    PRESERVE still-valid evidence and work; IMPLEMENT and VERIFY
      only the authorized change.
  ELSE:
    REPORT an evidence-backed recommendation or experiment;
    DO NOT silently promote it to an accepted product change.

  RETAIN useful decision rationale, evaluation method, test data,
    tracking and verified results in existing project records.
  DO NOT create duplicate records or track data without a
    decision, recovery or improvement purpose.
  RETURN the actual preserved/changed decision, evidence,
    affected work and any remaining limits.
```

**Examples:** Resuming tomorrow is context recovery, not a reason to choose a new design. One failed test generally calls for a targeted correction, while recurrent failures warrant root-cause evaluation; a credible severe failure can warrant immediate attention. A social-media claim that an algorithm is 20% faster may justify a bounded experiment on the actual workload, but neither the claim nor a favorable test automatically authorizes replacement. Reuse repository evaluation functions, datasets and tracking to make comparisons repeatable and to improve future decisions.

**Relationship to other principles:** S01.1 locates the request within the accepted hierarchy. S01.4 identifies when evidence reopens an affected decision. S02.2–S02.4 limit risk and investigation effort. S03.3 retains accepted context and comparable evidence throughout. S03.4 verifies any authorized change. This algorithm is decision guidance, not a mandatory script, universal new record format or autonomous change authority.

## Apply the seven engineering principles

The existing F01–F07 IDs and file paths remain stable. Each is an application of the governing principles, not a competing goal.

| ID | Engineering principle | Main connection |
| --- | --- | --- |
| [F01](01-deterministic-first.md) | Deterministic first | 節事: use the simplest reliable mechanism; 持盈: verify its oracle. |
| [F02](02-context-continuity.md) | Context continuity | 持盈: retain the overall intent; 守時: update stale decisions. |
| [F03](03-independent-verification.md) | Independent verification | 持盈: establish required guarantees; 節事: match checks to consequence. |
| [F04](04-evidence-driven-evaluation.md) | Evidence-driven evaluation | 守時: act on relevant evidence; 持盈: preserve demonstrated achievements. |
| [F05](05-risk-based-prioritization.md) | Risk-based prioritization | 節事: choose worthwhile work; 持盈: protect against credible severe loss. |
| [F06](06-sufficient-quality.md) | Sufficient quality | 節事: stop optional expansion; 持盈: retain required assurance. |
| [F07](07-composition-before-construction.md) | Composition before construction | All three: use current capabilities, justify new work and preserve required behavior. |

## Resolve ambiguity and conflict

A **required criterion** comes from applicable instructions, accepted task requirements or an established safety boundary. An AI preference or newly suggested improvement is not automatically required. A **material uncertainty** is one whose answer could change authority, the intended outcome, a required criterion, exposure to loss or interruption, or the choice between approaches.

Apply the following decision order. Required constraints, the primary outcome and required assurance must all be satisfied for completion; the order is not permission to skip any of them.

| Order | Agent behavior |
| --- | --- |
| 1. Authority and boundaries | Follow the applicable instruction hierarchy, authorized scope and established safety boundaries. This catalog grants no additional permission. |
| 2. Intent and outcome | Use the current accepted objective and priorities. Resolve lower-level preferences in its favor within those boundaries. |
| 3. Required evidence | Establish the applicable acceptance criteria against the actual result. Missing required evidence remains missing. |
| 4. Discretionary effort | Choose additional work by expected benefit and full cost, then stop when it is not worthwhile. |

**Default responsibility:** Own decisions within the user's existing authorization. Technical uncertainty is work to investigate and resolve, not a reason to return an already-delegated task to the owner. For a material decision, use the following procedure; routine actions do not require a separate ritual.

```text
PROCEDURE DECIDE_AND_CONTINUE(action):

  RECOVER accepted outcomes, constraints, required assurance,
          evidence, owner-reserved decisions and actual authority.
  REUSE decisions and approvals already given.
  SET work limits and safety boundaries from applicable context.

  RECORD attempted approaches, observed results and known facts.
  REPEAT while a material decision remains AND a bounded, useful
         investigation, compliant action or owner decision is pending:

    IDENTIFY the material unknowns that could change the choice.
    INSPECT relevant available sources and actual project state.
    RUN safe, bounded checks ONLY when authorized and worthwhile.
    STOP searching when evidence suffices or more investigation
      would not reasonably change the decision.

    IDENTIFY workable options.
    REJECT options violating any required outcome, assurance,
           safety boundary, accepted requirement or authority.

    IF an evidence-supported compliant option is authorized:
      SELECT the smallest sufficient option independently.
      STATE material assumptions and limits.
      EXECUTE only the authorized action.
      VERIFY actual behavior against accepted criteria.

      IF required verification passes:
        REPORT completion with observed evidence.
        RETURN COMPLETE.

      RECORD the failed check and affected requirement.
      PRESERVE valid results and still-supported evidence.
      IF a distinct, supported, bounded and authorized correction
         or alternative can address the failure:
        APPLY the targeted correction or select the new candidate.
        UPDATE the recorded candidate and evidence.
        CONTINUE to re-evaluate and verify the changed result.
      DO NOT rerun an unchanged failure without new evidence.
      REPORT INCOMPLETE or BLOCKED using F06; never claim success.
      CONTINUE unaffected authorized work.
      RETURN.

    IF a genuinely owner-reserved decision or additional authority
       is necessary, and that decision was not already delegated:
      IDENTIFY precisely what only the owner can decide.
      PRESENT relevant evidence, viable options, consequences
              and a supported recommendation where possible.
      ASK only for the missing decision; HOLD only this action.
      CONTINUE unaffected authorized work.
      RETURN BLOCKED.

    IF another authorized investigation or remediation has
       a justified chance of resolving the remaining gap:
      PERFORM that distinct, safe, bounded step.
      RECORD the new evidence or failed attempt.
      IF no progress remains feasible:
        REPORT INCOMPLETE or BLOCKED using F06.
        CONTINUE unaffected authorized work.
        RETURN.
      CONTINUE.

    ELSE:
      REPORT the specific unmet criterion, unavailable evidence
             or infeasible requirement without claiming success.
      CONTINUE unaffected authorized work.
      RETURN INCOMPLETE_OR_BLOCKED.

  REPORT any unmet required criteria and which applicable
         safety, effort or authorization limit prevented progress.
  DO NOT silently waive requirements or declare success.
  CONTINUE unaffected authorized work.
  RETURN INCOMPLETE_OR_BLOCKED.
```

An ambiguity alone does not make a decision owner-reserved. A changed technical preference alone does not require approval. An agent must not silently change accepted requirements, approval status, safety boundaries or the task's authority. The procedure guides judgment; it does not grant new permission or replace applicable instructions.

## Use and maintenance

Read this index for direction and the relevant F document for the decision at hand. Link to the authoritative source instead of maintaining copies in every prompt. The catalog specifies guidance, not a new engine, hook, mandatory meeting, universal test quota or required review count.

The existing EJJ MD v1 envelope and advisory metadata remain. A consuming task supplies its actual authority and acceptance policy. Decision statements, pseudocode and numbered explanations define the rules together; diagrams summarize them. Pseudocode describes intended agent behavior, not executable enforcement. If they disagree, treat that as a documentation defect and apply the applicable instructions while resolving it.

[Traceability](TRACEABILITY.md) maps all numbered explanations to the prior foundations and this discussion. [Rewrite review](reviews/2026-11-28-rewrite.md) records the requested three review rounds. These are records of this revision, not additional paperwork required for every task.

