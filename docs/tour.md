# From an event to a reviewed response

[Back to VIGIL](../README.md) · Demo screenshots with fictional data. Open any image for a closer look.

## 1. Inspect incoming events

Start with the event log from NEXORA. Look at the actor and time before deciding whether several entries belong together.

[![Inspect incoming events](screenshots/events.png)](screenshots/events.png)

## 2. Read the detection rule

A rule defines what counts as suspicious. Review the condition before treating an alert as evidence of account misuse.

[![Read the detection rule](screenshots/rule.png)](screenshots/rule.png)

## 3. Review the proposed action

An analyst can propose revoking a key. An administrator must give a reason and cannot approve their own proposal. Simulated incidents stay inside the demo.

[![Review the proposed action](screenshots/incident.png)](screenshots/incident.png)

## Verify the behavior

[Approval logic](../src/lib/response.ts#L103) · [Concurrent decisions test](../tests/unit/pipeline.test.ts#L214)
