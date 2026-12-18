# pi-browser-agent-bridge

`pi-browser-agent-bridge` is the service-worker-side bridge embedded inside `browser-agent-ext`.

It is not a standalone server. The bridge connects out from the extension service worker to the local `pi-browser-agent` broker over WebSocket.

## Responsibilities

- open and maintain the outbound WebSocket connection
- advertise extension capabilities to the broker
- dispatch incoming `browser_*` requests to the extension runtime
- share one refcounted CDP inspector across browser tools and input control
- keep console/network observability buffers alive across service-worker restarts
- surface failures as structured protocol errors instead of crashing the parent runtime

## Embedded usage

`browser-agent-ext/background/sw.js` creates the bridge with:

- a hello payload containing the extension id, version, and capabilities
- a request handler that routes tool calls into the real runtime
- alarms-based reconnect / keepalive behavior

The bridge is configured from `chrome.storage.local.piBridgeConfig`.

Default config:

- enabled: `true`
- url: `ws://127.0.0.1:7878`

## External scripts

`createJsNavigationDestructiveHandlers` requires an injected `executeExternalScript` service for `browser_run_js`. Every supplied script goes through this service, including scripts that only read a value. The service translates the script into a native input/read plan when it can; **when it cannot, the script runs AS IS in the page (CDP `Runtime.evaluate`). `browser_run_js` runs arbitrary JavaScript — there is no "unsupported script" rejection. Do not reintroduce one.** JavaScript exceptions are returned in the `exception` field.

The callback accepts:

```js
{
  tabId,
  kind: 'expression', // or 'program' for run_js
  source,
  args: [],
  awaitPromise: true,
  returnByValue: true,
  captureConsole: false,
  timeoutMs: 120000,
  useNativeEvents: false, // browser_run_js `use_native_events`
  signal,
}
```

It returns `{type, value, subtype?, preview?, console_entries?}`. Console entries use `{level, entries}`; the bridge also accepts the core service's `{level, args}` format and converts it. The bridge adds tab metadata and elapsed time.

The extension injects `browser-agent-core`'s `NativeScriptService` with its configured AI provider. Translated input uses CDP by default. `browser_run_js` accepts an optional boolean `use_native_events` (default `false`), passed to the service as `useNativeEvents`; when `true` the extension uses Python desktop input for that request only, or fails with `E_NATIVE_INPUT_DISABLED` if the user has not enabled it. Trusted built-in inspection scripts do not pass through translation.

Both external script tools default to a 120-second deadline for AI translation and native execution. Navigation deadlines are unchanged. A request deadline aborts the service's signal so pending native input can stop. The current RPC protocol has no cancellation frame; cancelling a tool call at the client does not itself stop extension work before its deadline. The extension must prevent concurrent script and task desktop input, including during provider setup and translation.

## Development

Run the bridge unit tests from this folder:

```bash
node --test ./tests/*.test.js
```

The bridge code is intentionally defensive:

- unknown requests return structured `E_UNKNOWN_TYPE`
- handler failures are normalized to protocol-safe errors
- disconnects and attach failures are surfaced without taking down the service worker
