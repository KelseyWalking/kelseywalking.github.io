
---
title: "From Domain Knowledge to Production ML Systems"
description: "An evolving framework for transforming domain knowledge into computational models."
date: 2026-12-14
lastmod: 2026-12-14
draft: false
tags:
  - Machine Learning
  - ML Engineering
  - Domain Knowledge
  - System Design
  - Decision Systems
---

## Introduction

My research starts with real-world engineering problems.

In applied machine learning, the challenge is often not simply
to find a better algorithm, but to understand the domain,
formalize the problem, and transform domain knowledge into
a computational system.

How can we turn fragmented data, business concepts,
expert knowledge, and empirical evidence into a reliable
production intelligence service?

This article is an evolving research log exploring this
question through practical engineering experience.

## 1. Project Framing

Before designing a model, we need to understand
the problem the system is intended to solve.

- What real-world problem are we solving?
- Who will consume the output?
- What does the output represent?
- What decisions will it support?
- What are the assumptions and system boundaries?
- How should success be measured?

The objective is to establish a clear problem definition
before committing to a technical solution.

## 2. Domain Knowledge Modeling

I am exploring a framework organized around
five fundamental design areas.

| Design Area | Fundamental Question |
|---|---|
| Data Representation | How do we represent domain reality through data? |
| Request Definition | How do we translate a real-world need into a computational problem? |
| Grouping and Matching | What makes two domain entities comparable? |
| Fallback Design | How should the system operate when direct evidence is insufficient? |
| Quality and Validation | How do we know whether the result is reliable and accurate? |

### 2.1 Data Representation

Data is an observation of reality, not reality itself.

A domain model must establish how entities, attributes,
relationships, and historical states are represented.

Key research questions:

- What does each observation represent?
- How do entities evolve over time?
- Which observations are valid for a given context?
- What assumptions are we making about data quality?
- What information is missing?

### 2.2 Request Definition

A computational system requires a formal definition
of the problem it is asked to solve.

This involves transforming a potentially ambiguous
business request into a well-defined set of inputs,
context, constraints, and expected outputs.

Key research questions:

- What information defines a request?
- Which attributes are relevant?
- How should ambiguous requests be resolved?
- What makes a request unsupported?
- Where are the system boundaries?

### 2.3 Grouping and Matching

Real-world entities are rarely identical.

A system needs explicit knowledge about similarity,
equivalence, compatibility, and comparability.

Key research questions:

- What makes two entities comparable?
- Which attributes define equivalence?
- When is approximate matching acceptable?
- How do we balance coverage and precision?
- How can domain knowledge guide statistical learning?

### 2.4 Fallback Design

Direct evidence is not always available.

A production system must explicitly define how it
behaves under incomplete information and uncertainty.

Key research questions:

- What constitutes sufficient evidence?
- What alternative evidence can be used?
- How should alternative references be prioritized?
- How does uncertainty change as evidence becomes indirect?
- When should the system abstain?

### 2.5 Quality Assessment and Validation

A result supported by available data is not necessarily
an accurate representation of reality.

I am particularly interested in the distinction between:

- Reliability of the supporting evidence
- Quality of the estimation method
- Availability and coverage
- Accuracy relative to real-world conditions

Automated evaluation and independent domain-expert
validation serve different but complementary purposes.

## 3. From Domain Knowledge to Computational Models

Domain knowledge can be represented through multiple
computational mechanisms:

- Data models
- Semantic models
- Deterministic rules
- Statistical models
- Machine learning models
- Optimization models

A production intelligence system may require a combination
of these mechanisms rather than a single trained model.

How should we decide which form of modeling is appropriate
for each part of a real-world problem?

This remains an open research question.

## 4. Evidence-based Engineering Decisions

Design decisions should be treated as hypotheses
that can be evaluated and revised.

A useful decision-making structure is:

| Element | Description |
|---|---|
| Problem | What needs to be resolved? |
| Assumption | What do we believe to be true? |
| Alternatives | What approaches are available? |
| Evidence | What observations or experiments support them? |
| Decision | Which approach is selected, and why? |
| Limitations | Under what conditions might it fail? |
| Validation | How will the decision be evaluated? |

The goal is not only to build a functioning system,
but also to make its design decisions explainable,
traceable, and revisable.

## 5. From Model to Production Service

A computational model becomes operationally useful
when it can be consumed reliably by other systems.

This requires explicit consideration of:

- Input contracts
- Output contracts
- Domain semantics
- Uncertainty representation
- Unsupported cases
- Evaluation mechanisms
- System boundaries

An intelligence service should be designed around
the meaning and reliability of its outputs,
not merely its technical interface.

## 6. Implications for Agentic AI

As AI agents become consumers of specialized
computational services, domain knowledge modeling
becomes increasingly important.

An agent may be able to invoke a tool without
understanding the meaning, assumptions, or limitations
of the result.

How can specialized intelligence services expose
sufficient domain knowledge to support correct
interpretation and decision-making?

This is a direction for further research.

## 7. Open Research Questions

- What is a computational domain model?
- How should domain knowledge be formally represented?
- What should be learned from data versus explicitly modeled?
- How can domain knowledge evolve with empirical evidence?
- How can specialized ML services support AI agents?
- How should the correctness of an entire intelligent
  system be evaluated?


## Revision History

| Version | Date | Notes |
|---|---|---|
| 0.1 | 2026-12-14 | Initial research framework |
