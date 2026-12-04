# Two kinds of request, two different execution paths

**J.A.R.V.I.S.** — a hybrid AI assistant for Windows.
[github.com/vansh2107/J.A.R.V.I.S](https://github.com/vansh2107/J.A.R.V.I.S)

---

There's a latency problem hiding in most AI assistants. Every request — even
`mute the volume` — goes through a language model. You wait for a network
round trip, a queue, and a token stream to hear something a hundred lines of
deterministic code could have answered instantly.

J.A.R.V.I.S. is an experiment in splitting those two cases apart.

## The routing decision

```
  Input (CLI / voice)
          │
          ▼
   ┌──────────────┐
   │  Intent      │  deterministic?  ──────────────►  OS action (local, instant)
   │  Router      │
   └──────┬───────┘
          │ needs understanding
          ▼
   ┌──────────────┐   fails / offline
   │  Cloud LLM   │ ──────────────►  ┌──────────────┐
   │ (Groq / xAI) │                  │  Local model │
   └──────────────┘                  │  (Ollama)    │
                                     └──────────────┘
```

`play faded on brave` executes natively against the OS — no model, no
network, no waiting. `weather in Ahmedabad` needs a model, so it goes to one.

And there's a third path that most demos skip: **when the cloud API is
unreachable or rate-limited, a local Ollama model takes over.** Deterministic
commands keep working regardless, because they never depended on the network
in the first place.

That's the design. The command path is fast and offline-capable; the
understanding path is flexible and has a fallback.

## What else it does

The routing is the core, but the interesting work is around it:

**Ambient presence.** Desktop telemetry and mobile heartbeats get distilled
into stable states — `CODING`, `MEETING`, `AWAY`. Not raw event dumps;
semantic labels.

**Operational memory.** Application usage and context are recorded over time
so recurring habits can be surfaced. The idea is that if you always open
your editor at 9am, the system notices.

**Proactive automation.** Multi-step workflows can fire on a temporal or
habit-based trigger rather than waiting for you to ask.

**FRIDAY mobile bridge.** A bidirectional LAN WebSocket link to an Android
Flutter app. It mirrors notifications, runs phone commands, and can read
messages aloud.

**VISION perception.** A background screen monitor with OCR and an AI bridge
for understanding what's on screen.

**Self-healing.** A `HealthManager` with circuit breakers and exponential
backoff recovers failed WebSocket connections and crashed modules.

**Operational HUD.** A FastAPI dashboard showing live event streams, health
badges, automation traces, and presence state.

## The architecture

Subsystems don't import each other. They publish and subscribe on a shared
`EventBus` with priority-tiered queues, so perception, memory, and
automation can evolve independently of the command path.

```
  ┌─────────────────────────────────────────────┐
  │  Perception    VISION (desktop)             │
  │                FRIDAY (mobile)              │
  └───────────────────┬─────────────────────────┘
                      │ telemetry
  ┌───────────────────▼─────────────────────────┐
  │  Universal Event Bus (priority queues)     │
  └───┬───────────┬───────────┬───────────┬─────┘
      │           │           │           │
  ┌───▼───┐  ┌────▼────┐  ┌───▼────┐  ┌───▼─────┐
  │Presence│  │Memory  │  │Health  │  │  HUD    │
  └────────┘  └─────────┘  └────────┘  └─────────┘
```

## Two bugs the tests caught

Writing the test suite for this turned up two real defects, and both are
worth describing because they're the kind of thing that only shows up under
scrutiny.

**`EventBus.unsubscribe` compared callbacks by identity.** A bound method
like `handler.on_event` is a fresh object on every attribute access, so the
identity check never matched — and subscribers could never be removed. The
fix was to compare by equality.

**The URL validator treated `&` as a shell metacharacter.** That rejected
every URL with more than one query parameter, including ordinary Google
search and YouTube watch links. The check was both wrong and unnecessary: the
URL is passed to `subprocess` as a list argument and never reaches a shell,
so `&` cannot start a command.

Both are now covered by regression tests.

## Honest limitations

- **Windows-only.** Linux and macOS aren't supported. The test suite covers
  the platform-independent modules; the perception, automation, and FRIDAY
  subsystems are untested.
- **The codebase is large and uneven.** Around 205 Python files. The lint
  job deliberately covers only the modules that carry tests — bringing the
  rest up to standard is real work I haven't done.
- **`play_song` ignores its `platform` parameter.** Every request resolves
  against YouTube even when Spotify is asked for. Known gap, marked in code.
- **It is not hardened for unattended use.** The security model documents
  that J.A.R.V.I.S. does not provide a secure sandbox and is intended for
  trusted local repositories and trusted networks.
- **FRIDAY uses a shared secret over LAN.** Not designed for exposure beyond
  a trusted local network.

## Where it's at

MIT licensed. 83 tests covering the event bus, topic vocabulary, URL
validation, dialogue state, and the prompt registry. CI on Linux and Windows,
plus a job that compiles every Python file in the tree.

This is a working prototype developed solo, not a finished product — but the
hybrid routing model is something I think is worth copying, and the
subsystems it enables are real.
