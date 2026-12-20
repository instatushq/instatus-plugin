---
name: instatus-status-pages
description: Operate Instatus status pages through the Instatus MCP server — find the right page, report what is broken, draft and publish incident updates, resolve incidents, schedule maintenance, and reach the rest of the API. Use when the user mentions a status page, an incident, subscribers, maintenance, or Instatus.
---

# Working with Instatus status pages

## Find the page first
1. Call `instatus_list_pages` with a `query` taken from the user's words (page name, workspace, domain).
2. One match → carry its `id` into every later call. Several matches → show name + workspace + URL and ask which one. Zero matches and `next_cursor` is null → tell the user; do not guess or derive an id.
3. Never infer intent from result order or from which page has incidents.

## Answer "is anything broken?"
Call `instatus_get_page_status`. Read `missing_sections` before concluding: an empty `active_incidents` list only means healthy when `missing_sections` is empty. Quote `observed_at` when freshness matters.

## Drafting versus publishing
- A request to *draft*, *prepare*, *suggest* or *write* an update means: read the incident with `instatus_get_incident`, write the text in the conversation, and stop. Do not call any write tool.
- `notify_subscribers: false` does not make a draft. Every write tool publishes on the public page immediately; that flag only suppresses notifications.
- Publish only when the user asks to publish/post/send. Confirm the exact wording and whether to notify subscribers if the user did not say.

## Writing well
- Use only confirmed facts from the latest incident update; do not present a suspected cause as confirmed.
- Keep customer wording: what is affected, what is being done, when the next update comes.
- Status meanings: INVESTIGATING (cause unknown) → IDENTIFIED (cause known) → MONITORING (fix applied, watching) → RESOLVED (use `instatus_resolve_incident`, which also restores components).

## Retries
Generate an `idempotency_key` (a UUID) before a write. If the tool reports the outcome as unknown, check with `instatus_get_incident` first. Retry only if the write did not happen, and with a new key: the old key is never sent twice.

## Errors
Each error says what went wrong, whether the action happened, and what to do next. Follow that. A permission error is not a wrong id: do not try other pages.

## Beyond incidents
Maintenances, components and subscribers have their own tools, including editing and removing them. For metrics, templates, monitors or on-call use `instatus_search_api` → `instatus_describe_api`, then `instatus_read_api`. Call `instatus_create_api`, `instatus_update_api` or `instatus_delete_api` (the describe result names which) only when the user asked for that change; a delete cannot be undone.
