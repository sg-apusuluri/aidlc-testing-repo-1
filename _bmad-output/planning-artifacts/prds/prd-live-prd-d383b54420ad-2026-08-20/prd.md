---
title: PulseBoard — Team Status Dashboard
created: 2026-08-20
updated: 2026-08-20
status: final
---

# PRD: PulseBoard — Team Status Dashboard

## 0. Document Purpose

This PRD defines the product requirements for PulseBoard, a web-based team status dashboard for distributed engineering teams. It is written for the Engineering Operations team (product owner), engineering (implementation), UX (interface design), and downstream workflow owners (architecture, epic creation). The document is structured around a Glossary-anchored vocabulary, with features grouped and functional requirements (FRs) nested and globally numbered for stable cross-referencing. Assumptions are tagged inline and indexed in §9. This PRD builds on the Business Requirements Document (BRD v1.0, 2026-08-20) and translates business objectives into implementable product requirements.

## 1. Vision

PulseBoard replaces fragmented status-sharing practices—Slack threads, email chains, manually updated spreadsheets—with a single, always-current web application that shows every team member what their teammates are working on, what's blocked, and what shipped this week. Managers stop chasing updates and start reading them in one place. Engineers flag blockers the moment they hit them, and help arrives within hours instead of days. The weekly rhythm becomes visible: completed work surfaces automatically, unresolved blockers carry forward, and the team dashboard becomes the single source of truth for "what is everyone doing today."

PulseBoard is lightweight by design. It does not replace project trackers, estimate effort, or generate custom reports. It does one thing well: it makes daily status visible, current, and actionable for distributed teams who need to stay aligned without spending time in meetings or hunting for updates.

## 2. Target User

### 2.1 Jobs To Be Done

**Functional:**
- Share what I worked on yesterday, what I'm doing today, and what's blocking me—without writing an email or updating a spreadsheet.
- See at a glance what my teammates are working on and whether anyone is blocked.
- Flag a blocker and get help from the right person without waiting for the next standup.
- Review what my team accomplished this week and what's still stuck.

**Emotional:**
- Feel confident that my status is visible to people who need it, without repeating myself.
- Stop feeling like I'm working in a silo when the team is distributed across time zones.

**Social (for managers and team leads):**
- Demonstrate responsiveness by unblocking teammates quickly.
- Maintain visibility into team velocity and blockers without micromanaging or scheduling extra check-ins.

### 2.2 Non-Users (v1)

- Teams that need deep project-tracker integration (Jira, Asana) for status—PulseBoard does not sync with external tools in v1.
- Teams that need time tracking, effort estimation, or burndown charts—PulseBoard is status visibility, not project management.
- Mobile-first users who require a native app—v1 is responsive web only.

### 2.3 Key User Journeys

**UJ-1. Priya submits her daily status in under a minute.**

Priya, a backend engineer on a distributed team, starts her workday. She's already authenticated via company SSO from a previous session. She opens PulseBoard in her browser, sees a simple form with three fields: "Yesterday," "Today," and "Blockers." She types a one-line summary in each field—yesterday she finished the API endpoint for user preferences, today she's writing tests, no blockers. She clicks "Submit." The dashboard refreshes and shows her entry at the top of her team's view, timestamped "just now." She closes the tab and starts coding. Total time: 45 seconds.

**Edge case:** If Priya already submitted a status earlier today and returns to submit again, the form pre-fills with her current entry and shows an "Update" button instead of "Submit."

**UJ-2. Jamal flags a blocker and tags the person who can help.**

Jamal, a frontend engineer, hits a blocker mid-morning: the staging environment is down and he can't test his feature. He opens PulseBoard, clicks "Edit" on his status entry, types "Staging env down—can't deploy" in the Blockers field, and types `@Keisha` (the DevOps lead) to tag her for help. He clicks "Save." Within seconds, Keisha receives a Slack notification: "Jamal flagged a blocker and tagged you: Staging env down—can't deploy." She clicks the link in the notification, lands on the team dashboard, sees Jamal's status entry highlighted in red with the blocker text, and replies in Slack that she's on it. Jamal's blocker is unblocked within two hours.

**Edge case:** If Keisha has set her notification preference to email instead of Slack, she receives an email with the same content and a link to the dashboard.

**UJ-3. Aisha reviews her team's weekly summary on Monday morning.**

Aisha, an engineering manager, opens PulseBoard on Monday at 9am. The dashboard shows a banner at the top: "Weekly Summary for Team Backend (Aug 13–19)." She clicks it and sees an auto-generated summary: a bulleted list of completed items extracted from "Yesterday" fields across the week, and a separate section listing unresolved blockers that were flagged but not marked resolved by end-of-week. She scans the list, sees that two blockers are still open, and makes a note to follow up in the team's async standup channel. Total time: three minutes. She no longer spends 30 minutes on Friday afternoon manually compiling a status report.

**UJ-4. Marcus, a team lead, sets up a new team in PulseBoard.**

Marcus is designated as an admin. He logs into PulseBoard, navigates to "Admin > Teams," and clicks "Create Team." He enters the team name ("Mobile Apps"), adds five engineers by searching for their names in the company directory (auto-populated from SSO), and designates himself as the team lead. He clicks "Save." The new team dashboard is created, and all five members receive an email notification that they've been added to the Mobile Apps team in PulseBoard. They can now submit status entries and view the team dashboard.


## 3. Glossary

- **Status Entry** — A user's daily update consisting of three fields: "Yesterday" (work completed), "Today" (work planned), and "Blockers" (items preventing progress). Each user may have at most one Status Entry per calendar day. Status Entries are timestamped and attributed to a User.
- **Blocker** — An item preventing progress that a User flags for visibility or help. Blockers are a field within a Status Entry. A Blocker may optionally reference another User (via @mention) who can help resolve it. Blockers have a lifecycle: flagged → resolved (or carried forward to the next week if unresolved).
- **Team Dashboard** — The aggregated view of all Team Members' latest Status Entries for a given Team. Sorted by most recently updated. Blockers are visually distinguished (e.g., highlighted).
- **Team** — A named group of Users. Each Team has one or more Team Members and may have a designated Team Lead. Teams are created and managed by Admins.
- **User** — An authenticated individual with access to PulseBoard via company SSO. Users belong to one or more Teams. Users submit Status Entries, flag Blockers, and view Team Dashboards.
- **Admin** — A User with elevated privileges to create Teams, add/remove Team Members, and designate Team Leads. Admins are typically engineering managers or team leads.
- **Team Lead** — A User designated as the lead for a specific Team. Team Leads have the same permissions as regular Team Members in v1. [ASSUMPTION: Team Lead role is informational only in v1; elevated permissions (e.g., marking blockers resolved on behalf of others) are deferred to v2.]
- **Weekly Summary** — An auto-generated report per Team, created every Monday morning, listing completed items (extracted from "Yesterday" fields) and unresolved Blockers from the prior calendar week (Monday–Sunday).
- **Notification** — A message sent to a User via email or Slack when they are tagged in a Blocker. Users set their notification preference (email or Slack) in their profile.

## 4. Features

### 4.1 Authentication and User Identity

**Description:** Users authenticate via company SSO (SAML or OIDC). No local passwords are stored. On successful authentication, the system creates or retrieves the User's profile, which includes their name, email, and team memberships. User identity is the foundation for all other features—Status Entries are attributed to Users, Blockers tag Users, and Team Dashboards aggregate Users' entries. Realizes UJ-1, UJ-2, UJ-3, UJ-4.

[ASSUMPTION: Company SSO is already configured and available for integration without a separate procurement cycle. SAML 2.0 or OIDC is supported by the identity provider.]

**Functional Requirements:**

#### FR-1: SSO Authentication

A User can authenticate to PulseBoard using company SSO (SAML or OIDC). No local username or password is required.

**Consequences:**
- On successful SSO authentication, the system creates a session for the User and redirects them to the Team Dashboard for their primary Team.
- If the User does not yet exist in PulseBoard, the system creates a User record with name and email from the SSO assertion.
- If SSO authentication fails, the system displays an error message and does not grant access.

**Out of Scope:**
- Local password authentication.
- Multi-factor authentication (MFA) beyond what the SSO provider enforces.

#### FR-2: Session Management

The system maintains an authenticated session for a User for up to 8 hours of inactivity. After 8 hours, the User must re-authenticate via SSO.

**Consequences:**
- If a User returns to PulseBoard within 8 hours of their last activity, they remain authenticated and do not see a login prompt.
- If a User's session expires, the system redirects them to the SSO login page on their next request.

### 4.2 Daily Status Entry

**Description:** Users submit a daily Status Entry with three fields: "Yesterday," "Today," and "Blockers." Each User may submit or update one Status Entry per calendar day. The entry is timestamped and appears on the Team Dashboard immediately. Editing is allowed only for the current day's entry. Realizes UJ-1, UJ-2.

**Functional Requirements:**

#### FR-3: Submit Daily Status

A User can submit a Status Entry for the current calendar day with three text fields: "Yesterday," "Today," and "Blockers."

**Consequences:**
- The system timestamps the Status Entry with the current date and time and attributes it to the User.
- The Status Entry appears on the Team Dashboard for all Teams the User belongs to, sorted by most recently updated.
- If the User has already submitted a Status Entry for the current day, the system replaces the existing entry with the new one (update, not duplicate).

**Out of Scope:**
- Submitting Status Entries for past or future dates.
- Rich text formatting (bold, italics, links) in Status Entry fields—plain text only in v1.

#### FR-4: Edit Current Day's Status

A User can edit their own Status Entry for the current calendar day only. Past days' entries are read-only.

**Consequences:**
- When a User edits their Status Entry, the system updates the timestamp to reflect the edit time.
- The updated entry appears at the top of the Team Dashboard (most recently updated).
- If a User attempts to edit a Status Entry from a previous day, the system displays a read-only view with a message: "You can only edit today's status."

#### FR-5: Pre-fill Status Entry Form on Update

When a User who has already submitted a Status Entry for the current day opens the Status Entry form, the system pre-fills the form with their current entry and changes the submit button label to "Update."

**Consequences:**
- The User sees their existing "Yesterday," "Today," and "Blockers" text in the form fields.
- Clicking "Update" saves the changes and updates the timestamp.

### 4.3 Blocker Flagging and Tagging

**Description:** Users flag Blockers within their Status Entry and optionally tag a teammate (via @mention) who can help. Flagging a Blocker sends a notification (email or Slack, per the tagged User's preference) to the tagged teammate. Blockers are visually distinguished on the Team Dashboard until marked resolved. Realizes UJ-2.

**Functional Requirements:**

#### FR-6: Flag a Blocker

A User can enter text in the "Blockers" field of their Status Entry to flag one or more Blockers.

**Consequences:**
- If the "Blockers" field is non-empty, the system marks the Status Entry as containing a Blocker.
- The Status Entry is visually distinguished on the Team Dashboard (e.g., highlighted in red or with a "Blocked" badge).

**Out of Scope:**
- Structured Blocker objects with separate title, description, severity fields—Blockers are free-text within the Status Entry in v1.

#### FR-7: Tag a Teammate in a Blocker

A User can tag another User in the "Blockers" field by typing `@username` (where username matches the User's name or email prefix from SSO).

**Consequences:**
- The system parses the "Blockers" field for `@username` patterns and resolves them to User records.
- If a valid User is tagged, the system sends a notification to that User (email or Slack, per their preference) with the Blocker text and a link to the Team Dashboard.
- If the tagged username does not match any User, the system displays a warning: "User @username not found" but still saves the Status Entry.

[ASSUMPTION: @mention syntax uses the User's first name or email prefix (e.g., `@keisha` or `@keisha.jones`). Autocomplete is deferred to v2.]

#### FR-8: Send Notification on Blocker Tag

When a User tags another User in a Blocker, the system sends a notification to the tagged User within 60 seconds.

**Consequences:**
- If the tagged User's notification preference is "Slack," the system sends a Slack direct message with the format: "[User] flagged a blocker and tagged you: [Blocker text]. View: [link to Team Dashboard]."
- If the tagged User's notification preference is "Email," the system sends an email with the same content.
- If the Slack API is unavailable, the system falls back to email and logs the failure.

**Out of Scope:**
- In-app notifications (browser push, in-app inbox)—v1 uses email and Slack only.

#### FR-9: Mark Blocker Resolved

A User can mark their own Blocker resolved by editing their Status Entry and clearing the "Blockers" field (or replacing it with non-blocker text).

**Consequences:**
- When the "Blockers" field is cleared or no longer contains blocker-indicating text, the system removes the visual distinction (highlight/badge) from the Status Entry on the Team Dashboard.
- The Blocker is considered resolved and does not appear in the Weekly Summary's "Unresolved Blockers" section.

[ASSUMPTION: Blockers are implicitly resolved when the User clears the field. Explicit "Mark Resolved" button is deferred to v2.]


### 4.4 Team Dashboard

**Description:** The Team Dashboard is the primary interface for viewing team status. It displays every Team Member's latest Status Entry, sorted by most recently updated. Blockers are visually distinguished. The dashboard auto-refreshes or provides a manual refresh option. Realizes UJ-1, UJ-2, UJ-3.

**Functional Requirements:**

#### FR-10: Display Team Members' Latest Status

The Team Dashboard displays the latest Status Entry for every User who is a member of the Team, sorted by most recently updated (newest first).

**Consequences:**
- Each Status Entry shows the User's name, timestamp, and the three fields: "Yesterday," "Today," "Blockers."
- If a User has not submitted a Status Entry for the current day, their most recent entry (from a previous day) is displayed with a visual indicator (e.g., "Last updated: 2 days ago").
- If a User has never submitted a Status Entry, their name appears with a placeholder: "No status yet."

#### FR-11: Visual Distinction for Blockers

Status Entries containing non-empty "Blockers" fields are visually distinguished on the Team Dashboard.

**Consequences:**
- The system applies a visual treatment (e.g., red highlight, "Blocked" badge, or border) to Status Entries with Blockers.
- The visual distinction persists until the User clears the "Blockers" field.

#### FR-12: Dashboard Performance

The Team Dashboard loads within 2 seconds for a Team of up to 50 members, measured from request to fully rendered page.

**Consequences:**
- The system optimizes queries and caching to meet the 2-second target.
- If the dashboard load time exceeds 2 seconds, the system logs a performance warning for monitoring.

**Out of Scope:**
- Real-time auto-refresh (WebSocket, Server-Sent Events)—v1 uses manual refresh or periodic polling. [NOTE FOR PM: Real-time updates are a common request; consider for v2 if user feedback indicates high value.]

### 4.5 Weekly Summary

**Description:** Every Monday morning, the system auto-generates a Weekly Summary for each Team, listing completed items (extracted from "Yesterday" fields) and unresolved Blockers from the prior calendar week (Monday–Sunday). The summary is accessible from the Team Dashboard. Realizes UJ-3.

**Functional Requirements:**

#### FR-13: Auto-Generate Weekly Summary

Every Monday at 6:00 AM (system time), the system generates a Weekly Summary for each Team covering the prior calendar week (Monday–Sunday).

**Consequences:**
- The Weekly Summary includes two sections:
  1. **Completed Items**: Bulleted list of unique items extracted from all "Yesterday" fields submitted by Team Members during the week.
  2. **Unresolved Blockers**: Bulleted list of Blockers that were flagged during the week and not cleared by end-of-week (Sunday 11:59 PM).
- The summary is stored and accessible via a "Weekly Summary" link or banner on the Team Dashboard.
- If no Status Entries were submitted during the week, the summary displays: "No status entries this week."

[ASSUMPTION: Extraction logic uses simple heuristics (e.g., sentence splitting, deduplication) to identify completed items. Natural language processing for semantic grouping is deferred to v2.]

#### FR-14: Access Weekly Summary

A User can view the current week's Weekly Summary and summaries from the prior 4 weeks (5 weeks total) from the Team Dashboard.

**Consequences:**
- The Team Dashboard displays a "Weekly Summaries" section with links to the current week and the prior 4 weeks.
- Clicking a link opens the summary in a modal or separate page.
- Summaries older than 5 weeks are archived and not accessible via the UI in v1.

**Out of Scope:**
- Custom date ranges for summaries.
- Export to PDF, email distribution of summaries—v1 is view-only.

### 4.6 User Profile and Notification Preferences

**Description:** Users set their notification preference (email or Slack) in their profile. This preference determines how they receive notifications when tagged in a Blocker. Realizes UJ-2.

**Functional Requirements:**

#### FR-15: Set Notification Preference

A User can set their notification preference to "Email" or "Slack" in their profile settings.

**Consequences:**
- The system defaults new Users to "Email" if no preference is set.
- When a User is tagged in a Blocker, the system sends the notification via the User's selected channel.
- If the User changes their preference, the new preference applies to all future notifications immediately.

#### FR-16: View Notification Preference

A User can view their current notification preference in their profile settings.

**Consequences:**
- The profile settings page displays the current preference ("Email" or "Slack") and allows the User to change it.

**Out of Scope:**
- Notification frequency settings (e.g., digest mode, do-not-disturb hours)—v1 sends notifications immediately on Blocker tag.

### 4.7 Status History

**Description:** Users can view their own history of past Status Entries for the last 30 days. This supports personal reflection and provides a record of recent work. Realizes the JTBD "review what I've been working on."

**Functional Requirements:**

#### FR-17: View Personal Status History

A User can view a chronological list of their own Status Entries for the last 30 calendar days.

**Consequences:**
- The history view displays each Status Entry with its date, timestamp, and the three fields: "Yesterday," "Today," "Blockers."
- Entries are sorted by date, newest first.
- Entries older than 30 days are not displayed in the UI (but may be retained in the database per auditability requirements).

**Out of Scope:**
- Viewing other Users' status history—v1 is personal history only.
- Searching or filtering status history.

### 4.8 Team Administration

**Description:** Admins create Teams, add/remove Team Members, and designate Team Leads. Team administration is the foundation for organizing Users and scoping Team Dashboards. Realizes UJ-4.

**Functional Requirements:**

#### FR-18: Create a Team

An Admin can create a new Team by providing a Team name.

**Consequences:**
- The system creates a Team record and an empty Team Dashboard.
- The Admin who created the Team is automatically added as a Team Member.
- The Team appears in the Admin's list of Teams.

#### FR-19: Add Team Members

An Admin can add Users to a Team by searching for them by name or email.

**Consequences:**
- The system adds the selected Users to the Team's membership list.
- Added Users receive an email notification: "You have been added to [Team Name] in PulseBoard."
- Added Users can now submit Status Entries visible on the Team Dashboard and view the Team Dashboard.

[ASSUMPTION: User search is powered by the SSO directory (name and email). Users who have not yet logged into PulseBoard can be added; their User record is created on first login.]

#### FR-20: Remove Team Members

An Admin can remove a User from a Team.

**Consequences:**
- The system removes the User from the Team's membership list.
- The removed User's past Status Entries remain visible on the Team Dashboard (historical record) but are marked "Former member."
- The removed User can no longer submit new Status Entries for that Team or view the Team Dashboard (unless they belong to the Team via another membership path).

[ASSUMPTION: Users can belong to multiple Teams. Removing a User from one Team does not affect their membership in other Teams.]

#### FR-21: Designate Team Lead

An Admin can designate one User in a Team as the Team Lead.

**Consequences:**
- The system marks the User as Team Lead in the Team's metadata.
- The Team Lead's name is displayed with a "Team Lead" badge on the Team Dashboard.
- In v1, the Team Lead role is informational only and does not grant additional permissions.

**Out of Scope:**
- Team Lead permissions (e.g., marking others' Blockers resolved, editing team settings)—deferred to v2.

#### FR-22: Admin Role Assignment

The system designates specific Users as Admins based on a configuration file or database flag set during initial deployment.

**Consequences:**
- Admins see an "Admin" menu in the navigation with options to create Teams, manage Team Members, and designate Team Leads.
- Non-Admin Users do not see the Admin menu.

[ASSUMPTION: Admin role assignment is manual during initial deployment. Self-service Admin role requests are out of scope for v1.]


## 5. Non-Goals (Explicit)

- **Project tracker integration.** PulseBoard does not sync with Jira, Asana, Linear, or other project management tools in v1. Status Entries are manually entered, not auto-populated from external systems.
- **Time tracking and effort estimation.** PulseBoard does not track hours worked, estimate story points, or generate burndown charts. It is a status visibility tool, not a project management or time-tracking system.
- **Mobile native apps.** v1 is a responsive web application only. Native iOS and Android apps are out of scope.
- **Custom reporting and analytics.** Beyond the auto-generated Weekly Summary, PulseBoard does not provide custom reports, dashboards, or analytics (e.g., velocity trends, blocker frequency analysis) in v1.
- **Rich text and attachments.** Status Entry fields are plain text only. Markdown, rich text formatting, file attachments, and inline images are out of scope for v1.
- **Real-time collaboration features.** PulseBoard does not support comments, threads, reactions, or chat within the application. Communication about Blockers happens via Slack or email notifications, not in-app.
- **Granular permissions and roles.** v1 has two roles: Admin and User. Team Leads are informational only. Fine-grained permissions (e.g., read-only members, Team Lead moderation powers) are deferred to v2.

## 6. MVP Scope

### 6.1 In Scope

- SSO authentication (SAML or OIDC).
- Daily Status Entry submission and editing (current day only).
- Blocker flagging with @mention tagging.
- Email and Slack notifications for Blocker tags.
- Team Dashboard displaying latest Status Entries, sorted by most recently updated.
- Visual distinction for Blockers on the dashboard.
- Auto-generated Weekly Summary (completed items + unresolved Blockers).
- Personal Status History (last 30 days).
- Team administration (create Teams, add/remove members, designate Team Lead).
- User profile with notification preference setting.
- Responsive web UI (desktop and tablet; mobile-friendly but not native).

### 6.2 Out of Scope for MVP

- **Project tracker integrations** — deferred to v2 pending user feedback on manual entry friction.
- **Real-time dashboard updates** — v1 uses manual refresh or periodic polling; WebSocket-based live updates deferred to v2.
- **Rich text formatting** — plain text only in v1; Markdown support deferred to v2 if users request it.
- **Blocker resolution workflow** — explicit "Mark Resolved" button and resolution comments deferred to v2; v1 uses implicit resolution (clear the Blockers field).
- **Advanced search and filtering** — search across Status Entries, filter by date range, or search for specific Blockers deferred to v2.
- **Custom Weekly Summary date ranges** — v1 generates summaries for fixed calendar weeks (Monday–Sunday); custom ranges deferred to v2.
- **Team Lead elevated permissions** — v1 Team Lead role is informational only; moderation and management powers deferred to v2.
- **Audit log UI** — audit logs are captured in the database per NFR-6 but not exposed in the UI in v1; admin audit view deferred to v2.
- **Mobile native apps** — responsive web is sufficient for v1; native apps contingent on adoption and budget in future phases.

[NOTE FOR PM: If user feedback in the first month indicates high friction with manual Status Entry (e.g., "I'm already updating Jira, why do I have to update PulseBoard too?"), prioritize project tracker integration for v2. If feedback is positive on manual entry, defer integration further.]

## 7. Success Metrics

**Primary**

- **SM-1: Daily Status Entry Adoption** — 80% of target Users (300 at launch) submit a Status Entry at least 4 days per week within the first month of launch. Validates FR-3, FR-4.
  - *Measurement:* Count of unique Users who submitted at least one Status Entry per day, aggregated weekly. Target: ≥240 Users (80% of 300) submit ≥4 entries per week.

- **SM-2: Manager Time Savings** — Manager-reported time spent collecting status updates drops by 70% or more, measured via post-launch survey (4 weeks after launch). Validates the Vision and Business Objective #1.
  - *Measurement:* Survey question: "Compared to before PulseBoard, how much time do you spend per week collecting status updates from your team?" Pre-launch baseline (from BRD context): ~2 hours/week. Target: ≤0.6 hours/week (70% reduction).

**Secondary**

- **SM-3: Blocker Response Time** — Median time from a Blocker being flagged to first response (measured as time to Blocker resolution or time to first Slack/email reply from tagged User) is under 4 business hours. Validates FR-7, FR-8, Business Objective #3.
  - *Measurement:* Timestamp delta between Blocker flag (Status Entry save with non-empty Blockers field) and Blocker resolution (Blockers field cleared) or first reply in Slack/email thread. Target: median ≤4 hours during business hours (Mon–Fri, 7am–7pm local team time).

- **SM-4: Weekly Summary Usage** — 60% of Team Leads and Managers view the Weekly Summary at least once per week within the first month. Validates FR-13, FR-14.
  - *Measurement:* Count of unique Users with Admin or Team Lead role who accessed the Weekly Summary view at least once per week. Target: ≥12 of 20 Team Leads/Managers (60%).

**Counter-metrics (do not optimize)**

- **SM-C1: Status Entry Length** — Average character count per Status Entry field should not exceed 500 characters. Counterbalances SM-1 (adoption). If entries become essays, the tool is being misused as a project tracker or journal, not a lightweight status update. Monitor and surface guidance if average exceeds 500 characters.

- **SM-C2: Notification Fatigue** — Users should not receive more than 5 Blocker tag notifications per day on average. Counterbalances SM-3 (blocker response). If notification volume is high, it indicates over-tagging or misuse of the Blocker field. Monitor and surface best practices if average exceeds 5/day.

## 8. Cross-Cutting Non-Functional Requirements

### 8.1 Performance

- **NFR-1: Dashboard Load Time** — The Team Dashboard must load within 2 seconds for a Team of up to 50 members, measured from HTTP request to fully rendered page (90th percentile). Validates FR-12 and Business Objective #4 (scalability).
- **NFR-2: Status Entry Submission Latency** — Submitting or updating a Status Entry must complete within 1 second (90th percentile) from form submission to confirmation message displayed.
- **NFR-3: Notification Delivery Latency** — Blocker tag notifications (email or Slack) must be sent within 60 seconds of the Status Entry being saved. Validates FR-8.

### 8.2 Availability and Reliability

- **NFR-4: Uptime** — The system must maintain 99.5% uptime during business hours (Mon–Fri, 7am–7pm local team time, across all supported time zones). Downtime outside business hours is acceptable for maintenance windows.
  - *Measurement:* Uptime calculated as (total business hours - downtime) / total business hours. Target: ≥99.5% per calendar month.
- **NFR-5: Graceful Degradation** — If the Slack API is unavailable, the system must fall back to email notifications and log the failure. Users must still be able to submit Status Entries and view the Team Dashboard even if notifications fail.

### 8.3 Security

- **NFR-6: Data Encryption** — All data must be encrypted in transit (TLS 1.2 or higher) and at rest (AES-256 or equivalent). No plaintext storage of Status Entries, User data, or session tokens.
- **NFR-7: Authentication** — The system must authenticate Users via company SSO (SAML 2.0 or OIDC). No local passwords are stored. Session tokens must expire after 8 hours of inactivity.
- **NFR-8: Authorization** — Users can only view Team Dashboards for Teams they belong to. Users can only edit their own Status Entries. Admins can manage all Teams. The system must enforce these access controls at the API and UI layers.

### 8.4 Auditability

- **NFR-9: Audit Logging** — The system must log all Status Entry submissions, edits, and deletions with timestamp, User ID, and Team ID. Blocker flags and resolutions must also be logged. Logs must be retained for at least 90 days. Validates Business Objective #4 (auditability) and supports compliance review.
  - *Logged events:* Status Entry created, Status Entry updated, Blocker flagged, Blocker resolved, Team created, Team Member added, Team Member removed, Team Lead designated.

### 8.5 Scalability

- **NFR-10: Concurrent Users** — The system must support 300 concurrent Users at launch without performance degradation (dashboard load time, Status Entry submission latency within targets). Architecture must provide a clear path to 1,000 concurrent Users without a redesign. Validates Business Objective #4.
- **NFR-11: Team Size** — The system must support Teams of up to 50 members without performance degradation. Larger Teams (50–100 members) are acceptable if performance targets are met, but not required for v1.

### 8.6 Accessibility

- **NFR-12: WCAG 2.1 AA Compliance** — The web UI must meet WCAG 2.1 Level AA standards for core workflows: SSO login, Status Entry submission, Team Dashboard viewing, and Weekly Summary viewing. Validates the BRD's accessibility requirement.
  - *Core workflows:* Authentication, Status Entry form, Team Dashboard, Weekly Summary view, User profile settings.
  - *Out of scope for AA compliance in v1:* Admin workflows (Team creation, member management) — these are lower-frequency and used by a smaller audience; target AA compliance for admin workflows in v2.

### 8.7 Observability

- **NFR-13: Monitoring and Alerting** — The system must emit metrics for dashboard load time, Status Entry submission latency, notification delivery success rate, and uptime. Alerts must fire if any metric exceeds its target threshold (e.g., dashboard load time >2 seconds for >10% of requests over a 5-minute window).
- **NFR-14: Error Logging** — The system must log all application errors (5xx responses, unhandled exceptions, notification delivery failures) with sufficient context for debugging (User ID, Team ID, request ID, stack trace).

## 9. Constraints and Guardrails

### 9.1 Timeline

- **Constraint:** Must launch within one quarter (13 weeks) given current staffing. This constrains scope to the MVP features listed in §6.1. Any feature not listed in §6.1 is deferred to v2 or later.

### 9.2 Infrastructure

- **Constraint:** Must run on existing internal cloud infrastructure (AWS, GCP, or Azure, depending on company standard). No new vendor approval cycle for hosting. This rules out SaaS solutions that require separate procurement.

### 9.3 Budget

- **Constraint:** No budget allocated for a dedicated mobile app in this phase. v1 is responsive web only. Native mobile apps are contingent on adoption metrics and budget approval in a future phase.

### 9.4 Integration Dependencies

- **Assumption/Constraint:** Company SSO (SAML or OIDC) is available and can be integrated without a separate procurement cycle. If SSO integration is blocked, launch is at risk.
- **Assumption/Constraint:** Slack workspace access is available for notification integration. Email is the fallback channel if Slack integration is delayed or unavailable.


## 10. Open Questions

1. **SSO Provider Specifics** — Which SSO protocol (SAML 2.0 or OIDC) does the company identity provider support? Is there existing documentation or a reference integration we can use?
   - *Owner:* Engineering Operations Lead
   - *Revisit:* Before architecture phase (week 1 of project).

2. **Slack Workspace Permissions** — What level of Slack API access is available? Can we send direct messages via a bot, or do we need to request additional permissions?
   - *Owner:* DevOps / IT
   - *Revisit:* Before implementation of FR-8 (notification delivery).

3. **Admin Role Bootstrapping** — How will the initial set of Admins be designated? Manual database insert, configuration file, or self-service request workflow?
   - *Owner:* Engineering Operations Lead
   - *Revisit:* Before deployment (week 10 of project).

4. **Time Zone Handling** — Should timestamps on Status Entries and Weekly Summaries display in the User's local time zone, or in a single system time zone (e.g., UTC, company HQ time)?
   - *Owner:* Product Owner (Engineering Operations Lead)
   - *Revisit:* Before UX design phase (week 2 of project).
   - *Impact:* Affects FR-3, FR-13, and dashboard display logic.

5. **Weekly Summary Generation Time** — The BRD specifies "Monday morning." Should this be 6:00 AM in a specific time zone, or staggered per team's primary time zone?
   - *Owner:* Product Owner
   - *Revisit:* Before implementation of FR-13.
   - *Impact:* If teams are globally distributed, a single generation time may result in summaries appearing mid-day or evening for some teams.

6. **Blocker Resolution Semantics** — Should clearing the Blockers field immediately mark the Blocker resolved, or should there be a grace period (e.g., Blocker persists on dashboard for 1 hour after clearing to allow for accidental edits)?
   - *Owner:* Product Owner
   - *Revisit:* During UX design (week 2) or after initial user testing.
   - *Impact:* Affects FR-9 and Weekly Summary logic (FR-13).

7. **Team Membership Overlap** — Can a User belong to multiple Teams? If yes, does their Status Entry appear on all Team Dashboards, or do they submit separate entries per Team?
   - *Owner:* Product Owner
   - *Revisit:* Before architecture phase (week 1).
   - *Impact:* Affects FR-3, FR-10, and data model design.
   - *Current assumption:* Users can belong to multiple Teams, and their Status Entry appears on all Team Dashboards (single entry, multiple views). If this assumption is incorrect, FR-3 and FR-10 need revision.

## 11. Assumptions Index

- **§4.1 (FR-1):** Company SSO is already configured and available for integration without a separate procurement cycle. SAML 2.0 or OIDC is supported by the identity provider.
- **§4.2 (FR-3):** If a User submits a Status Entry when one already exists for the current day, the system replaces (updates) the existing entry rather than creating a duplicate.
- **§4.3 (FR-7):** @mention syntax uses the User's first name or email prefix (e.g., `@keisha` or `@keisha.jones`). Autocomplete is deferred to v2.
- **§4.3 (FR-9):** Blockers are implicitly resolved when the User clears the Blockers field. Explicit "Mark Resolved" button is deferred to v2.
- **§4.5 (FR-13):** Extraction logic for completed items in the Weekly Summary uses simple heuristics (e.g., sentence splitting, deduplication). Natural language processing for semantic grouping is deferred to v2.
- **§4.8 (FR-19):** User search for adding Team Members is powered by the SSO directory (name and email). Users who have not yet logged into PulseBoard can be added; their User record is created on first login.
- **§4.8 (FR-20):** Users can belong to multiple Teams. Removing a User from one Team does not affect their membership in other Teams.
- **§4.8 (FR-22):** Admin role assignment is manual during initial deployment. Self-service Admin role requests are out of scope for v1.
- **§3 Glossary (Team Lead):** Team Lead role is informational only in v1; elevated permissions (e.g., marking blockers resolved on behalf of others) are deferred to v2.
- **§9.4 (Constraints):** Slack workspace access is available for notification integration; email is the fallback channel.
- **§10 (Open Question 7):** Users can belong to multiple Teams, and their Status Entry appears on all Team Dashboards (single entry, multiple views). If this assumption is incorrect, FR-3 and FR-10 need revision.

---

## Appendix: Stakeholder Map

| Role | Name/Group | Interest | Engagement |
|---|---|---|---|
| Sponsor | VP of Engineering | Visibility into team velocity and blockers; ROI on manager time savings | Quarterly review; sign-off on launch |
| Product Owner | Engineering Operations Lead | Defines feature priorities; owns success metrics | Weekly check-ins; final approval on scope changes |
| End Users | Engineers, team leads (300 at launch) | Daily status entry and consumption; low friction, high value | Beta testing (weeks 8–10); feedback surveys post-launch |
| Admins | Team leads / EMs (~20 at launch) | Team setup and membership management | Training session (week 11); ongoing support channel |
| Engineering | Internal dev team | Implementation, architecture, deployment | Daily standups; sprint planning |
| UX | Internal UX designer (if available) | Interface design, accessibility compliance | Design review (week 2); usability testing (week 9) |
| IT / DevOps | Internal IT team | SSO integration, Slack API access, infrastructure | Integration kickoff (week 1); deployment support (week 12) |

---

## Appendix: Glossary Cross-Reference

This section maps Glossary terms to the FRs and sections where they are defined or constrained:

- **Status Entry** — Defined in §3. Used in FR-3, FR-4, FR-5, FR-10, FR-13, FR-17.
- **Blocker** — Defined in §3. Used in FR-6, FR-7, FR-8, FR-9, FR-11, FR-13.
- **Team Dashboard** — Defined in §3. Used in FR-10, FR-11, FR-12, FR-14, UJ-1, UJ-2, UJ-3.
- **Team** — Defined in §3. Used in FR-18, FR-19, FR-20, FR-21, FR-13, FR-14.
- **User** — Defined in §3. Used throughout (FR-1 through FR-22).
- **Admin** — Defined in §3. Used in FR-18, FR-19, FR-20, FR-21, FR-22.
- **Team Lead** — Defined in §3. Used in FR-21, SM-4.
- **Weekly Summary** — Defined in §3. Used in FR-13, FR-14, UJ-3.
- **Notification** — Defined in §3. Used in FR-8, FR-15, FR-16.

---

*End of PRD.*
