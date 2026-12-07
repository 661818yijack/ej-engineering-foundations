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

### S01.1 — Anchor decisions in the hierarchy of intent

#### Principle
Preserve the accepted purpose. Interpret a new request at its proper level; do not silently replace higher-level goals or unrelated commitments.

#### Algorithm — Interpret the request

```text
PROCEDURE S01_1_INTERPRET_REQUEST(request, accepted_context):

  RECOVER relevant accepted organizational operating principles,
    product purpose, strategic objectives, delivery commitments,
    requirements, constraints, current feature/component/task,
    prior decisions, verified results and authorization.
  REUSE existing context; do not demand new documents for routine work.
  LOCATE what the request concerns:
    operating principle / product / objective or commitment /
    feature or component / internal behavior / active task.
  IDENTIFY the requested activity and operation:
    DISCUSS, RESEARCH, DESIGN, PLAN, EXPERIMENT, IMPLEMENT, DEPLOY;
    CONTINUE, INVESTIGATE, REFINE, CORRECT, CHANGE, CREATE, STOP.
  RESOLVE references from the current conversation and records,
    not from isolated keywords or the most recent message alone.

  IF the necessary context was lost:
    RESTORE the last applicable accepted state; do not redesign.
  IF an exploration or experiment is requested:
    PERFORM only the authorized investigation or test;
    DO NOT turn findings into a new goal or adopted change.
  ELSE IF the request explicitly changes an accepted decision or goal:
    CHECK which level, dependent work and owner authority it affects.
    IF the change is authorized:
      REVISE only the affected accepted decisions and dependencies.
    ELSE:
      USE DECIDE_AND_CONTINUE for the missing owner-reserved decision;
      HOLD only dependent action.
  ELSE IF the request conflicts with accepted constraints or
          leaves a material owner-reserved outcome undecided:
    RECOVER relevant decisions first; HOLD only the affected action
      if the conflict still needs an owner decision.
  ELSE:
    CONTINUE the requested activity within accepted intent and authority.

  SELECT the procedure for the requested activity;
    available tools or write permission alone do not expand its scope.
  VERIFY the requested result and preservation of unaffected goals.
  REPORT any decision changed, evidence and remaining limits.
```

#### Explanation with examples

- **Product and task are different levels.** CROW is the product. A quarterly feature delivery and the design of one component support that product; neither silently changes its purpose. Objectives describe *why and when*; features/components and their logic, data and configuration describe *what and where*.
- **"Design CROW F03."** Produce the component design under accepted requirements. Do not rewrite the product goal or begin implementation merely because GitHub writes are available.
- **"Research another classifier."** Investigate its relevance to the current objective. A research question is not a new product goal.
- **"Yesterday, where did we stop?"** Recover accepted decisions and the active task. Do not restart discovery or pick a newer unapproved draft over an accepted record.
- **"CROW will now provide a different service."** Treat this as a proposed higher-level change. Check the stated authority, impacts and needed owner decisions before revising dependent plans.

**Relationship to S03.3:** S01.1 interprets a request within accepted intent; S03.3 preserves valid decisions and supporting evidence across work and revisits them when justified. This principle does not require a new Skill, hook or persistent database.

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

  # S02.5 — Complete the requested work; stop optional expansion.
  SELECT the least sufficient compliant approach for the
    actually requested deliverable, not every permitted action.
  APPLY S02_5_REQUEST_AUTHORITY_AND_READINESS to distinguish
    advisory work, bounded tests and substantial execution.
  VERIFY required acceptance for the requested deliverable.
  IF the observed result meets all required criteria:
    DELIVER COMPLETE with evidence; STOP optional work.
  ELSE:
    REPORT INCOMPLETE or BLOCKED using F06; do not imply success.
```

### Explanation — S02.1–S02.5

1. **S02.1 — Ask what can be omitted.** For a material proposed capability, ask “If we leave this out, which agreed outcome or required constraint would fail? What already covers it? What is the least observable behavior and evidence that would close the remaining gap?” Check existing or composed capabilities with [F07](07-composition-before-construction.md). An existing solution, an explicit limitation or a partial result is sufficient when it meets the agreed criteria and required assurance under [F06](06-sufficient-quality.md). Omit or defer an addition when those conditions already hold. Otherwise address only the remaining gap. Stop comparing once the decision has sufficient support.
2. **S02.2 — Prioritize demonstrated need.** Prefer recurring, consequential problems with usable evidence. A rare but credible severe or irreversible failure can justify a safeguard without deliberately reproducing the damage. Describe that rationale separately from measured frequency.
3. **S02.3 — Count the full cost.** Consider engineering time, model input and output, execution resources, integration, maintenance and delayed useful work. A small adapter can be worthwhile when it reduces the total burden; fewer lines of code alone do not establish lower cost. Likewise, short instructions or documentation are not automatically cheaper if they increase agent confusion, owner interruptions, defects or rework.
4. **S02.4 — Gather evidence for a decision.** Before another search, experiment or review, name the unresolved question and how its answer could change the choice. Reuse available evidence and choose a bounded, safe check. Stop discretionary investigation when it no longer changes the decision.
5. **S02.5 — Stop at sufficient quality.** Deliver exactly the requested and authorized outcome with required assurance, then stop optional work whose benefit does not justify its cost. Tool access does not authorize unrequested implementation; substantial execution requires any applicable owner-approved plan. Budget exhaustion does not convert missing evidence into success; use the completion states in F06.

### S02.5 — Complete requested work with sufficient assurance

#### Principle
Complete the requested, authorized outcome with required evidence. Stop when sufficient; do not turn permission into an unrequested action.

#### Algorithm — Requested action and execution boundary

```text
PROCEDURE S02_5_REQUEST_AUTHORITY_AND_READINESS(request, context):

  RECOVER the requested deliverable, accepted intent and problem,
    available context, required criteria, Definition of Done,
    delegated technical decisions, authority and existing approvals.
  IDENTIFY the activity: DISCUSS, RESEARCH, DESIGN, PLAN,
    EXPERIMENT, IMPLEMENT, DEPLOY, or a routine direct action.
  DISTINGUISH authorization (may act) from request (should act).
  REUSE owner decisions and plan approvals already accepted.

  IF the request is to discuss, research, design or plan:
    FILL relevant technical gaps and produce that deliverable.
    ASK the owner only for a materially missing owner-reserved choice.
    DO NOT implement or deploy merely because write access exists.
  ELSE IF the request is to try a candidate or run a POC:
    CHECK safety, limits and the scope of delegated experimentation.
    RUN only worthwhile, requested or otherwise delegated tests.
    REPORT comparison and limits; DO NOT silently adopt the result.
  ELSE IF the request is substantial implementation or deployment:
    CHECK accepted owner intent and problem framing, material
      requirements, context, completion criteria and plan approval.
    HELP complete missing technical details and draft the plan.
    IF a substantial execution plan lacks required owner approval,
        or a product-level decision/extra authority is missing:
      REQUEST only that missing approval/decision.
      HOLD dependent implementation; CONTINUE independent
        authorized preparation and checks.
    ELSE:
      EXECUTE the accepted plan within delegated boundaries.
      TEST, CORRECT supported defects and REVERIFY affected results.
  ELSE IF a routine small action is requested and authorized:
    PERFORM it directly without a new planning/approval ceremony.
  ELSE:
    REPORT the applicable boundary and any missing authorization.

  ASSESS the actual requested deliverable against its accepted
    criteria using F06; distinguish COMPLETE, INCOMPLETE, BLOCKED.
  STOP optional expansion once the required result is demonstrated.
  NEVER claim implementation, adoption or verification not performed.
```

#### Explanation with examples

- **"Research three algorithms and recommend one."** Research, compare and recommend; do not modify product code even when the agent has repository write access.
- **"Design CROW F03."** Complete the design and its acceptance rationale; implementation is a separate activity.
- **"Try the new algorithm."** A safe authorized experiment can be performed, but a better benchmark does not by itself approve adoption.
- **"Implement F03" with requirements but no approved substantial plan.** Resolve technical details, prepare the plan and ask the owner for plan approval; hold implementation that depends on it.
- **"Implement the approved F03 plan."** Execute, test, repair and verify within accepted scope without asking again for already delegated technical choices.
- **"Fix the README typo."** Apply the small authorized correction and verify; do not require an elaborate plan.

The human owns accepted intent, problem framing, material product trade-offs and approval of substantial execution plans. The agent helps complete requirements, context, technical gaps, plans and Definition of Done, then independently executes approved work within authority. Approval is reused where already given, never manufactured by an agent.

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

#### Principle
Preserve accepted decisions, valid work and the evidence behind them. Reconsider only affected decisions when a justified change is supported and authorized.

#### Algorithm — Recover, evaluate and preserve

```text
PROCEDURE S03_3_PRESERVE_AND_REEVALUATE_DECISION(event, context):

  RECOVER the accepted product purpose, objectives, requirements,
    active task, authority and relevant decisions.
  FIND the applicable accepted baseline, rationale, evaluation
    function, representative test data, result revision and
    useful execution/failure tracking already stored in the project.
  IF records conflict:
    DISTINGUISH PROPOSED, ACCEPTED, SUPERSEDED, IMPLEMENTED and
      VERIFIED by actual acceptance and evidence, not timestamp.
    IF an owner-reserved conflict persists:
      HOLD only affected work through DECIDE_AND_CONTINUE.

  IDENTIFY why the decision is being revisited:
    CASE CONTEXT_LOSS:
      RESTORE the accepted context; CONTINUE without redesign.
    CASE SEVERE_RISK:
      HOLD risky action immediately where already authorized;
      APPLY only safe non-destructive measures within authority.
      CHECK real isolation, resource exposure and stop limits
        under S03.1 before risky experiments.
      REQUEST missing authority before disruptive live remediation.
      DO NOT treat urgency as permission to change accepted scope.
    CASE FIRST_FAILURE:
      DIAGNOSE whether the candidate, verifier/oracle or
        environment failed before editing an implementation.
      IF a defect is supported and correction is authorized:
        CORRECT only the affected defect; REVERIFY.
      ELSE:
        INVESTIGATE bounded uncertainty; do not assume code is wrong.
    CASE RECURRING_FAILURE:
      USE tracked failures to investigate a potential systemic cause.
      REOPEN only affected decisions when evidence justifies it.
    CASE CHANGED_CONDITIONS:
      APPLY S01.4 to affected decisions and dependencies only.
    CASE NEW_IDEA:
      TREAT a reported improvement as a candidate, not a new
        approved goal or an adopted solution.
    CASE OWNER_CHANGE:
      CHECK the requested level and authority under S01.1.
    OTHERWISE:
      KEEP the accepted decision; CONTINUE authorized work.

  IF a candidate alternative could change a material decision:
    REUSE the repository evaluation function, baseline and test
      dataset when they remain relevant.
    IF workload, environment or criteria materially differ:
      MARK results as not directly comparable until justified.
    IF a safe bounded experiment is requested or delegated:
      TEST separately without replacing the accepted implementation.
      RECORD conditions, observed results, failed cases and limits.
    COMPARE required outcomes, risks, evidence and total cost.
    IF adoption is requested and authorized, with any required
        plan approval and sufficient verification:
      CHANGE only affected accepted decisions and dependent work.
      VERIFY the changed result; PRESERVE still-valid evidence.
    ELSE:
      KEEP the accepted baseline; REPORT findings or recommendation.

  RETAIN useful decision rationale, evaluations, datasets, tracking
    and results through existing project records where appropriate.
  DO NOT create duplicate records or collect irrelevant data.
  REPORT preserved/changed decisions, observed evidence and limits.
```

#### Explanation with examples

- **"What did we decide last night?"** This is context recovery, not evidence that the old design failed. Restore the accepted decision and current work.
- **One test fails.** Determine whether the implementation, test oracle or environment caused it before changing code. Correct the supported defect; do not redesign CROW.
- **The same failure keeps recurring.** Use the recorded runs and failure data to identify a systemic cause. A credible severe failure can justify immediate protective *holds* even on its first occurrence; urgency never grants new modification authority.
- **"I saw on X that this algorithm is 20% faster; let's try it."** Check what workload was measured. Run a safe comparison with our baseline and repository evaluation function if worthwhile and authorized. Report the result; do not automatically replace the accepted design.
- **A new candidate wins.** Preserve the prior dataset and results, check comparable operating conditions, and adopt only if the change is within the requested scope and required human approvals.
- **A scratch directory is called 'disposable'.** It is not necessarily isolated: verify exposure to valuable data, host disk and active sessions and enforce relevant limits before the test.

**Related clauses:** S01.1 locates the request; S01.4 determines whether new evidence changes a decision; S02 limits investigation cost; S03.1 protects the environment; S03.4 verifies affected guarantees. This pseudocode is guidance, not an automatically executed hook or a new mandatory record format.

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

    IF an evidence-supported compliant option fits the requested
       activity, current authorization and required plan approval:
      SELECT the smallest sufficient option independently.
      STATE material assumptions and limits.
      EXECUTE only work within that accepted boundary.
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

