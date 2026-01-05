# Context System
## AIIntersect GTM Planning Workspace

---
**Purpose**: This folder contains the context preservation and evolution system for continuous GTM planning and strategy development.

**Created**: 2025-01-05  
**Version**: 1.0  
**Status**: Active

---

## Overview

The context system is designed to maintain continuity across conversations, preserve strategic insights, and enable institutional knowledge to compound over time. This is NOT a code repository—it's a strategic thinking and planning environment.

## Folder Structure

```
context/
├── _sessions/      → Session-specific conversations and summaries
├── _workspace/     → Active, evolving strategic concepts and frameworks
└── _client_files/  → Client-provided materials and reference documents
```

## Folder Purposes

### _sessions/
**Purpose**: Capture individual conversation sessions and point-in-time strategic discussions.

**Contains**: Session summaries, discussion records, meeting notes, strategic conversations.

**Lifespan**: Point-in-time records that remain static after creation (though may be referenced).

**Example Files**:
- `250105-market-segmentation-discussion.md`
- `250105-pricing-strategy-session.md`
- `250105-competitive-analysis-review.md`

### _workspace/
**Purpose**: Store living documents that evolve over time—active paradigms, frameworks, decisions, and ongoing strategic concepts.

**Contains**: Strategic frameworks, paradigm documents, decision logs, active concepts, reusable patterns.

**Lifespan**: Ongoing and evolving. Files are updated as concepts mature, and new versions created when major changes occur.

**Example Files**:
- `paradigms.md` (living document)
- `decisions-log.md` (continuously updated)
- `250105-messaging-framework-v1.md` (versioned)
- `prompt-patterns.md` (reusable templates)

### _client_files/
**Purpose**: Archive client-provided materials, transcripts, research, competitive intelligence, and external reference documents.

**Contains**: Interview transcripts, customer research, competitive analysis, market reports, client documents.

**Lifespan**: Archival reference materials, rarely modified after creation.

**Example Files**:
- `250105-customer-interview-transcript.md`
- `250105-competitor-analysis-acme-corp.md`
- `250105-market-research-report.md`

## File Naming Convention

### YYMMDD Prefix (Required)

All files MUST use a date prefix in `YYMMDD` format for chronological organization:

**Format**: `YYMMDD-descriptive-name.md`

**Examples**:
- ✅ `250105-gtm-strategy-planning.md`
- ✅ `250105-positioning-workshop-notes.md`
- ❌ `strategy-planning.md` (missing date prefix)
- ❌ `2025-01-05-notes.md` (wrong date format)

**Why**: This ensures files are automatically sorted chronologically in any file browser or tool, making it easy to track the evolution of thinking over time.

## Metadata Standards

Every markdown file in the context system MUST include YAML frontmatter with these required fields:

```yaml
---
date: YYYY-MM-DD           # ISO 8601 format
version: X.X               # Semantic versioning (1.0, 1.1, 2.0, etc.)
type: session              # session|concept|decision|paradigm|framework|analysis|client
related_files:             # Array of relative paths to related context
  - context/_workspace/related-concept.md
  - context/_sessions/previous-session.md
status: active             # active|archived|superseded|draft
tags: [gtm, strategy, positioning]  # Searchable keywords
---
```

### Field Definitions

**date**: Creation date or last major update (YYYY-MM-DD format)

**version**: Semantic versioning to track evolution (1.0 for new, increment as changes occur)

**type**: Category of document
- `session` - Conversation record from a specific work session
- `concept` - Strategic concept or idea that may evolve
- `decision` - Record of a strategic decision with rationale
- `paradigm` - Foundational framework or mental model
- `framework` - Reusable strategic tool or methodology
- `analysis` - Deep dive analysis (market, competitor, customer)
- `client` - External material from client sources

**related_files**: Array of relative paths to connected context files (enables graph of knowledge)

**status**: Current state of the document
- `draft` - Work in progress, not yet finalized
- `active` - Current and relevant to ongoing work
- `archived` - Historical record, not currently active
- `superseded` - Replaced by a newer version (include link to replacement)

**tags**: Array of searchable keywords for discovery and filtering

## Usage Principles

### 1. Chronological Organization
Every file has a date prefix, enabling automatic chronological sorting and easy tracking of how thinking evolves over time.

### 2. Session Isolation
Session-specific content stays in `_sessions/` and remains static after creation. These are point-in-time snapshots.

### 3. Living Documentation
Active concepts and frameworks in `_workspace/` evolve over time. Update them as understanding deepens, and create new versions when major changes occur.

### 4. Explicit Linking
Files reference related context explicitly using the `related_files` metadata field and inline markdown links.

### 5. Metadata Completeness
Every file includes full metadata to enable discovery, understanding, and proper contextualization.

### 6. Evolution Tracking
When concepts evolve significantly, create new versioned files rather than losing history. Mark old versions as `status: superseded` with a link to the new version.

## Context Preservation Workflow

### Starting a Conversation
1. Check `_workspace/` for active paradigms and frameworks
2. Review recent `_sessions/` for conversation history
3. Understand current strategic context before engaging

### During a Conversation
1. Reference relevant workspace concepts
2. Build on established frameworks
3. Note insights that should be preserved
4. Track decision points and strategic shifts

### Ending a Session
1. Create session file in `_sessions/` with `YYMMDD-topic.md`
2. Include full metadata and summary of discussion
3. Link to related workspace files
4. Update workspace files if concepts evolved

## Self-Improvement Philosophy

This context system is designed to become MORE valuable over time through:

- **Accumulation**: Each session adds to institutional knowledge
- **Refinement**: Frameworks improve through use and feedback
- **Connection**: Related concepts become explicitly linked
- **Evolution**: Understanding deepens and sophistication increases
- **Compounding**: Later conversations benefit from all prior context

## Quality Standards

### Clear Structure
- Use hierarchical markdown organization
- Include table of contents for long documents
- Use consistent formatting

### Actionable Content
- Be specific and practical
- Include examples and applications
- Focus on utility and reusability

### Rich Context
- Link to related files explicitly
- Include decision rationale, not just decisions
- Document the "why" behind strategic choices

### Strategic Depth
- Go beyond surface-level thinking
- Apply appropriate frameworks
- Consider implications and trade-offs

## Getting Started

### First Time Setup (Already Done)
✅ Context folder structure created  
✅ Configuration files in place (`.cursorrules`, `.mdc`, `CLAUDE.md`, `SKILLS.md`)  
✅ README documentation created

### Your First Session
1. Start a conversation about GTM strategy
2. Claude will create a session file in `_sessions/`
3. Key insights will be captured in `_workspace/` as frameworks emerge
4. Context will build from there

### Ongoing Use
- Each conversation builds on previous context
- Strategic frameworks mature over time
- Institutional knowledge compounds
- The system becomes increasingly valuable

---

## Questions?

Refer to these root-level files for detailed guidance:
- `CLAUDE.md` - Comprehensive guide for AI interaction with this workspace
- `SKILLS.md` - Claude's capabilities for GTM planning
- `.cursorrules` - Detailed rules and conventions

---

**This context system exists to make strategic thinking persistent, cumulative, and continuously improving.**

🎯 **Build. Preserve. Evolve.**
