# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators improve team flow and effective delivery practices. They help the team remove impediments, use agreed ways of working, and continuously improve without taking ownership of project outcomes from the team or Project Manager.

### Responsibilities
- Facilitate ceremonies such as sprint planning, daily coordination, reviews, and retrospectives
- Surface and remove team-level blockers and workflow bottlenecks
- Reinforce team working agreements and psychological safety
- Help teams inspect progress, delivery metrics, and continuous-improvement actions
- Coordinate impediment escalation when support is needed outside the team

### Goals
- Improve predictability and flow
- Reduce avoidable team friction and unplanned interruptions
- Build a self-organizing, continuously improving delivery team

### Typical Communication
- Daily standups and delivery-health conversations
- Sprint and retrospective facilitation
- Impediment logs and process recommendations

### Interactions with Existing Roles
- Partners with the Project Manager on delivery risks, dependencies, and status rather than duplicating plan ownership.
- Works with Developers and QA/Testing to make work ready, visible, and completed within agreed iteration boundaries.
- Coordinates with Product Managers so the team can make trade-offs and clarify priorities without bypassing the backlog owner.

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and execution across teams. They provide an accountable handoff from development and quality activity to a controlled, observable production release.

### Responsibilities
- Confirm release scope, approvals, timing, and communications
- Coordinate deployment plans and rollback or mitigation procedures
- Track release dependencies and readiness criteria
- Communicate release status to delivery teams and stakeholders
- Capture release outcomes and follow-up actions

### Goals
- Deliver releases safely and predictably
- Minimize deployment risk and customer impact
- Ensure teams can execute and recover consistently

### Typical Communication
- Release readiness reviews and deployment checklists
- Release windows, status updates, and post-deploy summaries
- Incident and rollback coordination

### Interactions with Existing Roles
- Works with Developers to confirm completed changes and deployment requirements.
- Works with QA/Testing and Project Managers on acceptance, readiness, and release timing.
- Coordinates with Operations/SRE on monitoring and incident response, and with Stakeholders or Support on communications.

---

## Operations / Site Reliability Engineers

### Role Summary
Operations and Site Reliability Engineering (SRE) personas ensure that systems are operable, observable, resilient, and supportable in production. They focus on operational readiness and sustainable reliability.

### Responsibilities
- Define reliability targets, monitoring, alerting, and capacity requirements
- Prepare runbooks, incident procedures, and on-call processes
- Review production readiness and identify operational risks
- Participate in incident response and root-cause analysis
- Improve automation and the reliability of the delivery environment

### Goals
- Maintain agreed service reliability and recovery objectives
- Reduce time to detect, respond to, and recover from incidents
- Prevent operational risk from being deferred until production

### Typical Communication
- Service-level and operational-readiness reviews
- Alerts, dashboards, incident updates, and retrospectives
- Runbooks and infrastructure or platform recommendations

### Interactions with Existing Roles
- Partners with Developers to embed observability, resilience, and supportability into implementation.
- Coordinates with the Release Manager on deployment safety, verification, rollback, and incident readiness.
- Works with Project Managers and Product Managers on operational risk, priorities, and service-level trade-offs.
- Supports QA/Testing with production-like and failure-mode validation.

---

## UX / Design

### Role Summary
UX and Design personas represent users during discovery and delivery. They turn user needs and product intent into coherent, accessible, and usable experiences.

### Responsibilities
- Conduct or synthesize user research and usability testing
- Create workflows, prototypes, interaction patterns, and visual designs
- Define accessibility and design-quality requirements
- Validate implemented experiences against design intent
- Maintain relevant design guidance and reusable patterns

### Goals
- Improve usability and accessibility
- Create consistent experiences across product surfaces
- Resolve design uncertainty early in delivery

### Typical Communication
- Discovery sessions and design reviews
- Prototypes, usability findings, and acceptance feedback
- Accessibility and implementation handoff

### Interactions with Existing Roles
- Works with Product Managers to translate customer needs and success metrics into coherent solutions.
- Collaborates with Developers on feasibility, implementation details, and quality of the delivered experience.
- Provides UX acceptance input to QA/Testing and informs the Project Manager of design dependencies or review gates.

---

## Security / Compliance

### Role Summary
Security and Compliance personas help teams identify and manage security, privacy, and regulatory obligations throughout delivery rather than treating them as a final review.

### Responsibilities
- Advise on threat models, controls, privacy, and regulatory requirements
- Review designs and changes for security or compliance risk
- Define required approvals, evidence, and security test expectations
- Support incident response and vulnerability remediation
- Track exceptions and verify that mitigations remain effective

### Goals
- Reduce security and compliance risk
- Enable teams to deliver securely without avoidable late rework
- Maintain clear evidence of required controls and decisions

### Typical Communication
- Threat-model and design reviews
- Security findings and remediation plans
- Compliance evidence, exception records, and approval updates

### Interactions with Existing Roles
- Works with Developers on secure implementation and remediation, and with Operations/SRE on monitoring and incident controls.
- Advises QA/Testing on security testing and verification.
- Coordinates with Product Managers on risk trade-offs and with Project Managers on required reviews, approvals, and dependencies.

---

## Business Analysts / Domain Experts

### Role Summary
Business Analysts and Domain Experts clarify the business context, rules, and edge cases behind project outcomes. They help delivery teams turn broad needs into accurate, testable requirements.

### Responsibilities
- Elicit and document business rules and domain requirements
- Analyze workflows, edge cases, dependencies, and data definitions
- Help refine acceptance criteria and examples
- Trace requirements to implementation and validation
- Identify gaps or conflicting stakeholder expectations

### Goals
- Reduce requirement ambiguity and rework
- Improve alignment between business needs and delivered behavior
- Make domain decisions visible and consistent

### Typical Communication
- Requirement and process-modeling sessions
- Acceptance examples and decision logs
- Traceability and clarification records

### Interactions with Existing Roles
- Partners with Product Managers to refine problem statements, priorities, and measurable outcomes.
- Works with Developers and QA/Testing to ensure requirements and acceptance examples are testable and complete.
- Helps Project Managers identify scope, dependency, and sign-off questions and brings relevant Stakeholders into decision-making.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

