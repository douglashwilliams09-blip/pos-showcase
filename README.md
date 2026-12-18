# Personal Operating System
### Context that helps you decide, act, and learn.

A public showcase of a personal AI system built around persistent contextual memory, a knowledge graph, source-grounded retrieval, and feedback-informed recommendations.

**Builder:** Douglas Williams  
**Project status:** Working system under active development; reliability and evaluation remain ongoing work.

## The problem

Useful context is scattered across conversations, documents, tasks, and calendars. Remembering information is only one part of the challenge. The harder part is connecting it to a decision at the right moment, carrying that decision into action, and learning from the result.

POS explores that bridge: **capture → context → judgment → action → feedback**.

Its goal is intentional action with less coordination effort. Knowledge volume and automation counts are supporting measures, rather than evidence of success on their own.

## Architecture

```mermaid
flowchart TD
    A["Capture: documents and conversations"] --> B["Context: sources, entities, relationships"]
    B --> C["Reasoning: retrieval and synthesis"]
    C --> D["Execution: tasks and calendar context"]
    D --> E["Feedback: actions and reported outcomes"]
    E --> B
```

### Persistent context
Neo4j Aura holds structured context and relationships. Source references and dates help distinguish a user statement, an AI suggestion, an accepted decision, and a reported result.

### Retrieval and synthesis
Semantic, lexical, and graph-based retrieval provide complementary paths to evidence. The answer layer should explain mechanisms and implications while preserving the difference between intended behavior and demonstrated functionality.

### Execution support
Tasks, calendar context, and a daily interface connect reasoning to work. A stored preference is a requirement to honor; it is not proof that scheduling or execution is automatically enforced.

### Feedback
Reported experience can inform later recommendations. A useful feedback loop connects an observation, a recommendation, an action, and a subsequent report. A helpful example demonstrates local usefulness; sustained reliability and causal benefit require additional evidence.

Implementation technologies include Python, Neo4j Aura, OpenAI APIs, GitHub workflows, and Render-hosted services. These identify components in the private build; they do not establish that every integration works continuously.

## Illustrative experience — entirely synthetic

A fictional user reports that preparing a work surface in the evening makes the following morning easier. The assistant later recommends a short evening setup. The user follows it and reports an easier start.

The useful inference is a testable working hypothesis: reducing preparation at the moment of action may lower initiation effort. The next recommendation can use that context while remaining open to contrary feedback.

**This example is invented for demonstration. It contains no production records, real conversations, or measured product results.**

### Synthetic example data

```json
{
  "synthetic": true,
  "notice": "Entirely fictional demonstration; no production data or measured results.",
  "observation": {
    "id": "demo-observation-01",
    "date": "2030-01-10",
    "assertionType": "USER_ASSERTED",
    "text": "Preparing my work surface last evening made this morning easier."
  },
  "recommendation": {
    "id": "demo-recommendation-01",
    "date": "2030-01-11",
    "assertionType": "AI_SUGGESTED",
    "basedOn": ["demo-observation-01"],
    "text": "Consider a brief evening setup before tomorrow's work."
  },
  "actionReport": {
    "id": "demo-action-01",
    "date": "2030-01-12",
    "assertionType": "USER_ASSERTED",
    "recommendationId": "demo-recommendation-01",
    "text": "I did the evening setup."
  },
  "outcome": {
    "id": "demo-outcome-01",
    "date": "2030-01-12",
    "assertionType": "USER_ASSERTED",
    "actionId": "demo-action-01",
    "text": "It felt easier to get started.",
    "causalEffect": "not established"
  }
}
```

## What exists, and what remains to prove

The private implementation contains ingestion workflows, graph-backed context, hybrid retrieval, a daily interface, task/calendar integration paths, and records of user-reported feedback.

The project has examples of useful feedback-informed recommendations. It has also encountered capacity constraints, instrumentation gaps, and inconsistent answer quality. Continuous operation, complete feedback capture, and repeatable net benefit are ongoing validation targets.

The public materials distinguish design intent, implemented paths, individual reported experiences, and broader claims about effectiveness. There is no claim here of a fully autonomous assistant, proven clinical benefit, or consistently superior answers.

## Design lessons

- **Trace the original source.** An extracted summary can omit the part that changes the interpretation.
- **Keep state and intent distinct.** A requested capability is not a deployed capability.
- **Match context to the question.** A conceptual explanation should not become an unrequested telemetry audit.
- **Measure the right layer.** A missing tracking relationship can indicate an instrumentation gap rather than absence of real-world behavior.
- **Evaluate net value.** Useful actions, useful insights, and maintenance effort matter more than graph size alone.

## Evaluation approach

Separate four questions:

1. **Does the software function?** Verify ingestion, source preservation, retrieval, and the relevant interface path.
2. **Does context affect recommendations?** Trace an observation through a later recommendation and reported action.
3. **Does operation persist?** Inspect scheduled execution, gaps, errors, and freshness across an explicit window.
4. **Does the user benefit?** Examine meaningful actions, useful insights, friction, and maintenance effort.

Passing one layer does not establish the others.

For answer comparisons, use a fixed question set and identical evidence for alternative writers. Preserve any historical answer unchanged: a newly generated control is not a historical baseline. Model reviewers can provide useful signals, but their scores and preferences can disagree. Small development suites do not prove general superiority.

Do not invent a pre-system baseline. Track attributable contributions where possible, include unhelpful outcomes, and account for maintenance costs. Individual reports support bounded conclusions; they are not randomized evidence of broad causal benefit.

## Public-data boundary

This is a standalone documentation showcase with a fresh history. It contains original explanatory material and explicitly fictional examples. It is not a fork, production deployment, or runnable release of the private system.

Excluded from this repository:

- Production source code and private repository history.
- Database exports, real node identifiers, embeddings, and conversation transcripts.
- Personal health, financial, family, employment, or scheduling records.
- Credentials, tokens, connection strings, internal application URLs, and operational logs.
- Third-party source documents or employer-confidential material.

The example uses synthetic identifiers and dates. It is not an anonymized copy of production records. No production screenshot is included.

This repository has no live service or database connection. Sharing it does not grant access to the private implementation or its database. Future changes should be reviewed against this boundary before publication.

The source implementation remains private. No open-source license is granted by this showcase.
