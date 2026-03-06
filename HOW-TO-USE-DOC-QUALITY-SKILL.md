# How to Use the Documentation Quality Assessment Skill

This guide explains how to use the `/doc-quality-assessment` skill to evaluate your documentation against Red Hat CQA 2.1 and JTBD standards.

## What Does This Skill Do?

The skill automatically assesses your documentation against:
- **24 CQA quality measures** (Red Hat Content Quality Assessment 2.1)
- **JTBD principles** (Jobs to be Done organizational strategy)

It generates a comprehensive report with:
- Quality scores (0-96 points)
- Specific issues with file/line references
- Actionable recommendations
- Examples of good practices
- Prioritized action items

## Quick Start

### 1. Navigate to Your Documentation Repository

```bash
cd /path/to/your/docs
```

### 2. Run the Assessment

In Claude Code, type:

```
/doc-quality-assessment
```

Or specify a specific path:

```
/doc-quality-assessment ./docs/user-guide
```

### 3. Review the Report

Claude will generate a comprehensive report showing:

- **Overall CQA Score**: X/96 (percentage and grade)
- **Critical Issues**: Required criteria that must be fixed
- **High Priority Issues**: Important criteria with low scores
- **Good Practices**: What you're doing well
- **JTBD Assessment**: How well your docs align with JTBD principles
- **Detailed Breakdown**: All 24 measures with individual scores

### 4. Take Action

After reviewing the report, Claude will ask:

```
Would you like me to:
1. Fix specific issues (provide file list)
2. Rewrite sections following CQA and JTBD principles
3. Restructure the documentation
4. Create missing parent topics or procedures
5. Generate a detailed action plan with issue tickets
```

Choose the option that best fits your needs.

## Understanding Your Score

### Score Breakdown

**Total Possible**: 96 points
- 3 Required criteria × 4 points = 12 points
- 21 Important criteria × 4 points = 84 points

### Quality Grades

| Grade | Score Range | Percentage | Meaning |
|-------|-------------|------------|---------|
| Excellent | 86-96 | 90-100% | Ready to publish |
| Good | 72-85 | 75-89% | Minor improvements needed |
| Needs Improvement | 58-71 | 60-74% | Significant work required |
| Poor | <58 | <60% | Major overhaul needed |

### Individual Measure Scoring

Each of the 24 measures is scored:

- **4 points**: Meets criteria
- **3 points**: Mostly meets criteria (Important only)
- **2 points**: Mostly does not meet criteria (Important only)
- **1 point**: Does not meet criteria
- **N/A**: Not applicable (no score)

## The 24 CQA Quality Measures

See [CQA-Criteria-Quick-Reference.md](CQA-Criteria-Quick-Reference.md) for the complete list.

**Critical (Required) Measures:**
1. Content is scannable
18. Style guide compliance
23. Conscious language

**Important Measures:** 21 additional criteria covering:
- Readability and clarity
- User focus
- Procedures
- Editorial standards
- Links and resources

## Example Report Structure

```markdown
# Documentation Quality Assessment Report

**Repository**: /path/to/docs
**Date**: 2026-03-06
**Files Assessed**: 15

## CQA Quality Score

**Total Score**: 72/96 (75%)
- Required criteria (3): 10/12
- Important criteria (21): 62/84

**Grade**: Good

## Critical Issues (Required Criteria - Must Fix)

### 1. Content scannability [Score: 2/4]
**Files affected**:
- user-guide/installation.md (lines 45-67)
- admin-guide/configuration.md (lines 120-145)

**Issues**:
- Paragraphs exceed 5 sentences in multiple sections
- No bulleted lists for multi-step information
- Sentences averaging 28 words (target: ≤22)

**Recommendations**:
1. Break long paragraphs into 2-3 sentence chunks
2. Convert sequential information to bulleted lists
3. Simplify sentence structure

...
```

## Common Issues and How to Fix Them

### Issue: Low Scannability Score

**Symptoms:**
- Long paragraphs (>5 sentences)
- Long sentences (>22 words)
- Missing bulleted lists
- No diagrams for complex procedures

**Fix:**
1. Break paragraphs into 2-3 sentences each
2. Use bullet points for lists of items
3. Simplify sentence structure
4. Add diagrams for workflows

### Issue: Not User-Focused

**Symptoms:**
- Documentation organized by features, not user goals
- No mention of target persona
- Missing pain point coverage

**Fix:**
1. Reorganize content around user jobs
2. Add persona information to introductions
3. Address common user problems
4. Use "you" language

### Issue: Poor JTBD Alignment

**Symptoms:**
- TOC lists features instead of user goals
- Titles use product jargon
- No parent topics
- Exceeds 3 levels of nesting

**Fix:**
1. Restructure TOC around user jobs
2. Rewrite titles to focus on outcomes
3. Create parent topics with context
4. Flatten TOC hierarchy

## Tips for Writers

### Before Running Assessment

1. **Identify your target persona**: Know who you're writing for
2. **Review JTBD principles**: Understand the organizational strategy
3. **Check style guides**: Familiarize yourself with Red Hat standards

### During Assessment

1. **Read the full report**: Don't just look at the score
2. **Understand the "why"**: Each issue impacts user experience
3. **Prioritize fixes**: Start with Required criteria

### After Assessment

1. **Create a plan**: Break fixes into manageable tasks
2. **Fix systematically**: Address one category at a time
3. **Re-assess**: Run the skill again to verify improvements

## Frequently Asked Questions

### Q: How often should I run this assessment?

**A:** Run it:
- Before publishing new documentation
- After major updates or rewrites
- When migrating content to docs.redhat.com
- As part of regular quality reviews

### Q: What if my documentation type doesn't fit all criteria?

**A:** Some criteria may not apply. The skill will mark them as "N/A" (not applicable), and they won't affect your score. Note this in your documentation.

### Q: Can I customize the criteria?

**A:** The 24 CQA measures are standardized. However, you can focus on specific categories relevant to your documentation type.

### Q: What if I disagree with an assessment?

**A:** The skill provides specific examples. Review them and:
1. Check if the criterion truly doesn't apply (mark as N/A)
2. Provide context in your documentation
3. Consult with your team or Editorial Assistant

### Q: How does this relate to the CQA Google Sheet?

**A:** This skill automates the assessment process from the CQA 2.1 spreadsheet. It uses the same 24 quality measures but provides automated scoring and recommendations.

## Resources

- [JTBD Strategy Guide](JTBD%20Strategy.md)
- [CQA Quick Reference](CQA-Criteria-Quick-Reference.md)
- [Full Criteria Documentation](doc-quality-criteria.md)
- [Red Hat Supplementary Style Guide](https://redhat-documentation.github.io/supplementary-style-guide/)
- [Modular Documentation Reference](https://redhat-documentation.github.io/modular-docs/)
- [Minimalism Guidelines](https://redhat-documentation.github.io/supplementary-style-guide/#minimalism)

## Getting Help

If you need help:
1. **Ask Claude**: Use follow-up questions to clarify issues
2. **Consult Editorial Assistant**: For complex quality issues
3. **Review Reference Materials**: PDFs and HTML files in this repository
4. **Team Discussion**: Bring issues to team meetings

---

Happy documenting! 📝
