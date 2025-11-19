# BMM - BMad Method Module

## Overview

The BMM (BMad Method Module) is the core development methodology component of BMAD, providing AI-powered agile development workflows that automatically adapt to project complexity through a scale-adaptive system.

## Core Capabilities

BMM transforms software development by providing:
- **34+ Structured Workflows** across all development phases
- **12+ Specialized Agents** with domain expertise
- **Scale-Adaptive Planning** that matches workflow to project scope
- **Integrated Quality Assurance** with automated test healing
- **Sprint-Based Development** with story lifecycle management

## Agent Ecosystem

### The 12 Specialized Agents

BMM features 12 specialized agents plus the BMad Master orchestrator:

**Development Specialists:**
- **Developer**: Implementation, coding, debugging
- **UX Designer**: User interface, user experience, design systems
- **Tech Writer**: Documentation, technical communication, knowledge management

**Architecture Specialists:**
- **Architect**: System design, technical architecture, scalability
- **Test Architect**: Testing strategy, quality frameworks, automation
- **Game Architect**: Game systems, engine architecture, performance

**Product Specialists:**
- **Product Manager**: Requirements, prioritization, stakeholder management
- **Analyst**: Research, data analysis, business intelligence
- **Game Designer**: Mechanics, balancing, player experience

**Leadership Specialists:**
- **Scrum Master**: Process facilitation, impediment removal, team coaching
- **BMad Master**: Workflow orchestration, agent coordination, methodology guidance
- **Game Developer**: Game implementation, tooling, pipeline

### Party Mode

For strategic, creative, or highly complex tasks, BMM can activate **Party Mode** - enabling 19+ agents to collaborate simultaneously for:
- Strategic planning sessions
- Complex problem-solving
- Creative brainstorming
- Multi-domain challenges
- Critical decision-making

## Scale-Adaptive System

BMM automatically adapts to project complexity through three planning tracks:

### Quick Flow Track
**Best For:**
- Bug fixes
- Minor updates
- Small features
- Quick enhancements

**Characteristics:**
- Minimal planning overhead
- Rapid implementation
- Streamlined validation
- Fast delivery

**Process:**
1. Quick specification
2. Immediate implementation
3. Rapid validation

### BMad Method Track
**Best For:**
- Product development
- Platform creation
- Major features
- New capabilities

**Characteristics:**
- Comprehensive planning
- Structured approach
- Thorough validation
- Quality focus

**Process:**
1. Analysis (optional)
2. Planning (PRD/Tech Spec)
3. Solutioning (Architecture/Epics)
4. Implementation (Sprints/Stories)

### Enterprise Method Track
**Best For:**
- Enterprise systems
- Large-scale platforms
- Mission-critical applications
- Multi-team projects

**Characteristics:**
- Extensive governance
- Compliance tracking
- Multi-stakeholder coordination
- Enterprise standards

**Process:**
1. Strategic analysis
2. Comprehensive planning
3. Detailed solutioning
4. Governed implementation
5. Enterprise QA

## The 34 Workflows

### Phase 1: Analysis (Optional)

**Purpose**: Explore problem space and potential solutions

**Workflows:**
- `brainstorm-project`: Creative problem exploration
- `research-topic`: Deep-dive investigation
- `analyze-requirements`: Requirement discovery and analysis

**When to Use:**
- Unclear requirements
- Novel problems
- Innovation needed
- Strategic decisions

### Phase 2: Planning

**Purpose**: Create comprehensive project documentation

**Workflows:**

**Product Planning:**
- `create-prd`: Product Requirements Document
- `update-prd`: PRD refinement and iteration
- `review-prd`: PRD quality validation

**Technical Planning:**
- `create-tech-spec`: Technical Specification
- `update-tech-spec`: Tech spec refinement
- `review-tech-spec`: Technical review

**Game Planning:**
- `create-gdd`: Game Design Document
- `update-gdd`: GDD iteration
- `create-narrative`: Story and narrative design

**UX Planning:**
- `create-ux-spec`: UX specification and design
- `update-ux-spec`: UX refinement

**Output**: Comprehensive planning documents aligned to project type

### Phase 3: Solutioning

**Purpose**: Design architecture and create implementation epics

**Workflows:**

**Architecture Design:**
- `design-architecture`: System architecture design
- `review-architecture`: Architecture validation
- `design-database`: Data model design
- `design-api`: API specification

**Epic Creation (v6 Improvement):**
- `create-epics`: Break planning into implementable epics
- `refine-epics`: Epic refinement and story creation

**Key Change in v6**: Epics now created AFTER architecture design for better technical alignment

**Output**:
- Detailed architecture documentation
- Implementation epics with stories
- Technical design specifications

### Phase 4: Implementation

**Purpose**: Execute development through sprint-based delivery

**Workflows:**

**Sprint Management:**
- `start-sprint`: Initialize sprint with story selection
- `daily-standup`: Daily progress and impediment tracking
- `end-sprint`: Sprint review and retrospective

**Story Lifecycle:**
- `start-story`: Begin story implementation
- `implement-story`: Core development work
- `review-story`: Code review and validation
- `complete-story`: Story acceptance and closure

**Progress Tracking:**
- `update-story`: Progress updates
- `block-story`: Impediment management
- `refine-backlog`: Backlog grooming

**Output**: Working software delivered incrementally

### Testing & QA

**Purpose**: Ensure quality throughout development

**Workflows:**

**Test Strategy:**
- `create-test-strategy`: Comprehensive test planning
- `design-test-cases`: Test case creation
- `create-test-automation`: Test automation framework

**Quality Assurance:**
- `run-tests`: Test execution
- `review-test-results`: Test analysis
- `automated-test-healing`: Self-repairing tests (v6 feature)

**Bug Management:**
- `report-bug`: Bug documentation
- `triage-bugs`: Bug prioritization
- `fix-bug`: Bug resolution

**Output**: Quality assurance and validated deliverables

## Development Approaches

### Greenfield Development

**Use Case**: New project from scratch

**Process:**
1. Initialize with `*workflow-init`
2. Select Greenfield approach
3. Follow standard BMad Method phases
4. Build on clean foundation

**Benefits:**
- No legacy constraints
- Optimal architecture
- Modern best practices
- Clean implementation

### Brownfield Development

**Use Case**: Existing codebase integration

**Process:**
1. Codebase documentation phase
2. Legacy analysis
3. Integration planning
4. Incremental adoption

**Special Workflows:**
- `document-codebase`: Existing system analysis
- `create-integration-plan`: Migration strategy
- `refactor-legacy`: Modernization approach

**Benefits:**
- Preserves existing investment
- Gradual improvement
- Risk mitigation
- Knowledge capture

### Enterprise Agentic Development

**Use Case**: Large team collaboration

**Process:**
1. Team structure definition
2. Governance framework setup
3. Workflow customization
4. Cross-team coordination

**Special Considerations:**
- Multiple team coordination
- Compliance requirements
- Stakeholder management
- Enterprise standards

## Quick Start Guide

### 1. Initialize Your Project
```
*workflow-init
```

The system will:
- Analyze project scope
- Recommend workflow track
- Suggest starting phase
- Configure agents

### 2. Choose Your Path

**For Bug Fixes**: Quick Spec Flow
```
*quick-spec
```

**For New Projects**: Scale-Adaptive System
```
*create-prd (or *create-tech-spec)
```

**For Existing Code**: Brownfield Guide
```
*document-codebase
```

### 3. Follow the Workflow

Each workflow provides:
- Clear step-by-step guidance
- Agent recommendations
- Validation checkpoints
- Next step suggestions

### 4. Validate Progress

At phase boundaries:
- Review deliverables
- Validate quality
- Confirm readiness
- Plan next phase

## Best Practices

### Planning Phase
✅ Invest time in thorough planning
✅ Engage Product Manager and Architect early
✅ Create comprehensive PRD and Tech Spec
✅ Review and validate documents before proceeding
✅ Get stakeholder approval

### Solutioning Phase
✅ Design architecture before creating epics (v6)
✅ Engage Test Architect for quality planning
✅ Break epics into right-sized stories
✅ Define clear acceptance criteria
✅ Consider technical debt

### Implementation Phase
✅ Keep sprints time-boxed
✅ Hold daily standups
✅ Conduct code reviews for every story
✅ Run automated tests continuously
✅ Update documentation as you code
✅ Maintain test coverage

### Quality Assurance
✅ Write tests before implementation (TDD)
✅ Automate regression testing
✅ Use Test Architect for strategy
✅ Enable automated test healing (v6)
✅ Track and triage bugs promptly

## Integration Points

BMM integrates with other BMAD modules:

**With BMB (BMad Builder):**
- Create custom agents for domain expertise
- Design organization-specific workflows
- Build company process automation

**With CIS (Creative Intelligence Suite):**
- Brainstorming workflows powered by CIS
- Creative problem-solving
- Innovation facilitation

**With BMad Core:**
- Universal agent framework
- Workflow orchestration
- Collaboration engine

## Version 6 Improvements

**Key Enhancements:**
- Epics now created AFTER architecture design
- Automated test healing capabilities
- Improved workflow structure
- Enhanced agent coordination
- Better brownfield support
- Streamlined documentation

## Common Workflows by Scenario

### Starting a New Product
1. `*workflow-init` → Select BMad Method
2. `*create-prd` → Product planning
3. `*create-tech-spec` → Technical planning
4. `*design-architecture` → System design
5. `*create-epics` → Implementation breakdown
6. `*start-sprint` → Begin development

### Fixing a Bug
1. `*quick-spec` → Document the fix
2. `*implement-story` → Fix the bug
3. `*run-tests` → Validate fix
4. `*complete-story` → Close the work

### Adding a Feature
1. `*create-prd` → Feature requirements
2. `*design-architecture` → Technical approach
3. `*create-epics` → Break down work
4. `*start-sprint` → Implement
5. `*run-tests` → Validate

### Modernizing Legacy Code
1. `*document-codebase` → Understand existing system
2. `*create-integration-plan` → Migration strategy
3. `*refactor-legacy` → Incremental improvement
4. `*run-tests` → Ensure no regressions

## Community Resources

**Getting Help:**
- Discord Community: Real-time support
- GitHub Issues: Bug reports and features
- YouTube Tutorials: Video guides
- Documentation: Comprehensive references

**Quick Navigation:**
- Bug fixes → Quick Spec Flow
- New projects → Scale Adaptive System
- Existing code → Brownfield Guide
- Questions → Discord Community

## Reference

- Main BMAD Repository: https://github.com/bmad-code-org/BMAD-METHOD
- BMM Documentation: `/src/modules/bmm/docs/`
- Workflow Reference: Complete workflow catalog
- Agent Guide: Detailed agent capabilities
- Quick Start: 15-minute introduction
