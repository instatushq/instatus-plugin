---
name: instatus-monitoring
description: Add Instatus uptime monitors for the app you are building (websites, API endpoints, health checks) and cron monitors for its scheduled jobs, including Vercel Cron Jobs, and link them to the status page. Use when the user wants uptime checks, heartbeat or cron monitoring, alerts when the app goes down, or components that follow a monitor.
---

# Monitor the app with Instatus

Monitors are created through the Instatus MCP server. Writes need a connection with **View and change** access. A View only connection is refused, and the user has to reconnect.

## 1. Find the page and what already exists
1. Resolve the page with `instatus_list_pages`. Several matches → ask which one.
2. Call `instatus_list_monitors` for that page. Never add a second monitor for a URL or job that already has one; offer to change the existing one instead.

## 2. Work out what to monitor
Read the project instead of asking where you can:
- **Public URLs**: the production domain (`vercel domains ls`, `vercel project inspect`, `NEXT_PUBLIC_SITE_URL` or similar env names, `package.json` `homepage`, README), the main page, and the API base URL.
- **Health check**: a route such as `/api/health`, `/healthz` or `/status`. If there is none and the app has a database or key dependencies, offer to add one that checks them and returns `200` with a small JSON body. Keep it fast, unauthenticated and free of secrets.
- **Scheduled jobs**: `crons` in `vercel.json`, GitHub Actions `schedule:` workflows, `node-cron`/`bree`/BullMQ repeatable jobs, Kubernetes CronJobs, crontab files.

Show the list (name, URL or job, how often) and get the user's go-ahead before creating anything. Monitor production only, unless the user also wants a stable staging URL. Preview deployment URLs change every deploy.

## 3. Create uptime monitors
Use `instatus_search_api` for "Create a Monitor", read its contract with `instatus_describe_api`, then call `instatus_create_api` with `POST /monitors`. Sensible defaults:

| Field | Value |
| --- | --- |
| `type` | `HTTP` for pages, `HTTP_API` for JSON endpoints |
| `httpMethod` | `GET` (`HEAD` if the page is heavy) |
| `assertions` | `STATUSCODE` `EQUALS` `200`; for JSON health checks add a `JSONBODY` assertion on the status field |
| `locations` | `US_EAST_1`, `EU_CENTRAL_1`, `AP_NORTHEAST_1` |
| `checksInterval` | Leave it out for the plan's default. Allowed values: `30`, `60`, `120`, `180`, `300`, `600`, `900`, `1800`, `3600`, `7200`, `10800`, `21600` seconds |
| `createComponent` | `true` only if the user wants it on the status page |

- Pass `onFail` and `onRecover` only as the user asks. Opening, publishing or notifying an incident is a choice for them: default to not publishing and not notifying subscribers.
- Behind Vercel Deployment Protection or a login, a monitor gets `401`. Monitor a public route, or add a header the app accepts. Header values sent to Instatus are stored on the monitor, so use a dedicated value, never the user's own session or token.
- After creating each one, call `instatus_get_monitor_checks` to confirm the first check passed. Report failures with the status code and location rather than retrying blindly.

## 4. Cron monitors for scheduled jobs
Create one per job with `POST /monitors/cron` (same search, describe and write steps):
- `period`: the job's interval in seconds, read from its schedule. `0 * * * *` → `3600`.
- `grace`: a few minutes, or the job's usual run time if longer. Vercel Hobby crons run once a day at an imprecise time within the hour, so use at least `3600` there.

The response carries the job's ping URL, `https://cron.instatus.com/<slug>`. Anyone with it can report the job, so treat it as a secret: store it in an environment variable (for example `INSTATUS_CRON_CLEANUP_URL`, added with `vercel env add` on Vercel), never in the code or the chat log.

Then make the job ping it:

```ts
const ping = (suffix = '') =>
  fetch(`${process.env.INSTATUS_CRON_CLEANUP_URL}${suffix}`, {
    method: 'POST',
    signal: AbortSignal.timeout(5000)
  }).catch(() => undefined)

export async function GET(request: Request) {
  if (request.headers.get('authorization') !== `Bearer ${process.env.CRON_SECRET}`) {
    return new Response('Unauthorized', { status: 401 })
  }
  await ping('/start')
  try {
    await cleanup()
    await ping()
    return Response.json({ ok: true })
  } catch (error) {
    await ping('/fail')
    throw error
  }
}
```

- `/start` when the job begins, the bare URL when it succeeds and `/fail` when it fails. A ping that fails or hangs must never fail or delay the job, so keep the timeout and the `catch`.
- Keep the job's existing auth check. For Vercel Cron Jobs that is the `CRON_SECRET` bearer token.
- For a shell or CI job: `curl -fsS -m 10 --retry 3 "$INSTATUS_CRON_URL" > /dev/null || true` at the end.

## 5. Alerts and the status page
- `instatus_search_api` "Monitor Alert" shows how alerts are listed and created. Ask before adding people's emails or phone numbers.
- A monitor with `createComponent: true` drives a component on the status page. Say which component it created.

## Finish
List what was created (name, URL or job, interval, locations, component), the env variables the user still has to fill in, and where to see it: the page's **Monitors** tab in the Instatus dashboard.
