# Agile Delivery Strategy: Omnichannel Order Fulfilment Platform

## Task 7: Technical Reflection

| | |
|---|---|
| **Name** | K. Nikhil |
| **Reg No** | 192525307 |
| **Course** | CSA1010 - Software Engineering |
| **Slot** | D |

## Overview

This task reflects on the Agile delivery simulation for the platform. It covers the most important project-management decision, what changed between Sprint 1 and Sprint 2, the remaining risks, an ethical concern, and the checks needed before using the strategy with a live team.

## Key Decision

The core fulfilment journey was best protected by three choices:

- Saving each order first
- Using an idempotency key
- Building against a payment mock before the sandbox was available

A simulated timeout on Day 5 showed that retries created duplicate orders. This was fixed by Day 8, before real payment integration.

## Sprint 1 to Sprint 2 Learning

| Sprint 1 assumption | What the data showed | Change for Sprint 2 |
|---|---|---|
| 24 points can be completed | 21 points were completed | Plan from measured velocity, adjusted for team changes (22 points for two teams) |
| External approvals will arrive in time | Story C was blocked for 2 days | Make approvals part of the Definition of Ready |
| One senior reviewer is enough | Story C waited 1 day for review | Rotate reviewers and add a second reviewer |
| Work will flow steadily | Total WIP reached 4 on Days 3–5 | Finish blocked work before pulling new work |

## Remaining Risks

| Risk | Response |
|---|---|
| Loss of payment expertise | Pair two engineers and keep a payment runbook |
| Late or mismatched APIs between teams | Agree contracts early and run contract tests |
| No spare capacity before launch | Keep deferred features out and check velocity each sprint |
| Team Beta onboarding | Start with small, well-defined stories |
| Scanner reliability | Keep manual SKU entry as a fallback |

## Ethical Concern: Developer Workload Pressure

The launch date is fixed, one payments engineer is unavailable and the scope has grown. This could lead to long hours, skipped tests or unsafe payment changes. The response is to:

- Reduce scope instead of forcing overtime
- Keep testing in the Definition of Done
- Let developers raise concerns without blame
- Not use velocity to rank individuals

## Checks Before Live Use

| Check | Pass condition |
|---|---|
| Interview warehouse, finance, support and customer representatives | Simulated findings are confirmed or corrected |
| Run a pilot and measure velocity over two sprints | Forecast is based on real team data |
| Test retries and duplicate webhooks on the payment sandbox | No duplicate charge or order |
| Load test checkout at three times normal traffic | Response time under 2 seconds for 95% of requests |
| Test barcode scanners in the warehouse | Correct items accepted, wrong items rejected |
| Run API contract and regional tax tests | All tests pass |
| Check checkout accessibility (WCAG 2.2 AA) | No major accessibility failure |
| Review the plan with stakeholders and the team | Scope, capacity and go/no-go rules are agreed |
