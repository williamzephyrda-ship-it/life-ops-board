# Life-Ops Board

A calm, friction-aware, single-file HTML/JS Kanban and execution-drawer board designed to eliminate executive-function upkeep. Safe to host directly on a **public GitHub Pages** repository because zero personal data or secrets ever exist in the source code.

## Key Features

- **Friction & Status Lanes**: Organizes actionable tasks strictly by startup resistance (`Quick Win`, `Medium Discomfort`, `Scary / High Dread`) and separates blocked or intentionally deferred work into `Parked / Waiting` (legacy `bandwidth` tasks auto-migrate seamlessly).
- **Unified `When` Pill Bar + Automatic Time Rollover**: Replaces redundant urgency/timeframe controls with one clean, active-only **When** pill bar (`All`, `Overdue`, `Today`, `This Week`, `Next Week`, `Later` — showing only active buckets with counts). Both exact ISO `dueDate` (`YYYY-MM-DD`) and relative buckets (`Today`, `This Week`, `Next Week`) automatically roll forward as days pass (`Next Week → This Week → Overdue`), while `scheduleNote` displays trigger conditions or windows on cards (such as `"Once apostille arrives"` in **Parked / Waiting**) without cluttering the filter bar.
- **Optional `⚑ Critical / Hard Deadline` Flag**: Completely independent of *When*—lets you spotlight high-stakes deadlines you cannot afford to miss (even if weeks away), with a 1-click header filter toggle and **Critical First** sort option.
- **Uncluttered Cards + Rich Execution Drawers**: Cards stay quiet until clicked open, revealing context summaries, 1-click copyable phone numbers/IDs/addresses, call questions, multi-draft copy blocks (e.g., original letter + reference translation), and checkable micro-steps.
- **1-Click `✨ Chunk Smaller`**: Breaks intimidating tasks (or remaining unchecked steps) into 2-minute micro-steps using either **Gemini API** or **OpenRouter** (with editable model IDs), falling back gracefully to offline starter steps when no API key is configured.
- **Context-Aware AI Task Pack Import**: Paste JSON directly from your AI workflow (or load a `.json` file) with **Smart Merge & Refresh** (updates existing cards by ID/title while keeping checkmarks), **Add New Only**, or **Replace Entire Board**. The built-in **Copy JSON Schema Prompt** automatically injects today's date, your active Track names, and optionally active task IDs to avoid duplicates.
- **Track Merging & Completed Cleanup**: Rename or merge duplicate Tracks in one click under **Sync & Settings**, and reset finished work anytime via **Clear Done** (or **Export & Clear** to save a dated `.json` archive of completed tasks first).
- **Private GitHub Gist Sync**: Syncs `life-ops-board-data.json` (tasks + timestamp only) across devices with unsynced-edit tracking and non-destructive divergence resolution so offline edits are never silently overwritten.
- **Strict Local-Only Secrets**: API keys and GitHub tokens live strictly in browser `localStorage` (`lifeops_settings_v2`) and are excluded from Gist uploads and JSON exports.

> **Security Tip:** On `username.github.io`, all project sites under that account share the same browser `localStorage` origin. Use a **spending-capped OpenRouter key** (or free-tier Gemini key) and scope your GitHub Personal Access Token strictly to **Gists** (Fine-grained PAT with *Account permissions → Gists: Read and write*, or Classic PAT with only the `gist` scope).

## AI Workflow Integration

See [`SCHEMA.md`](./SCHEMA.md) for the complete JSON schema, Fixed vs. Flexible field contract, Smart Merge rules, and a sanitized worked example for AI skills/agents.
