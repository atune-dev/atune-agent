---
name: atune-feedback
description: Set up Atune user feedback collection in any codebase, create projects and feedback links, inspect incoming user bug reports or feature requests, diagnose issues in local code, and reply to users directly via the Atune Remote MCP (OAuth 2.1) without opening the web dashboard.
---

# Atune Feedback Workflow Skill

Use this skill whenever the user wants to:
- Add a user feedback entry point or widget to their app using Atune.
- Create or manage an Atune project or feedback collection link.
- Inspect, search, triage, or summarize incoming user feedback / bug reports.
- Investigate a bug reported by an end-user in the current repository and draft/send an official reply.

## 0. Prerequisite: Verify Atune Remote MCP Connection

This skill relies on the **Atune Remote MCP Server** (`atune`) authenticated via **OAuth 2.1** (no manual API key needed).

- Check whether Atune MCP tools (such as `get_account_context`, `create_project`, `list_feedback`) are available.
- If they are **not** connected yet, do not ask the user to hunt for API keys. Instead, give them one of these zero-config connection commands (replacing `https://atune.dev` with their self-hosted Atune URL if applicable), then pause until connected:
  - **Claude Code**:
    ```bash
    claude mcp add --transport http atune https://atune.dev/api/mcp
    ```
  - **Cursor / Windsurf / Antigravity (`mcp.json`)**:
    ```json
    {
      "mcpServers": {
        "atune": {
          "type": "http",
          "url": "https://atune.dev/api/mcp"
        }
      }
    }
    ```
  - On first connect, the client will open a single OAuth 2.1 browser sign-in/consent window (Google or Email OTP). New accounts automatically get a default workspace created.

---

## 1. Zero-Web Onboarding & Codebase Integration

When the user asks to integrate Atune feedback into the current project:

1. **Inspect Atune account**: Call `get_account_context` to inspect the user's default workspace and existing projects.
2. **Inspect the local repository**:
   - Identify the project name (e.g., from `package.json`, `pyproject.toml`, `Cargo.toml`, or repo folder name).
   - Identify how the host app accesses the current signed-in user (`id`, `name`, `email` — e.g. NextAuth `useSession`, Clerk `useUser`, Supabase Auth, Firebase Auth, custom context).
   - Identify how the host app exposes the active UI language/locale (e.g., `next-intl`, `react-i18next`, Vue I18n, `document.documentElement.lang`).
   - Identify the single best UI slot for a feedback entry point (navigation bar, user dropdown menu, help button, or settings page).
3. **Reuse or create the Atune project & feedback link**:
   - If a matching project already exists and has an active link, reuse it (or ask if they prefer a new link).
   - Otherwise, call `create_project` with `createDefaultLink: true` and `enableUserBinding: true`.
4. **Fetch the authoritative integration spec**:
   - Call `get_integration_spec` with the `feedbackLinkId` (or `projectId`).
   - Follow the returned `markdownGuide` strictly:
     - Wire **only 1 feedback link** (Atune's feedback page already includes the end-user's feedback history & official replies once `user_id` is forwarded).
     - Build query params safely with `URLSearchParams` (omit user params when unauthenticated so anonymous feedback works).
     - Map host locales accurately to Atune's 6 exact language codes (`zh-CN`, `en`, `zh-TW`, `ja`, `ko`, `fr`).
5. **Implement & report**:
   - Make clean, minimal edits following the host repo's UI conventions.
   - Report: created/reused project name, feedback link URL, modified files, and how to verify both logged-in and anonymous flows.

---

## 2. Feedback Triage, Local Debugging & Customer Reply

When the user asks to check feedback, fix reported bugs, or reply to users:

1. **Fetch feedback**:
   - Call `list_feedback` (typically starting with `status: "NEW"` and/or `type: "BUG"`, optionally scoped by `projectId`).
   - Call `get_feedback_detail` on relevant items to read the full content, attachments list, AI analysis, and prior replies.
2. **Correlate with local codebase (for bugs/improvements)**:
   - Search the local repo for relevant components, routes, or error messages mentioned in the feedback.
   - Explain root causes clearly and, if requested, implement and verify the fix in the codebase.
3. **MANDATORY Guardrail Before Public Replies**:
   - Public replies (`reply_feedback` with `isInternal: false`) are visible to the end-user and **automatically queue an email notification** if the user left an email.
   - **ALWAYS** present the drafted reply text (and any status transition such as `RESOLVED`) to the developer and wait for explicit approval BEFORE calling `reply_feedback` with `isInternal: false`.
   - Internal notes (`isInternal: true`) and priority triage can be saved directly when asked.
4. **Close the loop**:
   - After approval, call `reply_feedback` and (if resolved) `update_feedback` to update `status: "RESOLVED"`.

---

## 3. Feedback Analytics & Executive Digest

When the user asks for feedback metrics, trends, or a periodic summary:

1. Call `get_analytics` (default `days: 30`, or user-specified window) and `list_feedback` for recent qualitative context.
2. Present a concise report covering: volume, resolution rate, average satisfaction score, breakdown by type/channel/priority, top recurring issues, and actionable recommendations.
