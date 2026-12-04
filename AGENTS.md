# AGENTS.md — orientation for AI agents working on mob_touch

You're in **mob_touch**, a Mob capability plugin that streams the user's raw screen touches to a screen. Every finger-down / move / up / cancel on the app's window shows up in the screen's `handle_info/2` as `{:touch, %{phase, x, y, pointer, timestamp}}`, dp coordinates matching the layout. The defining property is **observe without consuming** — buttons and scrolling keep working while you stream.

**Also read [`~/code/mob/AGENTS.md`](../mob/AGENTS.md)** for the system view — the three-repo topology, plugin manifest schema, `MobActivityAware`, how to drive a running app from your session, and the cross-cutting pre-empt-failure rules. This file is mob_touch-specific.

> **Keep this file current.** If you change the message contract, add an option, or hit a gotcha that would trip the next agent, fix it here in the same commit — not a follow-up.

## What mob_touch is, in one paragraph

One public surface — `MobTouch.start/2` and `MobTouch.stop/1`. Start installs a passive whole-window observer on the platform's input layer; the observer emits `{:touch, %{phase: :down | :move | :up | :cancel, x, y, pointer, timestamp}}` to the calling screen's mailbox for every touch on the app surface. `:move` is throttled (`:throttle_ms`, default 16, ≈60Hz); `:down`/`:up`/`:cancel` are never throttled. No runtime permission. The observer stays installed until `stop/1` — leaving it on keeps hitting the mailbox on every touch, so screens that stop needing it should clean up.

## What mob_touch is NOT

* **Not [mob_screencast](https://hexdocs.pm/mob_screencast).** That's the pixel stream (screen contents as encoded H264). mob_touch is the touch stream (x/y coordinates). Different platform surfaces, different consumers.
* **Not a way to override Mob's own gesture system.** Per-widget `on_tap` still fires; mob's synthetic-injection test harness (`Mob.Test.tap_xy`) is unchanged; scrolling still scrolls. The observer forwards every event untouched — do not "improve" it by consuming events, or you break all app input.
* **Not a general input event bus.** It reports touches on the app's window. Not keyboard, not accelerometer, not off-window system swipes (those arrive as `:cancel`).

## The two load-bearing invariants

This is the single most important thing to hold onto while working here.

1. **Observe, never consume.** Android forwards `dispatchTouchEvent` to the original `Window.Callback` unchanged and returns its result; iOS's `UIGestureRecognizer` subclass sets `cancelsTouchesInView = NO` and never advances past `.possible`. A bug here breaks **every** button in the app. Always device-test that a button fires WHILE a screen is streaming. See `decisions/2026-06-17-observe-without-consuming.md`.
2. **The message contract is shared across four surfaces.** `{:touch, %{phase, x, y, pointer, timestamp}}` with phase on the wire as a numeric code (0 down / 1 move / 2 up / 3 cancel), coordinates in dp. The zig thunk (`nativeDeliverTouch`), the Kotlin bridge, the ObjC `send_touch`, and the `MobTouch` moduledoc are one contract. Change one and you must change all four.

## Anatomy of the plugin

* `lib/mob_touch.ex` — the public API. Moduledoc is the canonical contract for the `{:touch, ...}` message shape.
* `lib/mob_touch/demo_screen.ex` — sample `Mob.Screen` reachable at `/mob_touch/demo`; drop it (and the manifest entry) in a real host.
* `src/mob_touch_nif.erl` — Erlang NIF stub, tolerant `on_load`.
* `priv/mob_plugin.exs` — the manifest. `:screens` + `:nifs`; empty `:permissions`; declares `MobActivityAware` on Android (needs the window).
* `priv/native/ios/mob_touch_nif.m` — passive `UIGestureRecognizer` on the key window.
* `priv/native/jni/mob_touch_nif.zig` — Android NIF glue + the `nativeDeliverTouch` thunk.
* `priv/native/android/MobTouchBridge.kt` — the `Window.Callback` observer installed by a reflective `Proxy`, restored on stop.
* `decisions/` — ADRs. Read `2026-06-17-observe-without-consuming.md` first.

## Cross-repo work

**mob (framework):** the bridge implements `MobActivityAware`, so it depends on the host's `MainActivity` calling `MobPluginBootstrap.registerAll(this)`. If you change the activity-lifecycle contract in mob core, this plugin is on the list of things to re-verify. See [`~/code/mob/AGENTS.md`](../mob/AGENTS.md).

**mob_dev:** the plugin ships its native sources; `mob_dev` compiles them from `deps/mob_touch/priv` on `mix mob.deploy --native`. If a change touches the zig NIF or Kotlin bridge, you must run a real native build against a host app before pushing.

## Testing

Elixir suite:

```bash
mix deps.get
mix test
```

Native code isn't exercised by `mix test`. Device test = build a host with `MobTouch.start(socket)` in a screen's `mount/3`, `mix mob.deploy --native`, then:

* Confirm `:down`/`:move`/`:up` arrive in `handle_info/2` as you touch the screen.
* Confirm a normal button on that same screen still fires while touches stream (observe-without-consume).
* Confirm a system swipe delivers a final `:cancel`.

## The pre-empt-failure rules that matter here

1. **Never break observe-without-consume.** If you're editing the Kotlin `Proxy` or the ObjC recognizer, the review question is "does the app's normal input still work?" — not "does the touch stream arrive?" Both must be true, and the failure mode of the first is invisible until a user taps a button.
2. **Never change one side of the contract without the other three.** Wire phase codes, dp coordinates, keyword parity — the zig / kt / objc / moduledoc quartet moves as one.
3. **Screens that call `start/1` must eventually call `stop/1`.** The observer keeps hitting the mailbox for the life of the process otherwise; document it or wire it into `terminate/2` in any demo you ship.
4. **`throttle_ms: 0` is legal but expensive.** Every raw move hits the BEAM. Default 16ms is a real choice, not a placeholder — don't lower it in demos.

## Pre-commit checklist

Before committing, run all in this order:

```bash
mix format
mix credo --strict                  # includes ExSlop + jump_credo_checks
mix compile --warnings-as-errors
mix test
zig fmt priv/native/jni/*.zig
xcrun clang-format -i priv/native/ios/*.m
mix mob.validate_plugin             # from a host app
```

Pre-push hook (`.githooks/pre-push`) adds format + credo strict + compile + fast tests on every push. Activate once per clone:

```bash
git config core.hooksPath .githooks
```

Native code isn't exercised by `mix test`: device-test as described under Testing above before committing native changes.

### Tests are part of the change

New behaviour ships with a test unless the change is small enough that a test would only restate it. The bar is: **would this test fail if the fix were reverted?** For mob_touch specifically, any change to option normalisation or the `{:touch, %{...}}` shape needs a test that pins the contract.

### Decision log — check both directions

Non-obvious calls go in `decisions/YYYY-MM-DD-slug.md`. Append; never edit a landed one.

Before committing:
* **Does this need a new record?** Any tradeoff or workaround — grep `decisions/` first to make sure you aren't restating one.
* **Does this INVALIDATE an existing record?** A record asserting a property the code no longer has is worse than no record. Correct in place with a note about what was wrong, don't quietly delete. `2026-06-17-observe-without-consuming.md` is the load-bearing one.

### Adversarial review — before every non-trivial commit

Spawn a subagent, point it at the diff, tell it to find defects. Especially:

* **Observe-without-consume regressions.** The Kotlin `Proxy` returning the wrong value, or the ObjC recognizer advancing state — silent breakage of every button in the app.
* **Message-contract drift.** The zig / kt / objc / moduledoc quartet moves as one; a subagent reviewing only one side won't catch a mismatch.

Skip only for: formatting, a typo, a version bump, a changelog edit.

## Release flow

Canonical process in [`~/code/mob/RELEASE.md`](../mob/RELEASE.md). mob_touch specifics:

* `@version` in `mix.exs` is the trigger. Push it to master, GH Actions handles tag / GitHub release / Hex publish, signed with the shared mob first-party key. Do NOT bump without explicit permission and a green device build.
* **Never ship without a device build.** Simulators don't exercise the platform's real input layer — `mix mob.deploy --native` to a real phone, drive a screen that streams touches, verify observe-without-consume.

## Observing a running app (Insider)

When a problem shows up only while the plugin runs inside an app (a reply that never arrives, a crash in a callback, a process that stalls or a mailbox that grows), observe the host app's dev node with [Insider](https://hexdocs.pm/insider) instead of guessing from the code:

1. Install the CLI once: `mix escript.install hex insider_lab`, and put Mix's escripts directory on `PATH`.
2. In the host app (e.g. `~/code/mob_plugin_demo`), deploy a dev build with `mix mob.deploy`. Its `config/config.exs` needs `if config_env() == :dev, do: config(:insider, :environment, :development)`: Insider only observes development nodes, and Mix doesn't run on a device. On Android, run `mix mob.connect --no-iex` first.
3. In the host app, `mix mob.insider` (mob_dev 0.7.37 or later) prints the node, the cookie file and the commands. The loop: `capabilities --load`, `start --component logger`, `mark`, exercise the plugin on the device, `digest --since-mark --human`, `stop`.

iOS simulators and Android devices only: a physical iPhone's node isn't on this Mac's loopback, and `insider-lab` refuses it. Release builds (`mix mob.release`) are refused too. Full walkthrough: [Observing a running app with Insider](https://hexdocs.pm/mob/agentic_coding.html#observing-a-running-app-with-insider).
