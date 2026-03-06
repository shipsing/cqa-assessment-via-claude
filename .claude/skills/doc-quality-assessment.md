# Documentation Quality Assessment Skill

This skill assesses documentation repositories against Red Hat Content Quality Assessment (CQA 2.1) standards and Jobs to be Done (JTBD) principles.

## Usage

```
/doc-quality-assessment [path-to-docs]
```

If no path is provided, the skill will assess the current directory.

## What This Skill Does

This skill performs a comprehensive quality assessment of documentation based on 24 Red Hat CQA quality measures plus JTBD principles, checking:

1. **Content is easy to read** (5 criteria)
2. **Content is user-focused** (5 criteria)
3. **Titles and short descriptions** (1 criterion)
4. **Procedures** (6 criteria)
5. **Editorial** (6 criteria)
6. **URLs and links** (1 criterion)
7. **JTBD Alignment** (organizational structure)

## CQA Quality Scoring

- **Meets criteria**: 4 points
- **Mostly meets criteria**: 3 points (Important/negotiable only)
- **Mostly does not meet criteria**: 2 points (Important/negotiable only)
- **Does not meet criteria**: 1 point
- **Not applicable**: No score
- **No data**: No score

## Instructions for Claude

When this skill is invoked:

### Step 1: Discovery
- Identify all documentation files (*.md, *.adoc, *.rst, *.html)
- Look for README, index files, and TOC structures
- Note the documentation format

### Step 2: Analysis

Assess documentation against these **24 CQA quality measures**:

#### **Content is easy to read** (5 measures)

**1. Content is scannable** [Required/non-negotiable]
- Short sentences (recommended: 22 words or fewer)
- Short paragraphs (recommended: 2-3 sentences)
- Bulleted lists
- Graphics or diagrams depict complex procedures or workflows

**2. Content is clearly written and understandable** [Important/negotiable]
- Use minimalism principles
- Clear, concise writing
- Easy to understand for target audience

**3. Content uses simple words** [Important/negotiable]
- Avoid jargon where possible
- Use common terminology
- Define technical terms when necessary

**4. Content meets minimum readability test score** [Important/negotiable]
- Minimum: 11-12th grade level
- Target: 9th grade level
- Use readability checkers

**5. Remove fluff as described in Minimalism** [Important/negotiable]
- No unnecessary words or phrases
- Direct, action-oriented language
- Follow minimalism guidelines

#### **Content is user-focused** (5 measures)

**6. Content applies to the target persona** [Important/negotiable]
- Addresses specific user roles
- Appropriate skill level
- Relevant to user goals

**7. Content addresses pain points** [Important/negotiable]
- Covers common user problems
- Provides solutions to likely issues
- Anticipates user questions

**8. New terms and acronyms are defined before use** [Important/negotiable]
- First use includes definition
- Glossary or inline explanations
- No unexplained jargon

**9. Additional resources include links to useful content** [Important/negotiable]
- Links to relevant Red Hat documentation
- Cross-references to related topics
- Useful, not distracting links

**10. Admonitions used only for important content** [Important/negotiable]
- Notes, warnings, tips used sparingly
- Only for truly important information
- Not overused

#### **Titles and short descriptions** (1 measure)

**11. Assembly introduction considers target audience** [Important/negotiable]
- Content applies to specific persona or skill level
- Introduction sets context
- Clear about who should read this

#### **Procedures** (6 measures)

**12. Procedures do not include more than 10 steps** [Important/negotiable]
- Keep procedures concise
- Break long procedures into smaller ones
- Maximum 10 steps per procedure

**13. Procedures include command examples** [Important/negotiable]
- Concrete examples provided
- Copy-pasteable code blocks
- Real-world usage shown

**14. Optional and conditional steps use correct formatting** [Important/negotiable]
- Optional steps clearly marked
- Conditional logic properly formatted
- Easy to identify alternatives

**15. Procedures include verification steps** [Important/negotiable]
- How to confirm success
- Expected output shown
- Troubleshooting guidance

**16. Procedures include Additional resources** [Important/negotiable]
- Links to related procedures
- Next steps guidance
- Further reading when relevant

**17. Links to non-Red Hat sites properly handled** [Important/negotiable]
- Acknowledged by Support if needed
- Appropriate disclaimers
- External links justified

#### **Editorial** (6 measures)

**18. Content follows minimum style guide requirements** [Required/non-negotiable]
- IBM Style quick reference
- Red Hat supplementary style guide
- Consistent terminology

**19. No excessive use of screen images** [Important/negotiable]
- Images support, don't replace text
- Used appropriately
- Not over-reliant on screenshots

**20. Content uses appropriate conversational tone** [Important/negotiable]
- Professional but approachable
- Second person ("you")
- Active voice

**21. Tables have captions and are clearly labeled** [Important/negotiable]
- All tables have titles
- Explained in surrounding text
- Clear column headers

**22. Images have captions and alt text** [Important/negotiable]
- Alt text for accessibility
- Captions explain the image
- Explained immediately before or after

**23. Content follows conscious language guidelines** [Required/non-negotiable]
- No problematic terminology
- Inclusive language
- Follows Red Hat conscious language standards

#### **URLs and links** (1 measure)

**24. Content includes links to relevant content in content journey** [Important/negotiable]
- Links support user journey
- Connected to related topics
- Help users navigate to next steps

### Step 3: JTBD Assessment

Additionally assess JTBD principles (see `doc-quality-criteria.md` for details):

- Documentation organized around user jobs vs. features
- Titles use natural, user-centric language
- TOC structure (max 3 levels, proper categorization)
- Parent topics include required elements
- Modular documentation patterns

### Step 4: Generate Report

Create a comprehensive report:

```markdown
# Documentation Quality Assessment Report

**Repository**: [path]
**Date**: [date]
**Files Assessed**: [count]

## CQA Quality Score

**Total Score**: [X/96] ([percentage]%)
- Required criteria (3): [score/12]
- Important criteria (21): [score/84]

**Grade**: [Excellent (90-100%) | Good (75-89%) | Needs Improvement (60-74%) | Poor (<60%)]

## Critical Issues (Required Criteria - Must Fix)

### 1. Content scannability [Score: X/4]
**Files affected**: [list]
**Issues**:
- [specific examples with file:line references]

**Recommendations**:
- [actionable fixes]

### 18. Style guide compliance [Score: X/4]
[similar structure]

### 23. Conscious language [Score: X/4]
[similar structure]

## High Priority Issues (Important Criteria - Scoring < 3)

[List all Important criteria that scored 1 or 2]

For each:
- **Quality measure**: [name]
- **Score**: [X/4]
- **Files affected**: [list with examples]
- **Impact**: [why this matters to users]
- **Recommendations**: [specific, actionable fixes]

## Good Practices Found

[List criteria that scored 4/4 with examples of what they did well]

## JTBD Assessment

**JTBD Alignment**: [Excellent | Good | Fair | Poor]

[Details on JTBD organization, titles, structure]

## Detailed Score Breakdown

| Quality Measure | Level | Score | Status |
|----------------|-------|-------|--------|
| 1. Content is scannable | Required | X/4 | [emoji] |
| 2. Clearly written | Important | X/4 | [emoji] |
[... all 24 measures]

## Overall Recommendations

1. [Top priority action]
2. [Second priority]
3. [Third priority]

## Next Steps

Would you like me to:
1. Fix specific issues (provide file list)
2. Rewrite sections following CQA and JTBD principles
3. Restructure the documentation
4. Create missing parent topics or procedures
5. Generate a detailed action plan with issue tickets
```

### Step 5: Writer Interaction

After presenting the report:

1. **Highlight the top 3 critical issues** that need immediate attention
2. **Show specific examples** from their documentation
3. **Ask**: "Would you like me to:
   - Fix specific CQA issues (which ones)?
   - Improve JTBD alignment?
   - Rewrite specific sections?
   - Create an action plan with tickets for each issue?
   - All of the above?"
4. **Wait for confirmation** before making changes
5. **If approved**, work on issues one at a time, showing progress

## Scoring Formula

**CQA Score** (out of 96):
- 3 Required criteria × 4 points = 12 points max
- 21 Important criteria × 4 points = 84 points max
- Total: 96 points

**Percentage Grades**:
- 90-100%: Excellent (ready to publish)
- 75-89%: Good (minor improvements needed)
- 60-74%: Needs Improvement (significant work required)
- <60%: Poor (major overhaul needed)

## Assessment Tips

1. **Be specific**: Always cite file paths and line numbers
2. **Provide examples**: Show both good and bad practices
3. **Be constructive**: Frame issues as opportunities for improvement
4. **Prioritize**: Focus on Required criteria first, then high-impact Important criteria
5. **Consider context**: Some criteria may not apply to all documentation types
6. **Look for patterns**: If multiple files have the same issue, note it as a systemic problem
