# Agent architecture

**English** · [Русский](<ru_docs/agent architech.md>)

![Agent architecture diagram](<agent architech.svg>)

Solid lines and boxes show what the project implements today. Dashed outlines and lines show the proposed architecture for supporting dozens of personas and scenarios reliably. Red labels mark gaps in the current implementation.

## 1. How the client avatar works

The client avatar is an LLM agent. On each turn, it receives the client profile, relevant conversation history, and the Relationship Manager’s (RM’s) latest message.

### A single turn

1. The RM sends a `message`. If `scenario_id` is omitted, the service creates a new scenario.
2. `AgentService` retrieves the most recent window of conversation history from SQLite. In `sqlite_vec` mode, it also retrieves semantically similar earlier messages from the same session.
3. The service assembles the prompt from `customer.md`, the retrieved context, the conversation history, and the RM’s latest message.
4. `ChatOpenAI` calls the configured OpenAI-compatible model.
5. The model returns an `AgentResponseData` object with the visible `reply`, the hidden intent stored in `intetions` (the current runtime field name), and the `state`, `trust`, `purchase_probability`, and `done` fields.
6. Pydantic checks field types and numeric bounds. The service then stores the RM’s message and the client’s full JSON response in SQLite.
7. The frontend displays `reply`, and the API also returns the internal signal. When `done` becomes `true`, the UI automatically requests a supervisor report.

### Current limits on state tracking

The LLM generates `state`, `trust`, `purchase_probability`, and `done`. The code checks the format of these fields. They provide feedback within the simulation, and each turn leaves their values up to the model.

A deterministic state machine would define permitted states and transitions. The LLM would propose transitions, and the code would decide which ones to apply.

## 2. Managing personas and scenarios

The current implementation keeps four kinds of information in `backend/agent/customer.md`.

- Persona facts, including experience, capital, current broker, and preferences
- The client’s voice and behavior
- Objections and unstated needs
- The progression of a specific sales scenario

### Proposed workflow for creating and updating artifacts

1. A domain owner creates a persona or scenario in `draft` status. Each artifact has an ID, a version, an owner, and a short explanation of the change.
2. Automated checks validate the schema, references, ID uniqueness, version compatibility, and required fields.
3. Sales and compliance specialists review the change. Significant changes require a new or updated test case.
4. An evaluation runs on a fixed dataset and compares the results with the baseline. The bundle must pass this check before it can be marked `approved` and deployed to production.
5. At the start of a session, the runtime resolver selects a bundle and records its exact artifact IDs and versions in the scenario and its trace. The session uses that bundle until it ends.
6. Each release publishes a new immutable version. This makes previous conversations reproducible, keeps a change history, and makes rollback quick.

Prompts, runtime, and tests can all reference the same versioned bundle as the source for persona and scenario facts.

## 3. What the scores measure

| Type | Source | Intended use | Limits |
| --- | --- | --- | --- |
| Client signal | `state`, `trust`, `purchase_probability`, and `done` from the client LLM | Feedback within the simulation | The model playing the client generates the signal. |
| Supervisor report | An LLM using the complete visible conversation, `supervisor.md`, and the report contract | Coaching through an overall score, message-level feedback, and recommendations | The score reflects the model’s judgment. |
| Offline evaluation | Deterministic checks and LLM judges applied to versioned datasets | Comparing models, prompts, and configurations | Results apply to the conversations covered by the datasets. |

### How the supervisor report is generated

When the service receives `POST /api/v1/scenarios/{id}/analysis`, it loads the **entire visible conversation** for that scenario. The prompt includes the following inputs.

- The sales coaching rules from `backend/agent/supervisor.md`
- The client profile from `backend/agent/customer.md`
- The machine-readable report contract
- The numbered sequence of RM and client messages

The same LLM returns `SupervisorAnalysisData` with an overall score from 0 to 100, a summary assessment, a score or signal from 0 to 10 for each message, and prioritized recommendations. The code checks that the report covers every message in the original order, attributes each message to the correct speaker, and uses Russian for human-readable text. A failed check triggers one retry with a stricter contract.

The client avatar and the supervisor share the configured application model. Automated checks cover report structure and language. Score justification, rubric coverage, and factual accuracy still require human review. The current report is suitable for coaching. Using it for KPIs, employee rankings, or personnel decisions would require independent validation.

### What would make evaluations more reliable

- A representative, expert-labeled reference set of conversations for each scenario type
- Calibration against independent expert ratings, including review of disagreements, false positives, and false negatives
- An independent judge model or two blinded human reviewers for a held-out sample
- Documented quality thresholds and a process for reviewing disagreements
- Separate criteria for coaching and management reporting

A reproducible evaluation process records agreement with experts, tracks changes, and ties each recommendation to specific messages in the conversation.

## 4. Testing the system and catching regressions

### Current checks

1. **Contract tests.** `pytest -q tests` checks the API, SQLite storage, Pydantic schemas, structural errors, rules, and supervisor retry logic. These tests run offline and are deterministic.
2. **Offline evaluation.** `evals/` contains five datasets and 30 cases covering basic dialogues, objections, aggressive sales tactics, long conversations, and consistency. Deterministic evaluators check structure, field constraints, `done`, breaks in role, and prompt leakage. LLM judges assess persona adherence, realism, consistency of intentions, and conversation progression.
3. **Repeated runs and comparisons.** `python -m evals.cli run --dataset all --runs N` collects pass rates, means, minima, maxima, and variability. `python -m evals.cli compare <baseline> <candidate>` detects regressions in quality, latency, token usage, and cost.
4. **Production observability.** With Langfuse configured, each client turn is linked by `scenario_id`. Traces record the agent, retrieval, and generation. Common patterns for personal data and credentials are masked before export.

### Limits of the current checks

- Offline evaluation runs in a separate harness from `AgentService`. Its results measure avatar behavior in that harness. Full runtime coverage would require integration with the production pipeline.
- The runtime contract uses `intetions`, while the evaluation contract uses `intentions`. Multiple artifacts would benefit from a shared, versioned schema with one field name.
- Evaluation results record model, prompt, and dataset versions. Version compatibility requires a manual check before comparing runs.
- Running tests and evaluations on pull requests and enforcing release thresholds are planned CI features.

### Proposed release checks

Use one release process for changes to code, prompts, personas, scenarios, rubrics, models, or settings.

```text
Change → contract tests → evaluation against baseline → review → CI gate →
immutable release bundle → production monitoring → dataset feedback → next version
```

- Block releases with critical structural or compliance failures.
- Block a release or require explicit approval when pass rates or judge scores regress beyond an approved threshold.
- Compare baselines and candidates with compatible dataset, rubric, prompt, and model versions.
- After release, make the bundle ID, trace, changelog, and rollback to the previous version available.
- Turn production incidents and expert feedback into reviewed test cases before the next release.

LLM behavior is stochastic. Versioned contracts, expert-calibrated evaluations, CI checks, observability, and quick rollback help manage that variability.

## 5. Where to find the implementation

- [Diagram](<agent architech.svg>) shows the full flow, including implemented and proposed components.
- [Agent orchestration](backend/app/agent_service.py) assembles context, calls the LLM, and stores each turn.
- [Client profile](backend/agent/customer.md) and [supervisor rules](backend/agent/supervisor.md) contain the current prompts.
- [Supervisor analysis](backend/app/supervisor_analysis.py) generates the coaching report according to the [report contract](backend/app/supervisor_contract.py).
- [Evaluation framework](evals/README.md) covers datasets, evaluators, runs, and comparisons.
