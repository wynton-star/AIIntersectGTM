# Workspace Folder
## AIIntersect GTM Planning Workspace

---
**Purpose**: Store active, evolving strategic concepts, paradigms, frameworks, and decisions.

**Last Updated**: 2025-01-05

---

## Overview

This folder contains **living documents** that evolve over time. Unlike session files (which are point-in-time snapshots), workspace files are actively maintained, updated, and refined as strategic thinking matures.

## What Goes Here

- **Strategic frameworks** that are actively used and refined
- **Paradigms** that guide strategic decision-making
- **Decision logs** tracking key strategic choices with rationale
- **Active concepts** under development or regular evolution
- **Reusable patterns** and templates for strategic work
- **Methodology documents** for ongoing GTM processes

## What Does NOT Go Here

- Session-specific conversation records (those go in `_sessions/`)
- Client-provided materials or external documents (those go in `_client_files/`)
- Point-in-time analysis that won't be updated (those go in `_sessions/`)
- Code or technical documentation (this workspace is for strategy only)

## File Naming Approaches

### Option 1: Descriptive Names (for ongoing documents)

Use clear, descriptive names for documents that will be continuously updated:

**Examples**:
- `paradigms.md` - Core strategic paradigms
- `decisions-log.md` - Running log of strategic decisions
- `messaging-framework.md` - Active messaging framework
- `icp-definition.md` - Ideal Customer Profile
- `competitive-positioning.md` - Current competitive positioning

### Option 2: Dated Versions (for versioned concepts)

Use YYMMDD prefix when creating versions of concepts that undergo major changes:

**Examples**:
- `250105-messaging-framework-v1.md` - First version of messaging
- `250205-messaging-framework-v2.md` - Major revision of messaging
- `250105-market-segmentation-v1.md` - Initial segmentation approach

**When to Version**:
- Major strategic shifts or pivots
- Significant framework overhauls
- Want to preserve historical context while moving forward
- Mark old version as `status: superseded` with link to new version

## Required Metadata

Every workspace file must include YAML frontmatter:

```yaml
---
date: 2025-01-05           # Last major update
version: 2.1               # Current version
type: framework            # concept|decision|paradigm|framework|pattern
related_files: 
  - context/_sessions/250105-session-where-this-was-developed.md
status: active             # active|draft|archived|superseded
tags: [gtm, messaging, positioning]
---
```

## Common Workspace File Types

### 1. Paradigms Document

Documents core beliefs and mental models guiding strategic decisions.

**Example**: `paradigms.md`

```markdown
---
date: 2025-01-05
version: 1.2
type: paradigm
status: active
tags: [strategy, philosophy, principles]
---

# Strategic Paradigms

## Core Beliefs

### 1. Enterprise-First Motion
We believe focusing on enterprise customers first allows us to...
[rationale, implications, how this guides decisions]

### 2. Product-Led Expansion
Once landed, we expand through product adoption...
[rationale, implications, how this guides decisions]

## Version History
- v1.2 (2025-01-05): Added PLG expansion paradigm
- v1.1 (2025-01-03): Refined enterprise-first rationale
- v1.0 (2025-01-01): Initial paradigms established
```

### 2. Decisions Log

Running record of strategic decisions with full context and rationale.

**Example**: `decisions-log.md`

```markdown
---
date: 2025-01-05
version: 1.0
type: decision
status: active
tags: [decisions, strategy]
---

# Strategic Decisions Log

## 2025-01-05: Focus on Enterprise First

**Context**: After market analysis and TAM sizing...

**Decision**: Focus GTM motion on enterprise ($100M+ revenue) before SMB

**Rationale**:
1. Higher ACV supports complex sale
2. Longer sales cycle aligns with runway
3. Competitive advantage in enterprise features

**Trade-offs Considered**:
- SMB might be faster to initial revenue
- But requires different sales motion and lower price point

**Related**: context/_sessions/250105-market-strategy-session.md

---

## 2025-01-03: Positioning in Dev Tools Category

[Next decision entry...]
```

### 3. Strategic Framework

Reusable framework for specific strategic activities.

**Example**: `messaging-framework.md`

```markdown
---
date: 2025-01-05
version: 2.0
type: framework
status: active
tags: [messaging, positioning, framework]
related_files:
  - context/_sessions/250105-messaging-workshop.md
---

# Messaging Framework

## Company-Level Messaging

### Primary Value Proposition
[Core value statement]

### Target Audience
[Who this messaging is for]

### Key Messages
1. Message pillar 1
2. Message pillar 2
3. Message pillar 3

## Product-Level Messaging

[Product-specific messaging]

## Feature-Level Messaging

[Feature-level messaging details]

## Usage Guidelines

How and when to apply this framework...

## Version History

### v2.0 (2025-01-05)
- Refined value prop based on customer feedback
- Restructured message pillars
- Supersedes: 250103-messaging-framework-v1.md
```

### 4. Prompt Patterns (Special)

Reusable prompt templates and patterns for strategic work.

**Example**: `prompt-patterns.md`

See the dedicated prompt-patterns.md file for comprehensive templates.

## Usage Guidelines

### When to Create a Workspace File

Create a new workspace file when:
- A reusable framework emerges from strategic work
- A pattern worth codifying and reusing appears
- A set of principles or paradigms needs documentation
- A decision log or tracking system is needed
- A concept will be referenced and refined over time

### When to Update a Workspace File

Update existing workspace files when:
- Strategic thinking evolves or deepens
- New insights refine the framework
- Additional examples or applications emerge
- Feedback or results inform improvements

### When to Version a Workspace File

Create a new version (new dated file) when:
- Major strategic shift or pivot occurs
- Framework undergoes significant overhaul
- Want to preserve old version for historical reference
- Changes are substantial enough to warrant separate document

**Important**: Mark old version as `status: superseded` and link to new version.

## Linking and References

Workspace files should be actively referenced:

**From Session Files**:
```markdown
We applied the [messaging framework](context/_workspace/messaging-framework.md) 
to develop positioning for the enterprise segment.
```

**From Other Workspace Files**:
```markdown
This positioning builds on our [core paradigms](context/_workspace/paradigms.md) 
and aligns with [decisions made](context/_workspace/decisions-log.md) about market focus.
```

**Within Workspace Files**:
```markdown
## Related Frameworks
- [ICP Definition](context/_workspace/icp-definition.md)
- [Value Proposition Framework](context/_workspace/value-prop-framework.md)
```

## Evolution and Maintenance

### Continuous Improvement

Workspace files should improve over time through:
- **Application**: Using frameworks in real strategic work
- **Feedback**: Learning what works and what doesn't
- **Refinement**: Incorporating new insights and approaches
- **Expansion**: Adding depth, examples, and applications

### Version History

Include version history in each file:

```markdown
## Version History

### v2.1 (2025-01-05)
- Added customer segment examples
- Refined qualification criteria

### v2.0 (2025-01-03)
- Major restructure based on market feedback
- Added competitive positioning section

### v1.0 (2025-01-01)
- Initial framework created
```

### Status Management

Update status as files evolve:
- **draft** → **active** when finalized and ready for use
- **active** → **archived** when no longer current but kept for reference
- **active** → **superseded** when replaced by new version (include link)

## Quality Standards

### Reusability

Workspace files should be:
- Generic enough to apply to multiple situations
- Specific enough to be actionable
- Well-structured for quick reference
- Documented with examples and guidance

### Clarity

Write for:
- Future readers who lack current context
- Team members who need to understand and apply
- Your future self reviewing months later

### Actionability

Include:
- Clear frameworks and structures
- Specific examples and applications
- Guidance on when and how to use
- Decision criteria and considerations

## Getting Started

### Initial Workspace (Now)

The workspace starts minimal and grows organically as strategic work progresses. Initial files:

- `README.md` - This file
- `prompt-patterns.md` - Reusable prompt templates

### As You Work

New workspace files will emerge naturally from sessions:

1. Strategic conversation happens (captured in `_sessions/`)
2. Reusable framework or insight emerges
3. Framework gets documented in `_workspace/`
4. Framework is referenced and refined over time
5. Workspace becomes increasingly valuable

### Organic Growth

Don't force workspace creation. Let it grow based on:
- Patterns that actually emerge
- Frameworks that prove useful
- Concepts that need ongoing evolution
- Decisions that require tracking

---

**Workspace files are the compounding returns of strategic thinking—they capture and preserve what you learn, making future work faster and better.**
