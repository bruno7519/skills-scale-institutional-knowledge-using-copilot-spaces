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

## QA / Test Leads

### Role Summary
QA / Test Leads define and coordinate the test strategy used to verify that features meet quality and acceptance criteria before release.

### Responsibilities
- Define test scope, coverage, automation, and acceptance testing approaches
- Establish release-entry quality criteria and track defects
- Validate testability and coordinate defect remediation with Developers
- Confirm acceptance criteria with Product Managers
- Communicate quality risks and readiness to Project Managers

### Goals
- Prevent defects from reaching production
- Provide clear, repeatable evidence of feature acceptance
- Improve testability and shift quality checks earlier in delivery

### Typical Communication
- Test planning and quality-risk reviews
- Defect triage and acceptance discussions
- Release-readiness reports

### Interactions with other personas
- Partner with Developers on testability and defect remediation.
- Align acceptance coverage with Product Managers.
- Surface quality risks and release blockers to Project Managers.
- Collaborate with Security Leads on security testing and Release Managers on release-entry decisions.

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and ensure that deployments are controlled, observable, and reversible.

### Responsibilities
- Schedule deployment windows and coordinate release activities
- Verify release notes, smoke tests, rollback plans, and required approvals
- Track release status, issues, and follow-up actions
- Communicate release decisions and outcomes to stakeholders

### Goals
- Deliver releases safely and predictably
- Reduce deployment disruption and recovery time
- Ensure every release has clear ownership and a rollback path

### Typical Communication
- Release readiness reviews and deployment checklists
- Go/no-go discussions
- Release status updates and incident handoffs

### Interactions with other personas
- Coordinate implementation readiness with Developers.
- Confirm validation completion with QA / Test Leads.
- Align scope and timing with Product Managers.
- Coordinate schedules, risks, stakeholder communication, and escalation with Project Managers.
- Work with Operations / SRE / Support Leads on deployment and production monitoring.

---

## Security Leads

### Role Summary
Security Leads identify security risks, define required controls, and coordinate security assurance across delivery and operations.

### Responsibilities
- Review threats and security risks for features and integrations
- Define security requirements and required remediations
- Coordinate threat modeling, security testing, and incident-response activities
- Validate significant findings and mitigations before release

### Goals
- Reduce security risk in delivered products
- Establish repeatable security review and escalation practices
- Ensure remediation owners and deadlines are clear

### Typical Communication
- Threat modeling and security risk reviews
- Security findings and remediation triage
- Incident coordination and release escalation

### Interactions with other personas
- Guide Developers on secure implementation and remediation.
- Partner with QA / Test Leads on security test coverage.
- Coordinate mitigation ownership and release impact with Project Managers.
- Work with Release Managers on security gates and Operations / SRE / Support Leads on incident response.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads ensure that project success is measurable, that required telemetry is available, and that outcomes are evaluated with reliable data.

### Responsibilities
- Define success metrics and analysis plans
- Specify instrumentation and data-quality requirements
- Validate event and metric implementation
- Produce reports and interpret outcomes for project decisions

### Goals
- Make project outcomes measurable and evidence-based
- Improve the quality and completeness of product telemetry
- Provide timely insight into adoption, quality, and business impact

### Typical Communication
- Metrics and instrumentation reviews
- Data-quality checks
- Outcome reports and experiment readouts

### Interactions with other personas
- Collaborate with Product Managers to define success measures and evaluate outcomes.
- Align instrumentation and telemetry implementation with Developers.
- Coordinate data validation with QA / Test Leads.
- Provide reporting cadence and decision insights to Project Managers and stakeholders.

---

## Operations / SRE / Support Leads

### Role Summary
Operations / SRE / Support Leads establish operational readiness and ensure that released services can be monitored, supported, and recovered.

### Responsibilities
- Define monitoring, alerting, capacity, on-call, and support requirements
- Document support and escalation procedures
- Validate rollback and recovery plans
- Coordinate operational incidents and follow-up improvements

### Goals
- Maintain reliable, observable, and supportable production services
- Reduce mean time to detect, respond, and recover
- Ensure ownership is clear after deployment

### Typical Communication
- Operational readiness reviews
- On-call and support handoffs
- Incident updates and retrospectives

### Interactions with other personas
- Define reliability and observability requirements with Developers.
- Coordinate deployment readiness and rollback expectations with Release Managers.
- Communicate operational risks and mitigation status to Project Managers.
- Support Change / Enablement Leads with customer-facing procedures and escalation content.

---

## Change / Enablement Leads

### Role Summary
Change / Enablement Leads prepare people, documentation, and support processes so that stakeholders and users can adopt delivered changes successfully.

### Responsibilities
- Plan training, documentation, communications, and enablement activities
- Define change readiness and adoption measures
- Coordinate rollout sequencing and stakeholder support
- Gather adoption feedback for future improvement

### Goals
- Improve stakeholder and customer readiness
- Reduce confusion and support burden during change
- Increase adoption and realization of expected outcomes

### Typical Communication
- Enablement and rollout planning
- Training and stakeholder communications
- Adoption and feedback reviews

### Interactions with other personas
- Partner with Product Managers on value messaging and success measures.
- Align rollout timelines and stakeholder plans with Project Managers.
- Coordinate customer-facing procedures and known issues with Operations / SRE / Support Leads.
- Incorporate release plans and timing from Release Managers.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

