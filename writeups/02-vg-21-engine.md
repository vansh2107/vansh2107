# The compression guarantee I could actually prove

**VG-21C** — an experimental lossless compression and encoding engine.
[github.com/vansh2107/VG-21-engine](https://github.com/vansh2107/VG-21-engine)

---

Most compression projects make a vague claim: "we achieve better ratios."
That's hard to check, and it isn't obviously true — Brotli q11 is very good,
and beating it is not easy.

I'd rather make a claim I can prove.

## The guarantee

**The best Brotli q11 stream is one of VG-21C's own candidates.**

That's it. Because q11 is in the candidate set and the encoder keeps
whichever candidate is *smallest*, the output can never be larger than q11's
output for the same bytes. Not "usually smaller" — never larger. The floor
is structural, not a matter of tuning.

Everything else the engine does is upside on top of that floor.

## Where it beats q11

Brotli q11 is close to optimal on plain text and source code. Where it isn't,
it's usually because of the *shape* of the data:

| Case | Brotli q11 | VG-21C | Result |
|---|---:|---:|---|
| text, 21 KiB | 6,762 | 6,779 | tie |
| Python source, 212 KiB | 43,504 | 43,521 | tie |
| JSON records, 1.0 MB | 54,693 | 49,020 | **10.4% smaller** |
| CSV table, 812 KiB | 57,421 | 12,085 | **79.0% smaller** |
| access log, 1.5 MB | 87,086 | 47,645 | **45.3% smaller** |
| 16-bit PCM audio, 400 KiB | 207,211 | 152,608 | **26.4% smaller** |
| 32-bit integer series, 280 KiB | 75,464 | 51,246 | **32.1% smaller** |
| JPEG photo, 779 KiB | 779,009 | 779,024 | tie |

The CSV result is the one that surprised me. A column split turns a record
layout into nearly sorted columns, and each column compresses far better on
its own than the interleaved original does. The log case works the same way.

The ties are just as informative: on plain text and on already-compressed
JPEG, q11 is at its best and VG-21C correctly declines to beat it.

One caveat on reproducing these numbers: the q11 baseline requires the
optional `brotli` package. Without it the engine falls back to LZMA2, bzip2,
and zlib, and results differ. Install both extras for comparable results:

```bash
pip install brotli zstandard
```

## How it works

The engine runs a portfolio of candidate representations and keeps the
smallest:

- **Brotli q11**, every mode and window — the floor
- **Column split + LZMA2/Brotli** — for CSV, logs, tables
- **LZMA2 (9e)** — for structured JSON
- **Zstandard 22**, long-distance matching, 128 MiB window — for repeats
  further apart than Brotli's 16 MiB window
- **bzip2 (BWT)** — for integer series
- **Byte-plane transpose (16/32-bit)** — for interleaved binary like PCM
- **Duplicate elimination** — for folders, where identical files are stored
  once

There are also three speed profiles — `instant`, `balanced`, and `max` — that
trade search time for ratio. The stream format is identical across all
three, so decoding never needs to know which profile produced it.

## Two layers

**VG-21X** is the archive format: self-describing, works on files and
folders, and restores without needing any options because the archive
describes its own contents.

**Base95** is a separate printable-text wrapper — it turns binary into
readable ASCII so the output survives being pasted into a chat, a
config file, or anything else that insists on text. It's an *encoding*, not
a compression stage, and it can make small files much larger. That trade-off
is documented rather than hidden.

## Honest limitations

- **Experimental format.** The binary and text formats may change between
  versions. Don't assume long-term compatibility without versioned format
  specifications and fixtures.
- **Not hardened for untrusted input.** Treat unknown encoded files
  cautiously.
- **No production guarantee.** Don't use it as your sole backup mechanism.
- **Base95 overhead** is significant for small files.
- **Legacy archives** using mode value `2` for Brotli aren't compatible with
  the current decoder.

## Where it's at

MIT licensed, pure Python, no required dependencies.

75 tests covering round trips at every block boundary, malformed and
truncated input, the "never larger than the source" fallback, and archive
round trips for files and folders. CI runs on Linux, Windows, and macOS
across Python 3.10, 3.12, and 3.13.

The honest summary is this: it's a good baseline with a provable floor, and
the wins are real but specific to certain data shapes. If your data is
text-like, q11 is still the thing to use. If it's columnar, tabular, or
interleaved binary, it's worth a look.
