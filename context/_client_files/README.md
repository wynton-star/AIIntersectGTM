# Client Files Folder
## AIIntersect GTM Planning Workspace

---
**Purpose**: Store client-provided materials, transcripts, research, and external reference documents.

**Last Updated**: 2025-01-05

---

## Overview

This folder contains **external materials** and **client-provided documents** that serve as reference and input for strategic work. These files are typically archival in nature and rarely modified after initial creation.

## What Goes Here

- **Interview transcripts** from customer or stakeholder conversations
- **Client-provided documents** (presentations, strategy docs, research)
- **Market research** from external sources
- **Competitive analysis** and intelligence gathered
- **Industry reports** and studies
- **Customer feedback** compilations
- **Sales call transcripts** or summaries
- **Workshop materials** from client-facilitated sessions

## What Does NOT Go Here

- Strategy documents you create (those go in `_workspace/`)
- Session summaries of your strategic work (those go in `_sessions/`)
- Frameworks or paradigms you develop (those go in `_workspace/`)
- Analysis outputs (those typically go in `_sessions/` or `_workspace/`)

## File Naming Convention

**Format**: `YYMMDD-source-description.md`

**Examples**:
- `250105-customer-interview-acme-ceo.md`
- `250105-competitor-analysis-competitor-x.md`
- `250105-market-research-gartner-report.md`
- `250105-sales-call-transcript-enterprise-prospect.md`
- `250105-client-strategy-presentation.md`

**Rules**:
- MUST start with YYMMDD date prefix (date received or created)
- Include source information (customer name, report source, etc.)
- Be descriptive about content
- Use hyphens to separate words
- Use lowercase
- Include `.md` extension

## Required Metadata

Every client file must include YAML frontmatter:

```yaml
---
date: 2025-01-05           # Date received or created
version: 1.0
type: client               # Always 'client' for this folder
source: "Acme Corp CEO"    # Origin of the material
related_files:             # Link to analysis or strategy using this input
  - context/_sessions/250105-analysis-of-interview.md
status: active             # active|archived
tags: [customer-research, enterprise, feedback]
---
```

## Typical Client File Structure

```markdown
---
date: 2025-01-05
version: 1.0
type: client
source: "Customer Interview - Acme Corp"
related_files: []
status: active
tags: [interview, customer-research, enterprise]
---

# Customer Interview: Acme Corp CEO

## Interview Details
- **Date**: January 5, 2025
- **Participant**: John Smith, CEO
- **Interviewer**: [Your name/team]
- **Duration**: 45 minutes
- **Format**: Video call

## Context
Brief context about why this interview was conducted and what you hoped to learn.

## Key Quotes
> "Quote 1 that's particularly insightful"

> "Quote 2 that reveals important pain points"

## Main Themes
1. Theme 1 that emerged
2. Theme 2 that emerged
3. Theme 3 that emerged

## Pain Points Identified
- Pain point 1 with context
- Pain point 2 with context
- Pain point 3 with context

## Needs & Requirements
- Need 1
- Need 2
- Need 3

## Competitive Context
What they mentioned about competitors, alternatives, or current solutions.

## Buying Process Insights
Notes about how they make purchasing decisions, who's involved, etc.

## Strategic Implications
High-level notes on what this means for GTM strategy.

## Full Transcript
[If applicable, include full transcript or detailed notes]

## Follow-Up Items
- [ ] Item to follow up on
- [ ] Question to investigate further
```

## Common Client File Types

### 1. Customer Interview Transcripts

**Purpose**: Capture customer conversations for insight extraction and validation.

**Naming**: `YYMMDD-customer-interview-[company-or-persona].md`

**Contains**: Interview details, quotes, themes, pain points, needs

### 2. Competitive Intelligence

**Purpose**: Document competitive research and analysis from external sources.

**Naming**: `YYMMDD-competitor-analysis-[competitor-name].md`

**Contains**: Competitor positioning, features, pricing, messaging, strengths/weaknesses

### 3. Market Research

**Purpose**: Store external market research, industry reports, analyst reports.

**Naming**: `YYMMDD-market-research-[source-topic].md`

**Contains**: Market data, trends, forecasts, analyst perspectives

### 4. Sales Call Summaries

**Purpose**: Capture insights from sales conversations with prospects.

**Naming**: `YYMMDD-sales-call-[company-or-type].md`

**Contains**: Call context, prospect questions, objections, requirements, next steps

### 5. Customer Feedback Compilations

**Purpose**: Aggregate customer feedback from multiple sources.

**Naming**: `YYMMDD-customer-feedback-[segment-or-theme].md`

**Contains**: Compiled feedback, patterns, themes, feature requests

## Usage Guidelines

### When to Create a Client File

Create a new client file when:
- You receive external documents or materials
- You conduct customer or stakeholder interviews
- You gather competitive intelligence
- You collect market research
- You want to preserve external input for reference

### Preservation vs. Processing

**Client files preserve source material.**

The raw or lightly processed external input goes in `_client_files/`. Your analysis, synthesis, and strategic implications go elsewhere:

**Flow Example**:
1. Customer interview happens → transcript in `_client_files/250105-interview.md`
2. You analyze interview → analysis in `_sessions/250105-interview-analysis.md`
3. Analysis informs strategy → update `_workspace/icp-definition.md`

### Processing External Materials

When adding external materials:

1. **Preserve Original**: Keep original content intact
2. **Add Context**: Include metadata about source, date, purpose
3. **Light Processing**: Format for readability, but maintain fidelity
4. **Link Forward**: Reference analysis or strategy work that uses this input

### Attribution and Source Tracking

Always clearly document:
- **Source**: Who provided this or where it came from
- **Date**: When it was created or received
- **Context**: Why this material exists and what prompted it
- **Reliability**: Any notes about source credibility or limitations

## Linking Client Files

Client files are typically INPUT to strategic work:

### From Session Files:

```markdown
## Research Foundation

This analysis builds on three customer interviews:
- [Enterprise Customer A](context/_client_files/250103-interview-customer-a.md)
- [Enterprise Customer B](context/_client_files/250104-interview-customer-b.md)
- [Enterprise Customer C](context/_client_files/250105-interview-customer-c.md)
```

### From Workspace Files:

```markdown
## Evidence Base

Our ICP definition is validated by:
- [Customer interview patterns](context/_client_files/250105-interview-themes.md)
- [Market research data](context/_client_files/250103-gartner-report.md)
```

### Within Client Files:

```markdown
## Related Materials
- Related to [previous interview](context/_client_files/250103-interview-same-company.md)
- See also [competitive analysis](context/_client_files/250104-competitor-x-analysis.md)
```

## Privacy and Confidentiality

### Sanitization

If working with sensitive information:
- Use anonymized names (e.g., "Enterprise Customer A" instead of actual company)
- Redact confidential details
- Note in metadata: `confidential: sanitized`

### Access Control

Note any access restrictions in frontmatter:

```yaml
---
date: 2025-01-05
type: client
source: "Confidential Customer Interview"
confidential: true
sanitized: true
access: "Internal strategy team only"
---
```

## File Lifecycle

### Status Progression

Client files typically follow this progression:

1. **active** - Currently relevant and being referenced
2. **archived** - Historical reference, no longer actively used

Unlike workspace files, client files rarely get "superseded" since they're point-in-time source materials.

### Archival

When client files become less relevant:
- Update status to `archived`
- Keep files for historical reference
- Don't delete (preserves institutional memory)

## Quality Standards

### Fidelity

Maintain fidelity to original:
- Quote accurately
- Preserve context and nuance
- Don't over-interpret in the source file
- Save interpretation for analysis files

### Context

Provide sufficient context:
- When was this created?
- Who created or provided it?
- What was the purpose?
- What are the limitations?

### Structure

Make content scannable:
- Clear hierarchical structure
- Use of headings and subheadings
- Bullet points for lists
- Blockquotes for actual quotes

### Metadata

Complete metadata enables:
- Discovery and search
- Understanding source and context
- Linking to related strategic work
- Tracking lineage of insights

## Examples

### Good Client File Example 1

**File**: `250105-customer-interview-saas-director.md`

- Clear metadata with source and context
- Well-structured interview format
- Actual quotes preserved
- Themes identified
- Links to follow-up analysis

### Good Client File Example 2

**File**: `250105-competitor-analysis-acme-corp.md`

- Comprehensive competitive intelligence
- Sources cited for claims
- Structured comparison
- Date-stamped (competitive info changes)
- Links to strategy decisions informed by this analysis

## Tips for Effective Client Files

1. **Date Everything**: Use YYMMDD prefix religiously
2. **Cite Sources**: Always document origin
3. **Preserve Quotes**: Keep actual quotes intact, use blockquotes
4. **Add Context**: Include situational context
5. **Link Forward**: Connect to analysis and strategy work
6. **Structure Well**: Make content easy to scan and reference
7. **Complete Metadata**: Don't skip frontmatter fields

---

**Client files are the raw materials of strategic thinking—they provide the evidence and input that inform great GTM strategy.**
