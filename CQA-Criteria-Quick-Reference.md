# CQA 2.1 Quality Criteria - Quick Reference

This is a quick reference for the 24 quality measures from Red Hat's Content Quality Assessment (CQA) 2.1.

## Scoring System

- **4 points**: Meets criteria
- **3 points**: Mostly meets criteria (Important/negotiable only)
- **2 points**: Mostly does not meet criteria (Important/negotiable only)
- **1 point**: Does not meet criteria
- **N/A**: Not applicable (no score)
- **No data**: Not assessed yet (no score)

---

## Content is Easy to Read (5 measures)

### 1. Content is scannable ⚠️ REQUIRED
- Short sentences (≤22 words recommended)
- Short paragraphs (2-3 sentences recommended)
- Bulleted lists
- Graphics/diagrams for complex procedures

### 2. Content is clearly written and understandable
- Follow minimalism principles
- Clear, concise writing
- Easy to understand for target audience

### 3. Content uses simple words
- Avoid jargon where possible
- Use common terminology
- Define technical terms when necessary

### 4. Content meets minimum readability test score
- **Minimum**: 11-12th grade level
- **Target**: 9th grade level
- Use readability checkers (Flesch-Kincaid, etc.)

### 5. Remove fluff (Minimalism)
- No unnecessary words or phrases
- Direct, action-oriented language
- See: [Minimalism guidelines](https://redhat-documentation.github.io/supplementary-style-guide/#minimalism)

---

## Content is User-Focused (5 measures)

### 6. Content applies to the target persona
- Addresses specific user roles
- Appropriate skill level
- Relevant to user goals
- Use content journey/mini content journey templates

### 7. Content addresses pain points
- Covers common user problems
- Provides solutions to likely issues
- Anticipates user questions
- Use content journey templates to identify pain points

### 8. New terms and acronyms are defined before use
- First use includes definition
- Glossary or inline explanations
- No unexplained jargon

### 9. Additional resources include useful links
- Links to relevant Red Hat documentation
- Cross-references to related topics
- Useful, not distracting links
- Don't risk taking users away from current task unnecessarily

### 10. Admonitions used only for important content
- Notes, warnings, tips used sparingly
- Only for truly important/noteworthy information
- Don't overuse admonitions
- See: [IBM Style admonitions](https://www.ibm.com/docs/en/ibm-style?topic=format-notes)

---

## Titles and Short Descriptions (1 measure)

### 11. Assembly introduction considers target audience
- Content applies to specific persona or skill level
- Introduction sets context
- Clear about who should read this
- See: [Assembly guidelines](https://redhat-documentation.github.io/modular-docs/#assembly-guidelines)

---

## Procedures (6 measures)

### 12. Procedures do not include more than 10 steps
- Keep procedures concise
- Break long procedures into smaller ones
- Maximum 10 steps per procedure

### 13. Procedures include command examples
- Concrete examples provided
- Copy-pasteable code blocks
- Real-world usage shown

### 14. Optional and conditional steps use correct formatting
- Optional steps clearly marked
- Conditional logic properly formatted
- Easy to identify alternatives
- See: [IBM Style procedures](https://www.ibm.com/docs/en/ibm-style?topic=format-procedures#indicating-optional-and-conditional-steps)

### 15. Procedures include verification steps
- How to confirm success
- Expected output shown
- Troubleshooting guidance when useful

### 16. Procedures include Additional resources
- Links to related procedures
- Next steps guidance
- Further reading when relevant

### 17. Links to non-Red Hat sites properly handled
- Acknowledged by Support if needed
- Appropriate disclaimers included
- External links justified

---

## Editorial (6 measures)

### 18. Content follows minimum style guide requirements ⚠️ REQUIRED
- [IBM Style quick reference](https://spaces.redhat.com/pages/viewpage.action?spaceKey=CCSENABLE&title=IBM+Style%3A+quick+reference)
- [Red Hat supplementary style guide](https://redhat-documentation.github.io/supplementary-style-guide/)
- Consistent terminology

### 19. No excessive use of screen images
- Images support, don't replace text
- Used appropriately
- Not over-reliant on screenshots
- See: [IBM Style screen captures](https://www.ibm.com/docs/en/ibm-style?topic=format-figures#screen-captures)

### 20. Content uses appropriate conversational tone
- Professional but approachable
- Second person ("you")
- Active voice
- See: [Conversational style](https://redhat-documentation.github.io/supplementary-style-guide/#conversational-style)

### 21. Tables have captions and are clearly labeled
- All tables have titles
- Explained in surrounding text
- Clear column headers

### 22. Images have captions and alt text
- Alt text for accessibility
- Captions explain the image
- Explained immediately before or after
- See: [Red Hat CCS peer review guide (usability)](https://ccs-internal-documentation.pages.redhat.com/peer-review/#_usability)

### 23. Content follows conscious language guidelines ⚠️ REQUIRED
- No problematic terminology
- Inclusive language
- Follows Red Hat conscious language standards
- See:
  - [Conscious language in open source](https://github.com/conscious-lang/conscious-lang-docs)
  - [Red Hat conscious language terminology](https://redhat-documentation.github.io/supplementary-style-guide/#conscious-language)

---

## URLs and Links (1 measure)

### 24. Content includes links to relevant content in content journey
- Links support user journey
- Connected to related topics
- Help users navigate to next steps

---

## Summary

**Total Possible Score**: 96 points
- **3 Required criteria** (1, 18, 23): 12 points
- **21 Important criteria**: 84 points

**Quality Grades**:
- **90-100%** (86-96 pts): Excellent - Ready to publish
- **75-89%** (72-85 pts): Good - Minor improvements needed
- **60-74%** (58-71 pts): Needs Improvement - Significant work required
- **<60%** (<58 pts): Poor - Major overhaul needed

---

## Reference Links

- [JTBD Strategy Guide](JTBD%20Strategy.md)
- [Modular Documentation Reference](https://redhat-documentation.github.io/modular-docs/)
- [Red Hat Supplementary Style Guide](https://redhat-documentation.github.io/supplementary-style-guide/)
- [IBM Style Guide](https://www.ibm.com/docs/en/ibm-style)
- [Minimalism Guidelines](https://redhat-documentation.github.io/supplementary-style-guide/#minimalism)
- [Conscious Language](https://redhat-documentation.github.io/supplementary-style-guide/#conscious-language)
