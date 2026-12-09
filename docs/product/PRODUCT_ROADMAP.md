# Product Roadmap

> **Document type:** Product Development Roadmap  
> **Project:** Inkyra  
> **Status:** Initial version  
> **Scope:** Product evolution and feature development

---

## 1. Purpose

This roadmap defines the product evolution strategy for Inkyra.

It organizes development into progressive phases, from consolidating existing functionality to building a complete community and gaming platform.

The roadmap focuses on:

- Product improvements.
- New functional capabilities.
- Community experience.
- Gaming differentiation.
- Dashboard integration.
- Long-term product scalability.

It does not replace the technical remediation roadmap defined in `AUDIT_ROADMAP.md`.

## 2. Roadmap Principles

Inkyra will evolve according to the following principles:

1. **Stability before expansion:** existing features must provide a reliable foundation.
2. **Progressive development:** new capabilities should build on established functionality.
3. **Community-first experience:** features must provide practical value to server administrators and members.
4. **Gaming differentiation:** gaming features should remain a central part of Inkyra's identity.
5. **Unified experience:** Discord commands and dashboard interfaces should work together consistently.
6. **Controlled complexity:** avoid introducing unnecessary complexity before the product requires it.

---

# 3. Development Phases

## Phase 0 — Product Foundation & Stabilization

**Objective:** Establish a reliable and coherent product foundation.

### Scope

- Review existing features against `FEATURE_CATALOG.md`.
- Confirm the actual implementation status of documented features.
- Define expected behavior for existing modules.
- Identify incomplete or inconsistent user experiences.
- Establish shared configuration conventions.
- Clarify interactions between the six product pillars.
- Align product documentation with the actual state of the bot.

### Expected outcome

A clear understanding of what Inkyra currently offers, what needs improvement and what should be developed next.

### Completion criteria

- Existing features have been reviewed.
- Feature statuses are reasonably accurate.
- Product documentation reflects the intended direction.
- The next development priorities are clearly identified.

---

## Phase 1 — Core & Administration

**Objective:** Build a complete and accessible administration foundation.

### Scope

- Improve server-specific configuration.
- Introduce granular permission management.
- Improve command configuration.
- Develop module activation and deactivation.
- Standardize configuration behavior across modules.
- Prepare centralized server management through the dashboard.

### Expected outcome

Administrators can configure and control the main behavior of Inkyra without relying exclusively on manual configuration.

### Completion criteria

- Core settings are consistently managed.
- Administrative permissions are clearly defined.
- Modules can be configured independently.
- Configuration behavior is predictable.

---

## Phase 2 — Moderation & Community

**Objective:** Make Inkyra a practical solution for daily community management.

### Moderation scope

- Improve existing moderation commands.
- Develop a warning system.
- Expand automatic moderation rules.
- Improve moderation logs and history.
- Introduce a reporting workflow.
- Prepare advanced anti-raid capabilities.

### Community scope

- Improve ticket management and customization.
- Develop welcome and goodbye messages.
- Improve automatic role assignment.
- Introduce a suggestions system.
- Add configurable announcements and notifications.

### Expected outcome

Inkyra provides administrators and moderators with a coherent set of tools for managing their communities.

### Completion criteria

- Moderation workflows are consistent.
- Community configuration is accessible.
- Ticket and reporting workflows are clearly defined.
- Members receive a more consistent onboarding experience.

---

## Phase 3 — Gaming Ecosystem

**Objective:** Establish gaming as Inkyra's main differentiator.

### Progression

- Improve XP customization.
- Introduce configurable progression rules.
- Expand rewards and achievements.
- Develop seasonal rankings.
- Improve progression statistics.

### Economy

- Improve economy balancing.
- Expand shop and inventory possibilities.
- Introduce additional economy customization.
- Improve economy statistics and visibility.

### Mini-games

- Improve existing mini-games.
- Introduce additional game modes.
- Improve the relationship between games and progression.
- Expand achievements linked to gaming activity.

### Events & competitions

- Introduce community competitions.
- Develop scheduled gaming events.
- Add event leaderboards.
- Introduce seasonal challenges.

### Expected outcome

A connected gaming ecosystem where progression, achievements, economy and competitions reinforce each other.

### Completion criteria

- Gaming modules provide a coherent experience.
- Administrators can configure the main progression rules.
- Members have meaningful reasons to participate.
- Gaming activity can be measured and displayed.

---

## Phase 4 — Automation & Customization

**Objective:** Give communities greater control over how Inkyra behaves.

### Scope

- Develop custom commands.
- Introduce automation rules.
- Add configurable message templates.
- Develop scheduled messages.
- Introduce event-based triggers.
- Expand module configuration.
- Improve customization through the dashboard.

### Expected outcome

Administrators can adapt Inkyra to their community's identity and automate repetitive tasks.

### Completion criteria

- Customization is accessible and understandable.
- Automation rules have clearly defined behavior.
- Administrators can manage their configurations centrally.
- Modules remain independent and configurable.

---

## Phase 5 — Analytics & Dashboard

**Objective:** Transform the dashboard into the central management interface for Inkyra.

### Dashboard scope

- Implement Discord OAuth2 authentication.
- Introduce server selection and access management.
- Develop centralized server configuration.
- Add moderation management interfaces.
- Add ticket management interfaces.
- Integrate gaming configuration.
- Introduce analytics and statistics visualizations.

### Analytics scope

- Server activity.
- Member engagement.
- Moderation activity.
- Gaming progression.
- Economy activity.
- Bot usage and operational statistics.

### Expected outcome

Administrators can manage their communities and understand their activity through a unified web interface.

### Completion criteria

- Dashboard authentication works reliably.
- Server access is controlled appropriately.
- Main bot modules have corresponding dashboard interfaces.
- Dashboard data is consistent with the bot's state.

---

## Phase 6 — Platform Evolution

**Objective:** Prepare Inkyra for a larger user base and possible commercial development.

This phase is a long-term direction, not a commitment to launch a paid service.

### Scope

- Improve multi-server administration.
- Evaluate scalability requirements.
- Introduce account management.
- Define potential subscription models.
- Evaluate free and premium feature boundaries.
- Improve onboarding for new communities.
- Consider centralized product analytics.
- Prepare operational and support processes.

### Potential future capabilities

- Free and premium plans.
- Advanced analytics.
- Additional customization options.
- Premium gaming features.
- Advanced automation.
- Multi-community administration.

### Expected outcome

A product capable of evolving beyond an individual Discord bot into a sustainable community management platform.

### Completion criteria

- Product and infrastructure requirements are understood.
- Potential subscription models are defined.
- Operational requirements are documented.
- Commercial development is justified by actual user needs.

---

# 4. Priority Strategy

The roadmap follows this general order:

| Order | Phase | Main objective |
|---|---|---|
| 1 | Phase 0 | Understand and consolidate the existing product |
| 2 | Phase 1 | Establish administration foundations |
| 3 | Phase 2 | Improve moderation and community management |
| 4 | Phase 3 | Expand the gaming ecosystem |
| 5 | Phase 4 | Develop automation and customization |
| 6 | Phase 5 | Complete the dashboard and analytics experience |
| 7 | Phase 6 | Prepare long-term platform evolution |

This order is indicative. Dependencies, technical constraints and user feedback may require adjustments.

# 5. Roadmap Management

This roadmap is a living document.

Each phase should be broken down into smaller milestones before implementation.

For each milestone:

1. Define the expected user value.
2. Identify the features concerned.
3. Specify acceptance criteria.
4. Identify dependencies.
5. Estimate implementation complexity.
6. Validate the result before moving forward.
7. Update `FEATURE_CATALOG.md` when feature statuses change.

A phase should not be considered complete simply because its code has been written. The intended user experience must also be validated.

# 6. Out of Scope

This document does not define:

- Technical vulnerability remediation.
- Code-level refactoring priorities.
- Infrastructure migration plans.
- Detailed API specifications.
- Database migration procedures.
- Release versioning and deployment procedures.

These subjects belong in the technical documentation and dedicated audit roadmap.

---

## Related Documents

- `PRODUCT_VISION.md`
- `PRODUCT_PILLARS.md`
- `FEATURE_CATALOG.md`
- `PRODUCT_PRINCIPLES.md`
- `ARCHITECTURE.md`
- `ROADMAP.md`
- `AUDIT.md`
- `AUDIT_ROADMAP.md`
