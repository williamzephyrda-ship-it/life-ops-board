# Life-Ops Board — JSON Export Schema & Agent Guide (`SCHEMA.md`)

This document defines the JSON task-pack contract for **Life-Ops Board** (`index.html`). Any AI workflow or agent can generate ready-to-import task packs using this specification alone, without reading `index.html`.

---

## 1. Core Philosophy (Why This Schema Exists)

Traditional Kanban boards organize work by workflow stage (*To Do / Doing / Done*), which creates executive-function overhead when tasks carry emotional dread, bureaucratic ambiguity, or scattered contact details.

Life-Ops Board solves this in three ways:
1. **Emotional Friction / Energy Lanes (`lane`)**: Tasks are grouped by *how much activation energy or discomfort it takes to start*, not by topic or priority.
2. **Calm Collapsed Cards**: Collapsed cards display only the title, completion ring, and compact metadata pills (`estimate`, `urgency`, `timeframe`, `track`, and micro-step progress).
3. **One-Stop Execution Drawers (`context`)**: Clicking a card expands everything needed to execute immediately—why the task matters, gotchas/boundaries, 1-click copyable phone numbers/IDs/addresses, call questions, ready-to-copy email/letter drafts, and tiny starter micro-steps.

---

## 2. Top-Level Payload Format

The board accepts either:
- A raw **JSON array** of task objects: `[ { ... }, { ... } ]` *(preferred for chat copy-paste)*, or
- An **envelope object**: `{ "tasks": [ { ... } ] }` *(used by `.json` file backups and Private Gist sync)*.

---

## 3. Exact Task Schema: Fixed vs. Flexible Fields

Only **two** fields (`lane` and `urgency`) use fixed enums. Every other field is deliberately free-form so future workflows, tracks, and planning horizons are never boxed into hardcoded categories.

### Fixed Fields (Strict Enums)

| Field | Type | Allowed Values | How to Assign |
| :--- | :--- | :--- | :--- |
| `lane` | `string` | `"quick_win"` \| `"medium"` \| `"scary"` \| `"bandwidth"` | Assign by **emotional friction / startup dread**, not deadline:<br>• `"quick_win"`: Low friction, clear action, easy start (e.g., 5–15 min email or form check).<br>• `"medium"`: Moderate effort or mild ambiguity (e.g., preparing logistics, 30–60 min advisor call).<br>• `"scary"`: High dread, high stakes, intimidating phone call, or strict legal/bureaucratic protocol.<br>• `"bandwidth"`: Lower activation urgency, background admin, or waiting-dependent prep for high-energy days. |
| `urgency` | `string` | `"urgent"` \| `"soon"` \| `"flexible"` | Assign by **time sensitivity**:<br>• `"urgent"`: Hard near-term deadline, narrow window, or critical blocker.<br>• `"soon"`: Important next step for today/this week/upcoming milestone without an immediate cliff.<br>• `"flexible"`: Safe to tackle whenever energy permits; no immediate penalty for waiting a few days. |

### Flexible Fields (Free-Form Strings & Structures)

| Field | Type | Required? | Rules & UI Behavior |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Recommended | Stable, descriptive `kebab-case` slug (e.g., `"submit-renewal-cover-letter"`). Used to match and refresh existing cards on re-import without losing checkmarks. Auto-generated if omitted. |
| `title` | `string` | **Yes** | Concrete, verb-first action title (e.g., `"Call municipal office to confirm drop-off protocol"`). |
| `track` | `string` | Optional | Free-form category/workstream label (defaults to `"General"`). **Auto-colored deterministically** by string hash and **dynamically populates** the Track filter dropdown. Mirror the user's state tracker track names as a general rule, while creating new custom tracks whenever genuinely helpful. |
| `timeframe` | `string` | Optional | Short human timing label (e.g., `"Today"`, `"This Week"`, `"Before Jan 15"`, `"Upcoming"`). **Dynamically populates** the Timeframe filter dropdown. |
| `estimate` | `string` | Optional | Human-friendly duration string (e.g., `"5 min"`, `"20 min"`, `"1 hr"`, `"Half day"`). Rendered as a compact pill. |
| `done` | `boolean` | Optional | Defaults to `false`. |
| `microsteps` | `array` | Optional | Array of `{ "text": string, "done": boolean }` (also accepts plain `string` items on import). Aim for **2–5 tiny, physical starter steps** (the first step should take ≤2 minutes, e.g., opening a specific tab or document). |
| `context` | `object` | Optional | Expandable execution drawer (see breakdown below). |

### Execution Drawer (`context`) Sub-Fields

```json
"context": {
  "summary": "1–3 sentences explaining strategic purpose, current state, and critical boundaries/gotchas.",
  "details": [
    { "label": "Phone", "value": "+49 555 0100-21 (fallback: -19)" },
    { "label": "Hours", "value": "Tue 11:00–12:00, Thu 16:00–17:00" },
    { "label": "Reference No.", "value": "REF-2026-00491" }
  ],
  "bullets": [
    "Specific question to ask on the call, or pre-flight verification item."
  ],
  "copyBlocks": [
    {
      "label": "Formal Cover Letter (Ready to Copy)",
      "text": "Full ready-to-paste text with real newlines (\\n)..."
    },
    {
      "label": "English Translation (Reference Only)",
      "text": "Sequential translation for quick verification..."
    }
  ]
}
```

> **UI Tip for `context.details`:** Every row in `context.details` renders with a hover-reveal **1-click `Copy` button** that copies `value` directly to the clipboard, and any `https://...` URLs are automatically turned into clickable links. Keep `value` clean and atomic whenever the user will paste an email address, reference ID, or street address.

---

## 4. Import & Deduplication Behavior

When pasting JSON or loading a `.json` file in **Import AI Pack**, the user can choose among three modes:

1. **Smart Merge & Refresh *(Default)***:
   - Matches each incoming task against existing board tasks by exact `id` first, then case-insensitive `title`.
   - **New tasks** are prepended to the board.
   - **Matching tasks** have their `title`, `lane`, `urgency`, `timeframe`, `track`, `estimate`, and non-empty `context` fields refreshed with the latest details/drafts from the AI pack—while **preserving local completion state** (`task.done` remains checked if already done locally, and matching `microsteps` retain their `done: true` checkmarks; if incoming `microsteps` or `copyBlocks` are empty, local ones are kept).
   - Displays exact import counts (e.g., `Imported: 2 new, 3 updated (2 unchanged)`).
2. **Add New Only**:
   - Strictly skips any incoming task whose `id` or `title` already exists on the board, leaving existing cards completely untouched.
3. **Replace Entire Board**:
   - Clears the board and loads only the imported task array.

**Agent Takeaway:** Reuse the same `id` slug across sessions when updating an existing unfinished action item (e.g., updating a cover letter draft after an advisor call) so **Smart Merge & Refresh** updates the card cleanly in place.

---

## 5. Worked Example (Sanitized / Public-Repo Safe)

```json
[
  {
    "id": "call-advisory-center-protocol-check",
    "title": "Call Legal Advisory Center (travel rules, mail forwarding & drop-off proof)",
    "lane": "scary",
    "urgency": "urgent",
    "timeframe": "This Week",
    "track": "Legal & Counseling",
    "estimate": "20 min",
    "done": false,
    "microsteps": [
      { "text": "Open this card 5 minutes before phone hours so the 3 questions are right on screen", "done": false },
      { "text": "Open your saved cover letter draft in a second tab in case the advisor wants you to read it aloud", "done": false },
      { "text": "Dial +49 555 0199-21 (fallback: -19) and ask the bulleted questions below", "done": false },
      { "text": "Jot down answers immediately after hanging up so your state tracker stays accurate", "done": false }
    ],
    "context": {
      "summary": "Confirm mail-delivery logistics and physical drop-off proof rules before placing your original certificate in the municipal dropbox ahead of the holiday closure.",
      "details": [
        { "label": "Phone", "value": "+49 555 0199-21 (or -19)" },
        { "label": "Phone Hours", "value": "Tue 11:00–12:00, Thu 16:00–17:00" },
        { "label": "Email / Office", "value": "advice@example-counseling.org | Musterstraße 10, 12345 Musterstadt" },
        { "label": "Current Expiry", "value": "04.01.2027" }
      ],
      "bullets": [
        "Temporary travel transition: If my current certificate expires while visiting family abroad, how does visa-free stay interact with a pending extension?",
        "Mail & pickup during address transition: After moving out on Jan 16, how can official mail or pickup notifications reach me reliably, and what is typical turnaround time?",
        "Drop-off proof protocol: Confirm which municipal building mailbox to use and what proof to record (front/back scan + timestamped photo or witness)."
      ],
      "copyBlocks": []
    }
  },
  {
    "id": "submit-extension-cover-note",
    "title": "Print signed cover note & submit physical certificate at municipal mailbox",
    "lane": "scary",
    "urgency": "urgent",
    "timeframe": "Before Holiday Closure",
    "track": "Municipal Registration",
    "estimate": "30 min",
    "done": false,
    "microsteps": [
      { "text": "Apply any wording tweaks from your advisory call and fill in today's date", "done": false },
      { "text": "Print and sign the German cover note", "done": false },
      { "text": "Take clear front-and-back photos/scans of both the certificate and signed note", "done": false },
      { "text": "Seal in a labeled envelope and deposit into the confirmed municipal mailbox with photo/witness proof", "done": false }
    ],
    "context": {
      "summary": "Submit before the hard expiry date and year-end municipal shutdown. Keep complete digital scans before sealing the envelope.",
      "details": [
        { "label": "Recipient", "value": "Stadt Musterstadt – Bürgerservice, Rathausplatz 1, 12345 Musterstadt" },
        { "label": "Case Reference", "value": "REF-2026-00491" },
        { "label": "Hard Deadline", "value": "04.01.2027" }
      ],
      "bullets": [
        "Verify exact mailbox location during advisory call before dropping off the original document.",
        "Store high-resolution scans of all enclosed pages in your cloud folder."
      ],
      "copyBlocks": [
        {
          "label": "German Cover Note (Print & Sign)",
          "text": "[Ihr Vor- und Nachname]\n[Ihre Straße und Hausnummer]\n[PLZ und Ort]\nAktenzeichen: REF-2026-00491\n\nStadt Musterstadt – Bürgerservice\nRathausplatz 1\n12345 Musterstadt\n\nMusterstadt, den [Datum eintragen]\n\nBetreff: Bitte um vorübergehende Verlängerung meiner Bescheinigung (Aktenzeichen REF-2026-00491)\n\nSehr geehrte Damen und Herren,\n\nanbei reiche ich meine aktuelle Bescheinigung ein, die noch bis zum 04.01.2027 gültig ist. Da ich derzeit noch die abschließenden Unterlagen zusammenstelle, möchte ich Sie höflich um eine vorübergehende Verlängerung bitten.\n\nSobald alle ausstehenden Nachweise vorliegen, reiche ich diese umgehend nach. Bitte geben Sie mir kurz per E-Mail oder telefonisch Bescheid, sobald das verlängerte Dokument abgeholt werden kann oder falls es auf dem Postweg zugesandt wird.\n\nMit freundlichen Grüßen\n\n[Unterschrift]"
        },
        {
          "label": "English Translation (Reference Only)",
          "text": "Subject: Request for Temporary Extension of Certificate (Ref. REF-2026-00491)\n\nDear Sir or Madam,\n\nEnclosed please find my current certificate, valid until 04.01.2027. As I am currently finalizing the remaining supporting documents, I would like to politely request a temporary extension.\n\nAs soon as all remaining documents are complete, I will submit them promptly. Please let me know briefly by email or phone once the extended document is ready for pickup or if it will be sent by post.\n\nKind regards,\n[Signature]"
        }
      ]
    }
  },
  {
    "id": "send-saved-admissions-followup",
    "title": "Review & send saved email draft to University Admissions Office",
    "lane": "quick_win",
    "urgency": "soon",
    "timeframe": "Today",
    "track": "University Admissions",
    "estimate": "5 min",
    "done": false,
    "microsteps": [
      { "text": "Open email drafts and locate the threaded admissions inquiry", "done": false },
      { "text": "Do a 60-second read-through for date phrasing around holidays", "done": false },
      { "text": "Click Send", "done": false }
    ],
    "context": {
      "summary": "Polite follow-up inquiry already saved in Drafts asking whether any alternative qualification pathways or counseling offices exist.",
      "details": [
        { "label": "To", "value": "admissions-office@example-uni.edu" },
        { "label": "Office Hours", "value": "Mon–Thu 09:00–16:00, Fri 09:00–14:00" }
      ],
      "bullets": [
        "Draft is saved as a threaded reply; backup text is attached below if needed."
      ],
      "copyBlocks": [
        {
          "label": "Follow-Up Email (Backup Copy)",
          "text": "Dear Admissions Team,\n\nThank you again for your detailed feedback earlier this autumn. Following a recent counseling session, I wanted to briefly check whether any alternative admission or preparatory pathways exist within the state university system for my academic profile, or which advisory office would be best suited for a short consultation.\n\nKind regards,\n[Your Name]"
        }
      ]
    }
  }
]
```
