# Sessions Folder
## AIIntersect GTM Planning Workspace

---
**Purpose**: Store session-specific summaries and conversation records.

**Last Updated**: 2025-01-05

---

## Overview

This folder contains **point-in-time records** of strategic conversations, planning sessions, and significant discussions. Each file represents a discrete session and remains static after creation (though it may be referenced in future sessions).

## What Goes Here

- **Session summaries** from strategic planning conversations
- **Meeting notes** from GTM planning discussions
- **Workshop outputs** from collaborative strategy sessions
- **Analysis sessions** where specific topics were explored in depth
- **Decision records** from key strategic choice points

## What Does NOT Go Here

- Living documents that evolve over time (those go in `_workspace/`)
- Client-provided materials or transcripts (those go in `_client_files/`)
- Generic notes without strategic value
- Duplicate information that exists in workspace files

## File Naming Convention

**Format**: `YYMMDD-descriptive-topic.md`

**Examples**:
- `250105-market-segmentation-discussion.md`
- `250105-pricing-strategy-session.md`
- `250105-competitive-positioning-workshop.md`
- `250105-gtm-launch-planning.md`

**Rules**:
- MUST start with YYMMDD date prefix
- Use hyphens to separate words
- Be specific and descriptive
- Use lowercase
- Include `.md` extension

## Required Metadata

Every session file must include YAML frontmatter:

```yaml
---
date: 2025-01-05
version: 1.0
type: session
related_files: 
  - context/_workspace/relevant-framework.md
status: active
tags: [gtm, positioning, messaging]
---
```

## Typical Session File Structure

```markdown
---
date: YYYY-MM-DD
version: 1.0
type: session
related_files: []
status: active
tags: []
---

# Session: [Topic Description]

## Context
Brief overview of what prompted this session and what we aimed to accomplish.

## Key Discussion Points
1. First major topic explored
2. Second major topic explored
3. Third major topic explored

## Decisions Made
- Decision 1 with brief rationale
- Decision 2 with brief rationale

## Strategic Insights
- Key insight or learning from the session
- Pattern or theme that emerged

## Frameworks Applied
- Which strategic frameworks were used
- How they were applied to this situation

## Action Items / Next Steps
- [ ] Specific action item 1
- [ ] Specific action item 2

## Related Context
- Link to relevant workspace files
- Reference to previous sessions
- Connection to ongoing strategic work

## Evolution Notes
How did this session advance our strategic thinking? What changed or became clearer?
```

## Usage Guidelines

### When to Create a Session File

Create a new session file when:
- A significant strategic conversation concludes
- A planning session produces decisions or insights
- A workshop or collaborative session needs documentation
- Analysis work reaches a meaningful conclusion point

### When NOT to Create a Session File

Don't create session files for:
- Brief clarifying questions or minor updates
- Conversations without strategic content
- Administrative or logistical discussions
- Trivial interactions

### Linking to Other Context

Always link session files to related context:

```markdown
## Related Context

This session builds on our [messaging framework](context/_workspace/messaging-framework.md) 
and references insights from our [previous positioning discussion](context/_sessions/250103-positioning-session.md).

We've documented the resulting decision in the [decisions log](context/_workspace/decisions-log.md).
```

## Status Lifecycle

Session files typically follow this status progression:

1. **draft** - Session in progress or notes being finalized
2. **active** - Completed session, currently relevant
3. **archived** - Historical record, no longer actively referenced

Note: Session files are rarely marked as `superseded` since they're point-in-time records. If a decision from a session is later changed, the new decision would be in a new session file, not replacing the old one.

## Examples of Good Session Files

### Example 1: Strategy Discussion
`250105-enterprise-gtm-strategy.md` - Documents a comprehensive discussion about enterprise go-to-market approach, includes decisions about sales motion, qualification criteria, and initial account targets.

### Example 2: Framework Development
`250105-messaging-framework-creation.md` - Records the process of developing the company's messaging framework, including exercises done, options considered, and final framework selected (which is then stored in `_workspace/`).

### Example 3: Analysis Session
`250105-competitive-landscape-analysis.md` - Deep dive into competitive landscape, documenting competitors analyzed, positioning assessment, and strategic implications.

## Tips for Quality Session Files

1. **Be Specific**: Use descriptive titles that make the content obvious
2. **Capture Rationale**: Don't just record decisions, document WHY
3. **Link Liberally**: Connect to related workspace concepts and previous sessions
4. **Think Forward**: Write for your future self who won't remember the context
5. **Include Metadata**: Full frontmatter helps with discovery and organization

## Relationship to Workspace

Session files and workspace files serve different purposes:

**Sessions** (`_sessions/`):
- Point-in-time snapshots
- Conversation records
- How we got to decisions
- Historical context

**Workspace** (`_workspace/`):
- Living documents
- Active frameworks
- Current paradigms
- Evolving concepts

A session might CREATE a framework that goes in workspace, or might APPLY a framework from workspace. The session records the conversation; the workspace stores the reusable assets.

---

**Session files are the breadcrumbs of strategic thinking—they show the path traveled and enable continuity across time.**
