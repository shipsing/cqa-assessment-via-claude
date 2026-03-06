# Documentation Quality Assessment Criteria

This document defines the quality criteria used by the documentation assessment skill. These criteria are based on Red Hat's Jobs to be Done (JTBD) strategy and Content Quality Assessment (CQA) standards.

## 1. JTBD Alignment (30 points)

Documentation should be organized around **what users are trying to accomplish** (their jobs), not around product features.

### What to Check

#### ✅ Good Practice
- Documentation sections named after user goals: "Improving Performance," "Managing User Access"
- TOC reflects user workflows and outcomes
- Content grouped by user tasks, not by product components
- Job statements present: "When [situation], I want to [motivation], so I can [expected outcome]"

#### ❌ Poor Practice
- Sections named after features: "The Analytics Dashboard," "API Reference"
- TOC lists product components without context
- Documentation mirrors product architecture instead of user needs
- No clear connection between content and user goals

### Examples

**Poor** (Feature-focused):
```
## Ansible Playbooks
### Playbook Syntax
### Playbook Variables
### Playbook Handlers
```

**Good** (Job-focused):
```
## Define Automation Workflows
When you need to automate repetitive IT tasks, you want to create reusable workflows so you can standardize operations and reduce manual errors.

### Create your first automation workflow
### Customize workflows with variables
### Handle task failures and notifications
```

## 2. Title Quality (20 points)

Titles should use natural language that users would actually search for, focusing on outcomes rather than features.

### JTBD-Style Title Guidelines

#### Use action verbs expressing intent
- ✅ "Monitor application performance"
- ❌ "Performance Monitoring"

#### Focus on user outcomes
- ✅ "Reduce deployment time with automated builds"
- ❌ "Build Automation Features"

#### Avoid product-specific jargon (except industry standards)
- ✅ "Secure your API with OAuth 2.0"
- ❌ "Configure the AuthManager Module"

#### Use natural, task-oriented phrasing
- ✅ "Set up user authentication"
- ✅ "Create a new deployment"
- ✅ "Track customer engagement"
- ❌ "Using the Deployment Wizard"
- ❌ "Customer Analytics Tools"

#### State benefits or context when helpful
- ✅ "Control team access with roles and permissions"
- ❌ "Managing Roles and Permissions"

### What to Check
- Do titles start with action verbs? (Set up, Create, Monitor, Configure, Deploy, etc.)
- Do titles reflect user goals rather than product features?
- Can a user find this content by searching for their problem?
- Is industry-standard terminology used appropriately?

## 3. Content Structure (20 points)

Proper TOC organization following JTBD principles.

### TOC Structure Requirements

**Hierarchy**:
```
Category [Level 0 - not counted toward nesting]
  └─ Job to be Done [Level 1]
      ├─ Smaller Job or User Story [Level 2]
      │   ├─ User Story/Concept/Procedure [Level 3]
      │   ├─ User Story/Concept/Procedure [Level 3]
      │   └─ User Story/Concept/Procedure [Level 3]
      └─ User Story [Level 2]
```

**Rules**:
- Maximum 3 levels of nesting (excluding categories)
- Categories group similar content but don't contain content themselves
- Level 1: Top-level jobs (user goals)
- Level 2: Smaller jobs or user stories
- Level 3: Specific content (procedures, concepts, references)

### Categories

Standard categories align with user journeys:
- **Get Started**: Initial setup and onboarding
- **Configure**: Setup and customization
- **Deploy**: Deployment and rollout
- **Monitor**: Observability and tracking
- **Troubleshoot**: Problem resolution
- **Optimize**: Performance and efficiency improvements
- **Secure**: Security and compliance
- **Integrate**: Connecting with other systems
- **Manage**: Ongoing operations and maintenance

### Parent Topics

Every major job (Level 1) should have a parent topic that includes:

1. **Title in user's natural language**
   - Not product-specific
   - Focuses on the goal

2. **Description of user's outcome** (What + Why)
   - What the user is trying to achieve
   - Why this outcome matters to them

3. **Overview of how the product helps**
   - Map user needs to product capabilities
   - Provide context for how to use the product

4. **High-level steps**
   - Brief overview of the process
   - Links to detailed procedures

### Example Parent Topic

```markdown
## Improving Performance [Level 1 - Parent Topic]

Cluster administrators and DevOps engineers need to support demanding
workloads to enable high-performance computing (HPC), AI/ML, telecom,
or high-traffic web applications. To ensure these workloads run
efficiently, it's important to tune your cluster for performance. This
helps keep applications responsive, improves resource usage, and
supports reliable scaling.

A well-tuned cluster helps you:
- Meet SLAs by keeping applications consistently available
- Reduce costs through efficient resource usage
- Support business growth with reliable scaling

**How the product supports performance optimization**
[Product] provides built-in tools and best practices to help you
monitor and improve performance. You can identify bottlenecks, apply
targeted tuning, and make the most of available hardware.

**To improve performance, follow these steps:**
1. Measure and identify performance bottlenecks
2. Scale your cluster based on workload demands
3. Tune your cluster using recommended settings
4. Troubleshoot performance issues

### Monitor application performance [Level 2 - User Story]
...content...

### Scale resources based on demand [Level 2 - User Story]
...content...
```

## 4. Modular Documentation (15 points)

Proper use of content types: concepts, procedures, and references.

### Content Type Guidelines

#### Concept
- **Purpose**: Explains what something is and why it matters
- **When to use**: Introducing a new idea, feature, or approach
- **Structure**: What → Why → How it works → When to use

#### Procedure (Task)
- **Purpose**: Step-by-step instructions
- **When to use**: User needs to complete a specific task
- **Structure**: Prerequisites → Steps → Verification → Next steps
- **Title pattern**: Action verb + object (e.g., "Create a deployment")

#### Reference
- **Purpose**: Detailed specifications, parameters, options
- **When to use**: User needs to look up specific information
- **Structure**: Organized list or table with descriptions

### User Stories

User stories are specific, actionable tasks:
- Format: "As a [user], I want to [goal], so that [benefit]"
- Each user story should result in one or more procedures
- Multiple user stories can contribute to accomplishing a job

### What to Check
- Is each content type used appropriately?
- Are procedures clearly action-oriented?
- Do concepts provide necessary context without being procedural?
- Are references easy to scan and search?
- Is there a clear progression from concept → procedure → reference?

## 5. User-Centric Language (15 points)

Language should reflect how users think and speak, not internal product terminology.

### Guidelines

#### Focus on user actions and outcomes
- ✅ "When you deploy your application..."
- ❌ "The deployment subsystem..."

#### Use second person ("you") for procedures
- ✅ "You can configure authentication by..."
- ❌ "Users can configure authentication by..."
- ❌ "One can configure authentication by..."

#### Explain the "why" along with the "how"
- ✅ "Configure health checks to automatically restart failed containers and maintain application availability."
- ❌ "Configure health checks."

#### Use active voice
- ✅ "The system restarts the container"
- ❌ "The container is restarted by the system"

#### Avoid unnecessary jargon
- ✅ "Set up automatic backups"
- ❌ "Configure the backup orchestration subsystem"

### What to Check
- Is the language user-focused rather than system-focused?
- Does the content explain benefits and outcomes?
- Is jargon minimized or explained when necessary?
- Are user motivations addressed?

## Content Quality Assessment (CQA) Integration

The following criteria should be incorporated as they become available from the CQA PDF:

### Placeholder for CQA Criteria
- **Accessibility**: Alt text for images, proper heading hierarchy
- **Accuracy**: Technical correctness, up-to-date information
- **Completeness**: All necessary information provided
- **Clarity**: Clear, concise writing
- **Consistency**: Terminology, formatting, style
- **Searchability**: Keywords, metadata, discoverability

*Note: Update this section after extracting specific criteria from the CQA 2.1 PDF.*

## Scoring Guidelines

### JTBD Alignment (30 points)
- 30 points: All sections organized by user jobs, clear job statements
- 20 points: Mostly job-focused with some feature-oriented sections
- 10 points: Mixed job and feature organization
- 0 points: Entirely feature-focused organization

### Title Quality (20 points)
- 20 points: All titles user-centric, action-oriented, searchable
- 15 points: Most titles follow JTBD principles
- 10 points: Some titles user-focused, many feature-focused
- 5 points: Most titles feature-focused
- 0 points: All titles feature-focused

### Content Structure (20 points)
- 20 points: Perfect TOC structure, all parent topics complete
- 15 points: Good structure with minor issues
- 10 points: Basic structure present but needs improvement
- 5 points: Poor structure, inconsistent organization
- 0 points: No clear structure

### Modular Documentation (15 points)
- 15 points: Excellent use of concepts, procedures, references
- 10 points: Good modular structure
- 5 points: Some modular elements present
- 0 points: No modular structure

### User-Centric Language (15 points)
- 15 points: Consistently user-focused language
- 10 points: Mostly user-focused
- 5 points: Mixed user and system-focused
- 0 points: Entirely system or feature-focused

## Red Flags (Automatic Deductions)

- **-10 points**: No evidence of JTBD organization
- **-5 points**: TOC nested more than 3 levels deep
- **-5 points**: No parent topics for major sections
- **-3 points**: Majority of titles are feature-focused
- **-3 points**: No modular documentation structure
