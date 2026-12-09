# Feature Catalog

> **Document type:** Product Specification  
> **Project:** Inkyra  
> **Status:** Initial version  
> **Scope:** Product features and functional evolution

---

## 1. Purpose

This document provides a structured inventory of Inkyra's current and planned features.

It identifies:

- Features already documented in the current bot.
- Existing features that should be improved.
- New features planned for future development.
- Product priorities and their expected value for communities.

This catalog is a product reference. It does not replace the technical audit or the technical remediation roadmap.

### Feature status definitions

| Status                | Meaning                                                                   |
| --------------------- | ------------------------------------------------------------------------- |
| Existing (Documented) | Mentioned in the current project documentation.                           |
| To Improve            | Already documented but requiring improvements or additional capabilities. |
| To Develop            | Planned feature not documented as implemented.                            |
| To Verify             | Implementation or actual behavior still needs confirmation.               |

**Important:** "Existing (Documented)" does not guarantee that a feature has been fully implemented, tested or validated in production.

---

# 2. Core & Administration

The foundation of Inkyra. This pillar covers server configuration, bot administration and access management.

| Feature                            | Status                | Product Priority |
| ---------------------------------- | --------------------- | ---------------- |
| Server-specific configuration      | Existing (Documented) | High             |
| Command management                 | To Improve            | High             |
| Permission management              | To Develop            | High             |
| Module activation and deactivation | To Develop            | High             |
| Server configuration dashboard     | To Develop            | High             |
| Configuration persistence          | Existing (Documented) | High             |
| Bot health and status monitoring   | Existing (Documented) | Medium           |
| Administrative statistics          | Existing (Documented) | Medium           |
| Multi-server management            | To Develop            | High             |

### Evolution objectives

- Centralize server configuration.
- Provide granular permissions for administrative actions.
- Allow administrators to enable or disable individual modules.
- Make configuration easier through the web dashboard.
- Prepare the bot for managing multiple communities independently.

---

# 3. Moderation & Security

This pillar provides the tools required to maintain a safe and well-managed community.

| Feature                       | Status                | Product Priority |
| ----------------------------- | --------------------- | ---------------- |
| Anti-spam                     | Existing (Documented) | High             |
| Ban and timeout logging       | Existing (Documented) | High             |
| Moderation commands           | To Verify             | High             |
| Warning system                | To Develop            | High             |
| Automatic moderation rules    | To Improve            | High             |
| Configurable moderation logs  | To Improve            | High             |
| User reports                  | To Develop            | Medium           |
| Moderation history            | To Develop            | Medium           |
| Advanced anti-raid protection | To Develop            | Medium           |
| Moderation dashboard          | To Develop            | High             |

### Evolution objectives

- Provide a complete moderation workflow.
- Introduce configurable automatic moderation rules.
- Improve visibility into moderation actions.
- Give moderators access to a clear history of member activity.
- Make moderation tools configurable for different community sizes.

---

# 4. Community

This pillar focuses on member experience, engagement and community management.

| Feature                        | Status                | Product Priority |
| ------------------------------ | --------------------- | ---------------- |
| Ticket creation and closure    | Existing (Documented) | High             |
| Ticket participants            | Existing (Documented) | High             |
| Ticket transcripts             | Existing (Documented) | High             |
| Automatic roles                | Existing (Documented) | High             |
| Welcome messages               | To Develop            | High             |
| Goodbye messages               | To Develop            | Medium           |
| Configurable role messages     | Existing (Documented) | Medium           |
| Suggestions system             | To Develop            | Medium           |
| Custom announcements           | To Develop            | Medium           |
| Ticket configuration dashboard | To Develop            | High             |
| Community notifications        | To Develop            | Medium           |

### Evolution objectives

- Improve ticket customization and management.
- Offer configurable welcome and goodbye messages.
- Make role assignment more flexible.
- Introduce a structured suggestion workflow.
- Centralize community management through the dashboard.

---

# 5. Gaming

Gaming is Inkyra's main differentiator. This pillar should offer a deeper experience than a standard Discord utility bot.

## 5.1 Progression

| Feature                        | Status                | Product Priority |
| ------------------------------ | --------------------- | ---------------- |
| XP system                      | Existing (Documented) | High             |
| Level system                   | Existing (Documented) | High             |
| Prestige system                | Existing (Documented) | Medium           |
| Leaderboards                   | Existing (Documented) | High             |
| Configurable level-up channel  | Existing (Documented) | Medium           |
| Custom XP rewards              | To Improve            | High             |
| Configurable progression rules | To Improve            | High             |
| Seasonal rankings              | To Develop            | Medium           |

## 5.2 Virtual Economy

| Feature                 | Status                | Product Priority |
| ----------------------- | --------------------- | ---------------- |
| Wallet and bank         | Existing (Documented) | High             |
| Daily rewards           | Existing (Documented) | High             |
| Work commands           | Existing (Documented) | Medium           |
| Money transfers         | Existing (Documented) | Medium           |
| Shop                    | Existing (Documented) | High             |
| Inventory               | Existing (Documented) | High             |
| Economy balancing tools | To Improve            | High             |
| Custom currencies       | To Develop            | Medium           |
| Economy statistics      | To Develop            | Medium           |

## 5.3 Achievements

| Feature                    | Status                | Product Priority |
| -------------------------- | --------------------- | ---------------- |
| Achievement system         | Existing (Documented) | High             |
| 22 documented achievements | Existing (Documented) | Medium           |
| Achievement notifications  | To Verify             | Medium           |
| Custom achievements        | To Develop            | Medium           |
| Achievement leaderboards   | To Develop            | Low              |

## 5.4 Mini-games

| Feature               | Status                | Product Priority |
| --------------------- | --------------------- | ---------------- |
| Coinflip              | Existing (Documented) | Medium           |
| Dice                  | Existing (Documented) | Medium           |
| Slots                 | Existing (Documented) | Medium           |
| Blackjack             | Existing (Documented) | Medium           |
| Additional mini-games | To Develop            | Medium           |
| Gaming statistics     | To Develop            | Medium           |

## 5.5 Gaming Events

| Feature                       | Status     | Product Priority |
| ----------------------------- | ---------- | ---------------- |
| Community competitions        | To Develop | Medium           |
| Scheduled gaming events       | To Develop | Medium           |
| Event leaderboards            | To Develop | Medium           |
| Seasonal challenges           | To Develop | Medium           |
| Gaming achievements expansion | To Develop | Medium           |

### Evolution objectives

- Build a coherent progression ecosystem.
- Connect XP, achievements, economy and mini-games.
- Give communities tools to organize competitions and events.
- Introduce more customization for server administrators.
- Make gaming statistics useful and accessible.

---

# 6. Automation & Customization

This pillar gives administrators the flexibility to adapt Inkyra to their community.

| Feature                        | Status                | Product Priority |
| ------------------------------ | --------------------- | ---------------- |
| Per-server settings            | Existing (Documented) | High             |
| Configurable economy cooldowns | Existing (Documented) | Medium           |
| Configurable maximum bets      | Existing (Documented) | Medium           |
| Configurable level-up channel  | Existing (Documented) | Medium           |
| Custom commands                | To Develop            | High             |
| Automation rules               | To Develop            | High             |
| Custom message templates       | To Develop            | Medium           |
| Scheduled messages             | To Develop            | Medium           |
| Module configuration           | To Develop            | High             |
| Advanced event triggers        | To Develop            | Medium           |

### Evolution objectives

- Allow administrators to create custom commands.
- Provide reusable automation rules.
- Make messages and notifications customizable.
- Offer control over individual modules.
- Reduce repetitive administrative tasks.

---

# 7. Analytics

This pillar provides visibility into community activity and Inkyra's usage.

| Feature                       | Status                | Product Priority |
| ----------------------------- | --------------------- | ---------------- |
| Bot statistics command        | Existing (Documented) | Medium           |
| Health endpoint               | Existing (Documented) | Medium           |
| Readiness endpoint            | Existing (Documented) | Medium           |
| Operational metrics           | Existing (Documented) | Medium           |
| Member activity analytics     | To Develop            | Medium           |
| Server activity analytics     | To Develop            | High             |
| Moderation analytics          | To Develop            | Medium           |
| Gaming analytics              | To Develop            | High             |
| Historical data visualization | To Develop            | Medium           |
| Web analytics dashboard       | To Develop            | High             |

### Evolution objectives

- Provide useful insights into community activity.
- Track engagement and progression.
- Make gaming statistics accessible through visual dashboards.
- Help administrators understand how their community evolves.
- Offer a centralized view of Inkyra's activity and usage.

---

# 8. Dashboard & User Experience

The web dashboard is an essential part of Inkyra's long-term product experience.

It should transform complex bot configuration into an accessible and centralized interface.

| Feature                             | Status         | Product Priority |
| ----------------------------------- | -------------- | ---------------- |
| Web dashboard                       | In Development | High             |
| Discord OAuth2 authentication       | To Develop     | High             |
| Server selection                    | To Develop     | High             |
| Server configuration interface      | To Develop     | High             |
| Module management                   | To Develop     | High             |
| Moderation interface                | To Develop     | High             |
| Ticket management interface         | To Develop     | High             |
| Gaming configuration                | To Develop     | High             |
| Analytics interface                 | To Develop     | Medium           |
| Account and subscription management | To Develop     | Low              |

### Evolution objectives

- Provide a consistent experience between Discord and the web.
- Centralize server configuration.
- Make advanced features easier to use.
- Display relevant community and gaming statistics.
- Prepare the product for future premium services.

---

# 9. Product Priorities

The following priorities describe product value, not implementation order.

| Priority | Meaning                                                 |
| -------- | ------------------------------------------------------- |
| High     | Essential to Inkyra's identity or core usability.       |
| Medium   | Important for product completeness and differentiation. |
| Low      | Additional feature that can be introduced later.        |

The implementation sequence and dependencies are defined separately in `PRODUCT_ROADMAP.md`.

---

# 10. Scope & Maintenance

This catalog is intended to evolve with the project.

When a feature is implemented or modified:

1. Update its status.
2. Confirm that its behavior matches the intended product specification.
3. Document relevant configuration options.
4. Update related documentation when necessary.
5. Keep technical findings in the dedicated audit documents.

The catalog should remain a reliable reference for what Inkyra offers today and what it intends to offer in the future.

---

**Related documents**

- `PRODUCT_VISION.md`
- `PRODUCT_PILLARS.md`
- `PRODUCT_ROADMAP.md`
- `PRODUCT_PRINCIPLES.md`
- `ARCHITECTURE.md`
- `AUDIT.md`
- `AUDIT_ROADMAP.md`
