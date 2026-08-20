# Business Requirements Document

## Project: PulseBoard — Team Status Dashboard

**Project ID:** PRJ-101
**Prepared for:** Engineering Operations
**Date:** 2026-08-20
**Version:** 1.0

---

## 1. Purpose

Distributed teams currently share daily status updates across Slack threads,
email, and a shared spreadsheet that is manually updated once a day. Updates
get lost, go stale, and managers spend time chasing people for status instead
of reading it in one place. PulseBoard is a lightweight web application that
gives every team a single, always-current view of who is working on what,
what's blocked, and what shipped this week.

## 2. Business Objectives

- Reduce time managers spend collecting status updates by at least 70%.
- Provide a single source of truth for "what is everyone working on today."
- Surface blockers within the same day they're reported, not at the next
  standup.
- Support at least 20 teams and 300 users at launch without a redesign.

## 3. Scope

### In Scope
- Daily status entries per user (what I did, what I'm doing, blockers).
- Team dashboard view showing all members' current status at a glance.
- Blocker flagging with optional @mention of who can help.
- Basic weekly summary per team (auto-generated from daily entries).
- Email/Slack notification when a blocker is flagged.
- Admin ability to create teams and assign members.

### Out of Scope (for this release)
- Integrations with Jira, Asana, or other project trackers.
- Time tracking or effort estimation.
- Mobile native apps (responsive web only).
- Custom reporting/analytics beyond the weekly summary.

## 4. Stakeholders

| Role | Name/Group | Interest |
|---|---|---|
| Sponsor | VP of Engineering | Visibility into team velocity and blockers |
| Product Owner | Engineering Operations Lead | Defines feature priorities |
| End Users | Engineers, team leads | Daily status entry and consumption |
| Admins | Team leads / EMs | Team setup and membership management |

## 5. Functional Requirements

1. A user can log in with company SSO (no separate password).
2. A user can submit a daily status entry with three fields: yesterday,
   today, blockers.
3. A user can edit their own status entry for the current day only.
4. A user can flag a blocker and optionally tag a teammate for help.
5. A team dashboard shows every team member's latest status entry, sorted by
   most recently updated.
6. Blocked items are visually distinguished (e.g., highlighted) on the
   dashboard until marked resolved.
7. The system auto-generates a weekly summary per team every Monday morning,
   listing completed items and unresolved blockers from the prior week.
8. Flagging a blocker sends a notification (email or Slack, per user
   preference) to the tagged teammate.
9. An admin can create a team, add/remove members, and designate a team
   lead.
10. A user can view their own history of past status entries for the last
    30 days.

## 6. Non-Functional Requirements

- **Performance:** Dashboard must load within 2 seconds for a team of up to
  50 members.
- **Availability:** 99.5% uptime during business hours (Mon–Fri, 7am–7pm
  local team time).
- **Security:** All data encrypted in transit (TLS) and at rest. SSO via
  company identity provider; no locally stored passwords.
- **Scalability:** Must support 300 concurrent users at launch, with a clear
  path to 1,000 without architectural rework.
- **Auditability:** Status edits and blocker flags are logged with
  timestamp and user for at least 90 days.
- **Accessibility:** Web UI meets WCAG 2.1 AA for core workflows (status
  entry, dashboard view).

## 7. Assumptions

- Company SSO (SAML or OIDC) is available and can be integrated without a
  separate procurement cycle.
- Slack workspace access is available for notification integration; email
  is the fallback channel.
- Teams are relatively stable (membership doesn't change more than weekly).

## 8. Constraints

- Must launch within one quarter given current staffing.
- Must run on existing internal cloud infrastructure (no new vendor
  approval cycle for hosting).
- No budget allocated for a dedicated mobile app in this phase.

## 9. Success Criteria

- 80% of target users submit a daily status at least 4 days a week within
  the first month of launch.
- Manager-reported time spent collecting status drops by 70% or more,
  measured via a post-launch survey.
- Median time from a blocker being flagged to first response is under 4
  business hours.

## 10. Glossary

- **Status entry** — a user's daily update consisting of yesterday's work,
  today's plan, and any blockers.
- **Blocker** — an item preventing progress that a user flags for
  visibility or help.
- **Team dashboard** — the aggregated view of all members' latest status
  entries for a given team.
