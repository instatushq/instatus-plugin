---
name: instatus-observability
description: Send this project's logs, traces, metrics and errors to Instatus Observability with OpenTelemetry and @instatus/otel, add a Vercel log drain, upload source maps and mark deploys. Use when the user wants logging, tracing, error tracking or deploy markers in Instatus, or moves off Sentry.
---

# Send telemetry to Instatus

Instatus takes OpenTelemetry over HTTPS. Every signal belongs to one status page, so find its id first.

## Before you change code
1. Find the page with `instatus_list_pages` (Instatus MCP). One match → use its `id` as the page id. Several → ask which one. No MCP connection → ask the user for the page id: dashboard, right-click the project name, **Copy Project ID**.
2. Ask which signals they want if they didn't say: logs, traces, metrics, errors. Default to errors and logs.
3. Look at what the project already has: an OpenTelemetry SDK or Collector, `@sentry/*` packages, a logging library, `@vercel/otel`, `instrumentation.ts`. Build on it rather than adding a second pipeline.

## Secrets
- Server code reads the API key from `INSTATUS_API_KEY`. Never hard-code, commit or log it, and never ship it to a browser or mobile bundle. Add the name, without a value, to the example env file if there is one.
- The user creates the key at https://dashboard.instatus.com/developer, as a key that can change things and reaches this page. An API key belongs to one person, so for production suggest the key of a shared account.
- On Vercel: `vercel env add INSTATUS_API_KEY production` (and `preview` if wanted). The user types the value; don't ask them to paste it in the chat.
- The browser DSN (`https://<key>@api.instatus.com/sentry/1`, on the page's Errors setup screen) only adds errors to the page, so it can ship in the bundle.

## Node.js and TypeScript services
Use `@instatus/otel`, an OpenTelemetry distro with Sentry's API:

```ts
import { init } from '@instatus/otel/node'

init({
  apiKey: process.env.INSTATUS_API_KEY,
  siteId: '<page id>',
  serviceName: 'api',
  release: process.env.GIT_SHA
})
```

- Call `init` before the rest of the app loads. It sets up traces, logs, metrics, both headers and the exporters.
- Always pass `apiKey`, not a DSN: a DSN sends errors only.
- Pass OpenTelemetry instrumentations for the web framework, HTTP client and database driver through `instrumentations`.
- Keep the existing logger (pino, winston) and bridge it to OpenTelemetry instead of replacing it.
- Uncaught errors are recorded for you. Call `captureException(error)` where the app catches errors itself, and set `enduser.id` (or `setUser({ id })`) for signed-in requests.
- Run compiled output with `node --enable-source-maps` and ship the `.map` files next to it, so stacks point at the TypeScript lines.

### Next.js, and anything on Vercel Functions
- Initialise in `instrumentation.ts` at the project root (or in `src/`), only for the Node runtime:

  ```ts
  export async function register() {
    if (process.env.NEXT_RUNTIME !== 'nodejs') return
    const { init } = await import('@instatus/otel/node')
    init({
      apiKey: process.env.INSTATUS_API_KEY,
      siteId: '<page id>',
      serviceName: 'web',
      release: process.env.VERCEL_GIT_COMMIT_SHA
    })
  }
  ```

- Next.js catches errors thrown while rendering pages and running route handlers, so they never reach the process-level handlers. Report them from `onRequestError` in the same file:

  ```ts
  import type { Instrumentation } from 'next'

  export const onRequestError: Instrumentation.onRequestError = async (
    error,
    request,
    context
  ) => {
    if (process.env.NEXT_RUNTIME !== 'nodejs') return
    const { captureException, flush } = await import('@instatus/otel/node')
    captureException(error, {
      tags: { route: context.routePath, method: request.method }
    })
    await flush()
  }
  ```

- `@instatus/otel/node` doesn't run on the Edge runtime. Leave Edge routes and middleware out, or move them to the Node runtime if the user wants them traced.
- Vercel freezes a function after it responds, so batched telemetry can be lost. Flush after the response: `after(() => flush())` from `next/server` in Next 15+, or `waitUntil(flush())` from `@vercel/functions` elsewhere. `flush` is exported by `@instatus/otel/node`.
- If the project already uses `@vercel/otel`, don't run both. Replace it with the `register()` above, or point its OTLP exporter at Instatus (endpoint and headers below).
- Release: `VERCEL_GIT_COMMIT_SHA` on Vercel, the git SHA elsewhere. Use the same value for the browser `release` and the source map upload.

## Browser and mobile errors
- Web app with a build step: `npm install @instatus/otel`, then call `init({ dsn, release, serviceName })` from `@instatus/otel/browser` as early as the app starts. In Next.js, put it in `instrumentation-client.ts`. React: wrap the app in `ErrorBoundary` from `@instatus/otel/react`.
- To link browser requests to server traces, use `init` from `@instatus/otel/browser/tracing` with `tracePropagationTargets` set to the app's own API origins. That only sends `traceparent` on those requests; browser spans themselves are exported only to a `tracesEndpoint`.
- Add a `tracesEndpoint` only if the user wants browser spans in Instatus. Point it at their own OpenTelemetry Collector, or at a server route that forwards the body to `https://otel.instatus.com/v1/traces` and adds both headers on the server. Never put `INSTATUS_API_KEY` in the browser. Anyone can post to that route and it counts toward the data allowance, so check the `Origin` and cap the body size.
- Replacing Sentry: swap `@sentry/browser` or `@sentry/react` imports for `@instatus/otel/browser`, and `@sentry/node` for `@instatus/otel/node` with `apiKey` and `siteId`. For `@sentry/nextjs`, also remove `withSentryConfig` and the `sentry.*.config` files, then set up both sides as above. Use the Instatus DSN (the old Sentry DSN doesn't work) and remove the Sentry packages. `init`, `captureException`, `captureMessage`, `setUser`, `setTag`, `setContext`, `withScope` and `startSpan` keep Sentry's arguments. Replay, feedback and profiling don't exist, so drop those integrations, then check the build.
- React Native or Expo: `npm install @instatus/otel @sentry/react-native`, `init({ dsn })` from `@instatus/otel/react-native`, `export default wrap(App)`.
- iOS: Swift package `https://github.com/instatushq/otel`, library `Instatus`, `Instatus.start(dsn:)` at launch. Android: `io.sentry:sentry-android` with the Instatus DSN as `io.sentry.dsn`.

### Source maps
Make the production build write hidden source maps (Vite `build.sourcemap: 'hidden'`, webpack `devtool: 'hidden-source-map'`, Next.js `productionBrowserSourceMaps: true`, then delete the `.map` files from the deploy after uploading). In CI, after the build and before the deploy:

```bash
tar -cz -C <build dir> . | curl --fail-with-body -X POST \
  "https://api.instatus.com/v1/<page id>/sourcemaps?release=$RELEASE" \
  -H "Authorization: Bearer $INSTATUS_API_KEY" \
  -H "Content-Type: application/gzip" --data-binary @-
```

## Any other language
Use the official OpenTelemetry SDK, or the Instatus distro where one exists (Python, Go, Java, .NET, Ruby, PHP, Swift: see https://github.com/instatushq/otel).

| Setting | Value |
| --- | --- |
| Endpoint | `https://otel.instatus.com` (`/v1/logs`, `/v1/traces`, `/v1/metrics`) |
| Protocol | OTLP over HTTP, protobuf or JSON. Not gRPC |
| Headers | `Authorization: Bearer $INSTATUS_API_KEY` and `X-Instatus-Site-Id: <page id>` |
| Resource | `service.name` on every service, worker and job; `service.version` = git SHA |

The standard variables work without code changes:

```bash
OTEL_SERVICE_NAME=api
OTEL_EXPORTER_OTLP_ENDPOINT=https://otel.instatus.com
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer%20${INSTATUS_API_KEY},X-Instatus-Site-Id=<page id>"
```

With an existing OpenTelemetry Collector, add an `otlphttp` exporter with endpoint `https://otel.instatus.com` and the same two headers. Flush or shut down the providers when the process exits.

## Vercel log drain (no code)
Function, edge, build and firewall logs, for Vercel Pro and Enterprise teams. The drain URL is a secret, so the user copies it themselves:
1. Instatus dashboard → the page → **Observability** → **Logs** → connect **Vercel** → **Copy URL**.
2. Vercel → Team Settings → **Drains** → **Add Drain** → **Logs** → **Custom endpoint**, pick the projects, paste the URL.
3. Paste Vercel's verification code back into Instatus, save it, then press **Verify** in Vercel.

## Mark deploys
Deploys show on the charts and next to errors. With `service.version` set, Instatus spots them itself. To record one from CI, add a last step to the deploy job:

```bash
curl -sS https://api.instatus.com/v1/<page id>/deploys \
  -H "Authorization: Bearer $INSTATUS_API_KEY" \
  --data-urlencode "service=$SERVICE" \
  --data-urlencode "environment=production" \
  --data-urlencode "version=$GIT_SHA" \
  --data-urlencode "commit=$GIT_SHA" \
  --data-urlencode "ref=$BRANCH" \
  --data-urlencode "author=$AUTHOR"
```

Pass every value through environment variables, quoted in the shell. In GitHub Actions, never put `${{ }}` inside `run:`, since a branch name can carry shell syntax. Keep `INSTATUS_API_KEY` as a CI secret.

## Check it works
Send one test log, then tell the user where to look:

```bash
curl -X POST https://otel.instatus.com/v1/logs \
  -H "Authorization: Bearer $INSTATUS_API_KEY" \
  -H "X-Instatus-Site-Id: <page id>" \
  -H "Content-Type: application/json" \
  -d '{"resourceLogs":[{"resource":{"attributes":[{"key":"service.name","value":{"stringValue":"api"}}]},"scopeLogs":[{"logRecords":[{"severityText":"INFO","body":{"stringValue":"Hello from Instatus"}}]}]}]}'
```

`200` means it was accepted. It shows up under **Observability** within a few seconds. For browser errors, run `setTimeout(() => { throw new Error('Instatus test') })` in the console.

- `401`: check the key and the `X-Instatus-Site-Id` header. The key's owner must be an owner, admin or editor of the page.
- `400`: the body isn't valid OTLP. Check `Content-Type` and the JSON.
- `429`: this month's data allowance is used up. **Observability › Usage** shows it.
- `200` but nothing shows: check the time range. Nothing at all: gRPC instead of HTTP, or a process or serverless function that stopped before flushing.
