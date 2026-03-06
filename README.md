# Red Hat Documentation Reference Materials

This directory contains reference materials and strategy documents for Red Hat documentation practices, plus an automated documentation quality assessment skill.

## Documentation Quality Assessment Skill

**NEW**: Use the `/doc-quality-assessment` skill in Claude Code to automatically assess your documentation against Red Hat CQA 2.1 standards and JTBD principles.

- **Quick Start**: See [HOW-TO-USE-DOC-QUALITY-SKILL.md](HOW-TO-USE-DOC-QUALITY-SKILL.md)
- **Quality Criteria**: See [CQA-Criteria-Quick-Reference.md](CQA-Criteria-Quick-Reference.md)
- **Skill Details**: See [.claude/skills/doc-quality-assessment.md](.claude/skills/doc-quality-assessment.md)

### Features

The skill automatically checks 24 CQA quality measures plus JTBD alignment:
- ✅ Content readability and scannability
- ✅ User-focused writing
- ✅ Procedure quality
- ✅ Editorial standards
- ✅ Style guide compliance
- ✅ Conscious language
- ✅ JTBD organizational structure

**Usage**: `/doc-quality-assessment [path]`

## Reference Materials

### JTBD Strategy.md
A comprehensive guide on applying the Jobs to be Done (JTBD) strategy to Red Hat documentation. This document explains:

- How to shift from feature-oriented to outcome-driven documentation
- The relationship between JTBD, user stories, and content journeys
- Job statement formats: "When [situation], I want to [motivation], so I can [expected outcome]"
- How JTBD helps organize content around user goals rather than product features

**Key Concept**: Documentation should be organized around what users are trying to accomplish (their "jobs"), not just product features. This reduces user frustration and improves discoverability.

### CQA 2.1 -- Content Quality Assessment - Onboarding to docs.redhat.com.pdf
Content Quality Assessment guidelines for onboarding documentation to docs.redhat.com.

### Modular documentation reference guide.pdf
Reference guide for creating modular documentation, covering the structure and best practices for Red Hat's modular documentation approach.

### Red Hat supplementary style guide for product documentation.html
Style guide for Red Hat product documentation, providing standards and guidelines for consistent documentation writing.

## Purpose

These materials support the creation of user-centric documentation that:
- Aligns with users' mental models and needs
- Reduces fragmentation across documentation
- Improves AI and search engine discoverability
- Decreases support queries through intuitive content structure
