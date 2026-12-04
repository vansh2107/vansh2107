# A test suite that passes tells you very little

**NEXUS-AI** — an open-source software verification engine for Python.
[github.com/vansh2107/NEXUS-AI](https://github.com/vansh2107/NEXUS-AI)

---

I've written a lot of test suites. I've also watched them pass while the
underlying code was broken in obvious ways. That gap is what NEXUS-AI is
about.

## The problem with a green checkmark

A test suite that passes tells you very little. The tests may not assert
anything meaningful. They may never reach the code that matters. They may
simply mirror the implementation's own mistakes — in which case they pass
exactly when the code is wrong.

This is easy to demonstrate. Here's a test:

```python
def test_user_can_log_in():
    result = authenticate("alice", "correct-password")
    assert result is not None
```

It passes. It would also pass if `authenticate` returned the string
`"wrong"` on every call. The assertion is not connected to the behaviour
it claims to check.

NEXUS-AI exists to produce evidence instead of reassurance.

## What it actually does

It runs four independent checks and reports what it found:

**1. Are the assertions real?**
Static analysis finds tests with no assertions, weak boolean assertions, and
assertions that cannot fail.

**2. Is the code under test reached?**
It maps source modules to test files and flags source with no test coverage
at all — the code paths that are shipped but never exercised.

**3. Would the tests catch a bug?**
This is the one that matters most. NEXUS-AI applies mutations to your source
— flipping `==` to `!=`, swapping bounds, deleting a branch — and checks
whether your test suite notices. A mutation that survives is a gap in your
tests. It's the same idea behind
[Cosmic Ray](https://github.com/sixtytools/cosmic-ray), which NEXUS-AI
wraps and extends.

**4. What was actually run?**
Every report is validated against a versioned JSON Schema, and states what
did *not* run as explicitly as what did. If a check was skipped, the report
says so and gives a reason.

That last point matters more than it sounds. Most tools report what
succeeded. A verification tool has to report what it *couldn't* verify, or
it's just another green checkmark.

## Using it

```bash
pip install nexus-veritas

nexus-ai discover ./myproject
nexus-ai run-baseline ./myproject --output-dir ./reports
nexus-ai analyze-tests ./myproject
nexus-ai analyze-mutations ./myproject --max-mutations 20
```

(The distribution is `nexus-veritas` because PyPI rejected `nexus-ai` as too
similar to existing projects. The CLI command it installs is `nexus-ai`.)

Reports come out as JSON or Markdown:

```bash
nexus-ai analyze-mutations ./myproject --format markdown
```

## Honest limitations

I'm going to be direct about these, because a verification tool that
oversells itself is exactly the problem I'm trying to solve:

- **Python projects only.**
- **No secure sandboxing.** Mutation testing rewrites source files. It
  snapshots and restores them, but run it on a clean checkout.
- **Property-based and metamorphic testing are not implemented.** The report
  schema reserves sections for them, and reports mark them as *skipped with a
  reason* rather than reporting empty results as success.
- **No resource isolation on Windows** beyond timeouts.
- **The API is not stable** before 1.0.

## Where it's at

Apache-2.0, `pip install nexus-veritas`, Python 3.12+.

182 passing tests, CI across Linux, macOS, and Windows on Python 3.12 and
3.13, `py.typed` for type checkers, and a `SOURCE/` directory holding the
PRD, architecture notes, three architecture decision records, and a
twelve-entry decision log with the reasoning behind each choice.

If you point it at a real project and it finds something your CI missed,
I'd genuinely like to hear about it — that's the whole point.
