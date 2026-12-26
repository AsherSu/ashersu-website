---
title: "How to Identify the Real Business Problem Behind a Requirement"
date: 2026-07-13T19:44:00+08:00
description: "A practical method for turning solution-shaped requests into explicit goals, constraints, edge cases, and verifiable acceptance criteria."
categories:
  - Engineering Practice
tags:
  - Requirements Analysis
  - System Design
  - Communication
  - Acceptance Criteria
draft: false
---

Customer requests are often phrased as solutions: "add a button," "provide another route type," or "make the task faster." Implementing the sentence literally can deliver a feature without solving the underlying problem.

## Start with the user's goal

Rewrite the request in this form:

```text
When a specific user is in a specific situation,
what task are they trying to complete,
what currently prevents them from completing it,
and what observable result defines success?
```

For example, a request for manual waypoint insertion may actually come from inaccurate route altitude over uneven terrain. The more direct solution could be denser DEM sampling and a better simplification algorithm rather than asking users to edit every point.

## Separate the requirement, solution, and constraints

- Requirement: the business problem that must be solved.
- Solution: one proposed implementation.
- Constraints: protocol, device, time, cost, security, and compatibility limits.

When these are mixed together, a temporary implementation idea can be mistaken for an immutable requirement.

## Test the understanding with failure cases

Happy-path discussion creates false agreement. Ask:

- What happens when input is empty, duplicated, or outside the allowed range?
- How does a partially completed task recover?
- Can concurrent users create a conflict?
- May an external timeout be retried?
- Which actions require an audit record?

Failure scenarios expose business rules more effectively than a screen mockup alone.

## Write verifiable acceptance criteria

The result of requirement analysis should be testable:

```text
Given a valid work area with concave boundaries,
when the user generates an orthophoto route,
the system must produce only valid segments inside the permitted area,
and the waypoint count must remain within the device limit.
```

Acceptance criteria give product, engineering, and testing a shared definition of completion.

## Keep the change focused

Finding the real problem does not mean replacing the existing design. Prefer the smallest verifiable change that preserves stable interfaces and critical workflows. State what is intentionally outside the current scope.

Good requirement analysis reduces rework and hidden assumptions. Its purpose is not to produce a longer document, but to make the proposed solution falsifiable and the expected outcome clear.
