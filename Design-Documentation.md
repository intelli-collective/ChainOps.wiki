# Design Documentation

## Diagram set

The team is creating five main categories of design diagrams for ChainOps:

| Category | Answers |
| --- | --- |
| **Use-case** | Who interacts with ChainOps and what goals can they accomplish? |
| **Activity** | Which steps, decisions, alternate paths and responsibilities form each workflow? |
| **Sequence** | What messages pass between participants, services and external systems over time? |
| **Class** | What are the principal domain and service classes, responsibilities and relationships? |
| **ER / EER** | What data entities, attributes, keys and cardinalities need persistence? |

## Organization of authoritative diagrams

Suggested repository folders:

```text
docs/diagrams/
  m1-pipeline/
  m2-deployment/
  m3-monitoring/
  m4-security/
  m5-platform/
```

Preserve editable `.drawio` or `.puml` alongside useful SVG/PDF exports. In each module's files, provide a short README describing assumptions and referring to the relevant GitHub issue or PR.

## System-level diagrams

The system-wide use-case, activity, class, ER and architecture diagrams should be checked against individual modules before the interim report. The selected five high-level diagrams for the presentation are an **excerpt**, not a replacement for complete module design documentation.

## Review checklist

Check UML arrow direction, include/extend semantics, activity start/end and guards, sequence lifelines and alternatives, class multiplicities and ER keys; also check cross-module references, workflows and terminology.