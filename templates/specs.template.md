# App Specification — <App Name>

> **Audience:** the client. This document lists everything the app does, so
> the client can verify it against their own requirements sheet.
> **Status legend:** ✅ Done · 🟡 Partial / demo data · 📋 Planned
> **Version:** 0.1 · **Date:** <YYYY-MM-DD>

---

## 1. Overview

<One paragraph: what the app is for, who uses it, and the core value.>

## 2. Modules & Features

Copy one subsection per module. Delete rows that don't apply; add rows for
module-specific features. Every row must have a status.

### 2.1 <Module name — e.g. Customers>

| # | Feature | Status | Notes |
|---|---|---|---|
| 1 | List view with search | ✅ | Search by name / phone |
| 2 | Add new record (full form) | ✅ | Required vs optional fields per spec |
| 3 | Detail / preview page | ✅ | Back button + kebab menu (Edit / Delete) |
| 4 | Edit existing record | ✅ | Same form as create |
| 5 | Delete with confirmation | ✅ | |
| 6 | Field set: <field 1>, <field 2>, ... | ✅ | Optional fields marked |

### 2.2 <Module name>

| # | Feature | Status | Notes |
|---|---|---|---|
| 1 | ... | 📋 | |

## 3. Navigation & UX

| # | Behavior | Status | Notes |
|---|---|---|---|
| 1 | Bottom tab navigation: <tabs> | ✅ | |
| 2 | Standard flow: list → detail → form | ✅ | Same flow in every module |
| 3 | Forms open as full-screen modals | ✅ | Tab bar covered, no clash with Save |
| 4 | Pickers are real screens with back button | ✅ | |
| 5 | "Create new" offered when search finds nothing | ✅ | Opens the full create form |
| 6 | Dark theme | ✅ | <color direction> |

## 4. Data & Storage

| # | Item | Status | Notes |
|---|---|---|---|
| 1 | In-memory data (development) | ✅ | Seed data included |
| 2 | Persistent storage backend | 📋 | <e.g. Supabase / local SQLite — decide before release> |
| 3 | Data survives app restart | 📋 | Depends on backend choice |

## 5. Out of Scope (for now)

- <Thing explicitly not included, so expectations are aligned.>

## 6. Client Review Checklist

Please confirm each line — reply with corrections inline or on a call:

- [ ] Every module in §2 matches your requirements sheet (nothing missing, nothing extra)
- [ ] Field lists (required vs optional) are correct per module
- [ ] Navigation behavior in §3 feels right
- [ ] Status labels are accurate (✅ really means done)
- [ ] §4 storage decision is made or explicitly deferred
- [ ] §5 out-of-scope list is agreed

---

*Prepared by <name>. This document is the single source of truth for scope —
changes go through a new version of this file.*
