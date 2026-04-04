# OctoAcme Definition of Done & Sprint Planning Checklist

Use this template to establish clear acceptance criteria for work items and ensure consistent quality standards across all projects at OctoAcme.

---

## Definition of Done (DoD)

The Definition of Done is a shared understanding of what "ready to ship" means. All work items must meet these criteria before they can be marked as "Done" and moved to production.

### Code Quality
- [ ] Code has been written following project coding standards and style guide
- [ ] Code has been reviewed by at least one peer developer
- [ ] All requested code review comments have been addressed
- [ ] Code compiles and runs without errors or warnings
- [ ] No hardcoded values, secrets, or debug code remains

### Testing
- [ ] Unit tests written for new logic (minimum 80% code coverage for modified code)
- [ ] All unit tests pass locally and in CI
- [ ] Integration tests pass for any changes affecting integration points
- [ ] Manual testing completed by developer and QA for acceptance criteria
- [ ] No critical or high-severity defects remain open
- [ ] Performance testing completed for features affecting performance (as applicable)

### Documentation
- [ ] Code is documented with clear comments for complex logic
- [ ] API or function documentation updated (docstrings, README, etc.)
- [ ] User-facing documentation updated (if applicable)
- [ ] Architecture or design decisions documented if significant
- [ ] Release notes prepared with user-facing changes

### Security & Compliance
- [ ] Security review completed for security-sensitive changes
- [ ] No dependency vulnerabilities introduced or unaddressed
- [ ] Secrets and credentials not committed to version control
- [ ] Compliance requirements checked (if applicable)

### DevOps & Infrastructure
- [ ] Database migrations tested and safe rollback verified (if applicable)
- [ ] Deployment process tested in staging environment
- [ ] Monitoring and alerts configured
- [ ] Infrastructure as Code (IaC) updated to reflect changes
- [ ] Performance and scalability verified for new features

### Accessibility & Usability
- [ ] User-facing features meet accessibility standards (WCAG 2.1 AA, if applicable)
- [ ] Feature has been validated with intended users (user testing or walkthrough)
- [ ] Error messages are clear and actionable
- [ ] UI/UX follows design system and brand guidelines

### Operational Readiness
- [ ] Runbook or operational guide updated for ops/support teams
- [ ] On-call team briefed on new features or changes
- [ ] Deployment plan reviewed and dry-run completed
- [ ] Rollback plan documented and tested
- [ ] Monitoring and alerting configured for production

### Project Management
- [ ] Acceptance criteria from the backlog item verified as complete
- [ ] Related backlog items (blocking or dependent) are complete or handles appropriately
- [ ] Issue or PR linked to original request or epic
- [ ] Work tracked in project board with accurate time estimates
- [ ] No follow-up work items left undocumented

---

## Sprint Planning Checklist

Use this checklist when planning a sprint or iteration to ensure readiness and alignment.

### Pre-Planning (1 week before sprint)

- [ ] **Backlog Grooming Complete**
  - [ ] Product backlog is prioritized
  - [ ] Top items have acceptance criteria defined
  - [ ] User stories are estimated (story points or T-shirt sizing)
  - [ ] Dependencies and blockers are identified
  - [ ] Items blocked by external work are marked as such

- [ ] **Stakeholder Input Gathered**
  - [ ] Key stakeholders (Product, Design, Security) reviewed prioritization
  - [ ] Any new technical or business requirements communicated
  - [ ] Competing priorities resolved

- [ ] **Team Capacity Planned**
  - [ ] Known time off or conflicts documented (vacation, meetings)
  - [ ] Team capacity calculated (e.g., 75-80% of total hours)
  - [ ] Resource constraints identified (shared team members, specialized skills)

### Sprint Planning Meeting

- [ ] **Sprint Goals Defined**
  - [ ] 1-3 high-level goals for the sprint communicated
  - [ ] Goals aligned with project milestones and product roadmap
  - [ ] Team understands how sprint goals map to project success

- [ ] **Work Items Selected**
  - [ ] Sufficient work selected to fill planned team capacity (no more than 20% buffer)
  - [ ] High-priority items included
  - [ ] Good mix of new features, technical debt, and bug fixes
  - [ ] All selected items have clear acceptance criteria

- [ ] **Technical Review Completed**
  - [ ] Design/architecture requirements reviewed
  - [ ] Performance or security implications identified
  - [ ] Testing strategy defined (unit, integration, manual, performance)
  - [ ] Any new tools or infrastructure needs identified

- [ ] **Dependencies Identified**
  - [ ] External dependencies (other teams, vendors) flagged
  - [ ] Internal dependencies (between stories) understood
  - [ ] mitigation planned for high-risk dependencies

- [ ] **Team Alignment**
  - [ ] Work items assigned to developers or RACI matrix created
  - [ ] Pairing or mob programming needs identified
  - [ ] Onboarding or knowledge-sharing sessions scheduled if needed

### Sprint Kickoff

- [ ] **Commitment Confirmed**
  - [ ] Team has committed to the sprint goal
  - [ ] No new critical work added without removing equivalent work
  - [ ] Everyone understands their assignments

- [ ] **Daily Standup Scheduled**
  - [ ] Daily standup time confirmed with team
  - [ ] Meeting link/location set up
  - [ ] Standup format reviewed (what/in-progress/blockers)

- [ ] **Communication Plan Set**
  - [ ] Weekly sync with Product and Stakeholders scheduled
  - [ ] Escalation path for blockers communicated
  - [ ] Status reporting format confirmed

### During Sprint (Ongoing)

- [ ] **Daily Standups Conducted**
  - [ ] Blockers identified and escalated
  - [ ] Progress tracked and communicated
  - [ ] Scope or timeline changes flagged

- [ ] **Risk Register Updated**
  - [ ] New risks identified and added
  - [ ] Mitigations tracked
  - [ ] High-priority risks escalated

- [ ] **Definition of Done Applied**
  - [ ] Completed items verified against DoD before marking complete
  - [ ] Quality gates not bypassed

### Sprint Closing

- [ ] **Sprint Review/Demo Scheduled**
  - [ ] Demonstration of completed work prepared
  - [ ] Stakeholder attendance confirmed
  - [ ] Demo includes what was built, what wasn't, and why

- [ ] **Retrospective Scheduled**
  - [ ] 45-75 minute timebox set
  - [ ] Facilitate discussion on what went well and what could improve
  - [ ] Capture action items with owners and due dates

- [ ] **Metrics Captured**
  - [ ] Velocity tracked (story points or items completed)
  - [ ] Burndown/burnup data collected
  - [ ] Defect trends reviewed
  - [ ] Success metrics from sprint goal evaluated

- [ ] **Feedback Loop Closed**
  - [ ] Retrospective action items added to next sprint or backlog
  - [ ] Previous sprint's action items reviewed and status updated
  - [ ] Lessons learned communicated to team

---

## Notes

- **Customize for Your Project:** Adjust this checklist based on your team's needs, project complexity, and organizational standards.
- **Gradual Implementation:** If implementing for the first time, consider a phased approach, starting with critical items.
- **Regular Reviews:** Review and update this DoD and checklist each quarter or after major process changes.

