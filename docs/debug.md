# Agent debug

A JSON debug surface for coding agents (and people) working on the client: what the game is doing, what it
logged, and a way to drive the local player, without reading pixels. The server side (trace ids, a log ring,
`/debug/*` routes) is planned and not built yet.

## When it is there

| Build                                      | `window.__agent`                              |
| ------------------------------------------ | --------------------------------------------- |
| `pnpm --filter web dev` (any dev server)   | yes                                           |
| `VITE_AGENT_DEBUG=1 pnpm --filter web build` | yes, for a local preview or the mobile app  |
| `pnpm --filter web build`                  | no: the module is not in the bundle           |
| `scripts/build-pages.sh` (Cloudflare Pages) | no: it refuses `VITE_AGENT_DEBUG` and fails if `apps/web/dist` contains `__agent` |

`apps/web/src/app/start.ts` imports `features/agent-debug` behind
`import.meta.env.DEV || import.meta.env.VITE_AGENT_DEBUG === '1'`. Vite replaces both at build time, so a
production build drops the import. Nothing in the module runs per frame: the console wrapper runs per log call,
and every read happens when something calls in.

The older `?debug` probe (`window.__game.read()` / `step()`) is separate: the Playwright tests use it on
production builds, and it also turns on the renderers' debug counters.

## `pnpm debug snapshot`

Opens the page in headless Chrome (Playwright), waits for the first frame, runs the inputs, waits, and writes to
`.debug/<timestamp>/` (gitignored):

| File             | Contents                                                                       |
| ---------------- | ------------------------------------------------------------------------------ |
| `summary.json`   | ok, tier, backend, tick, fatal, net state, own player, fps, the first errors (also printed) |
| `state.json`     | `__agent.state()` at the end                                                   |
| `logs.jsonl`     | page and worker console, page errors, failed requests, HTTP ≥ 400, engine fatals, net state changes |
| `net.json`       | `__agent.net()`, online only                                                   |
| `screenshot.png` | the page at the end                                                            |

```sh
pnpm --filter web dev                       # in another terminal
pnpm debug snapshot                         # 3D, tier A
pnpm debug snapshot --query "renderer=2d&tier=D" --ms 500
pnpm debug snapshot --input '{"move":[1,0],"fire":true,"ms":800}' --input '{"aim":[0,1],"ms":200}'
pnpm --filter web dev:noisolation           # then --url http://localhost:5173/ for tier B
pnpm debug snapshot --help
```

It exits 1 when the page never drew a frame or logged an error, so an agent can use it as a check. It needs the
installed Google Chrome, as the Playwright tests do (`--channel chromium` for Playwright's own). Fetch and Chrome
refuse some ports ("bad port", e.g. 4190): serve a preview on another one.

## `window.__agent` (version 1)

All results are plain JSON. `version` changes on a breaking change.

| Call                    | Returns                                                                                       |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| `ready(timeoutMs?)`     | a promise of `state()` once a frame was drawn; rejects on a fatal or after the timeout (20 s) |
| `state()`               | `running`, `tier`, `backend`, `me`, `tick`, `resync`, `visible`, `total`, `fatal`, `net` (state name, close code), `players` (all 8 slots: x, y, rot, hp, kills, deaths, alive, respawnTicks), `perf` |
| `logs(since?)`          | log entries after sequence number `since`: `{seq, t, level, src, msg}`, `src` is `console`, `window`, `promise`, `engine` or `net`; the last 1000 are kept |
| `net()`                 | the last `NetInfo` (state, close code, every `NetStats` field), or `null` offline             |
| `input({move, aim, fire, ms})` | drives the local player like a touch stick: `move` and `aim` in sim axes (y up), held for `ms` (500), then move and fire are released; resolves then |
| `step(n)`               | tier D only (`?tier=D`): advances exactly `n` ticks; `false` on other tiers                    |

Logs are captured from the moment the module loads, a few milliseconds after the page script starts, and stay
across an online engine reboot.

## Adding to it

- **New state:** add the field to `AgentState` and `state()` in `apps/web/src/features/agent-debug/agent-debug.ts`.
  Read frame data through the `@repo/contract` views (`FrameView.player`, `pose`, `statsHeadWord`), as the HUD
  does. Bump `AGENT_API_VERSION` only when an existing field changes or goes away.
- **New log source:** call `push(level, src, msg)` from a hook that boot calls, as `onFatal` and `onNet` do, and add
  the `src` name to `LogEntry`.
- **New input:** go through `engine.input.state` (`ActionState`). Writing commands into the sim directly would skip
  the path real players use and hide input bugs.
- Keep it out of hot paths. If something has to run every frame, it does not belong here: use `?debug` and the
  HUD's F3 panel.

## Planned

| Part            | What                                                                                          |
| --------------- | --------------------------------------------------------------------------------------------- |
| Server          | a trace id from the page through the API and the game server; a log ring and `/debug/logs?trace=`, `/debug/rooms` behind the Cargo feature `agent-debug`, refused with `APP_ENV=production` |
| Desync          | dump both sides' state at a hash mismatch, and `rb_bin_cli debug diff` to compare them         |
| Devices         | `pnpm debug android`: the snapshot over `adb forward` and the WebView's DevTools protocol      |

