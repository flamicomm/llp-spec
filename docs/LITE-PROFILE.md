# LLP v4 — low-resource implementation profile (lite)

**Status:** informational. This document is **non-normative**: the wire
specification remains [`docs/SPEC-v4.md`](SPEC-v4.md), and nothing here
changes a single byte on the wire. The lite profile is a **minor, opt-in
library feature (release 4.1.0)**; the wire version stays 4.0.0 and this is
not a new protocol generation.

**Implementation status:** implemented in `llp-protocol` (`LLP4_PROFILE_LITE=1`
in `include/llp_v4.h`); the vendored Python reference mirrors it as
`Parser(profile="lite")`. Measured sizes are in the C library README
(`scripts/measure_v4.py`).

**Companion documents:**
- Implementation plan and measured variants:
  [`llp-protocol/docs/plans/LITE-PROFILE.md`](https://github.com/flamicomm/llp-protocol/blob/dev/docs/plans/LITE-PROFILE.md)
- Decision record (ADR-012):
  [`llp-protocol/docs/DECISIONS.md`](https://github.com/flamicomm/llp-protocol/blob/dev/docs/DECISIONS.md)

---

## 1. What the lite profile is

Release 4.1.0 adds a documented **low-resource profile** ("lite") to LLP v4
for 1–2 KB-flash microcontrollers (reference target: ATtiny13A, 1 KB flash /
64 B RAM), on top of the unchanged v4 wire format:

- **Same wire.** Magic, `LEN`, `CHANNEL`, CRC16-CCITT-FALSE, byte stuffing,
  resync semantics and error codes are exactly v4. Full and lite builds
  interoperate on the same bus with no negotiation and no version byte.
- **Same guarantees.** A frame reaches the application only after its CRC
  validates, resynchronisation stays bounded, work per byte stays O(1).
- **No specification bump.** Because no wire byte changes, the major version
  of this specification does not move; the profile ships as a minor library
  release (4.1.0).

## 2. Profiles

| | `full` (default) | `lite` |
|---|---|---|
| Wire | v4.0.0 | v4.0.0 |
| Inter-byte timeout | implemented, default 2000 ms | **opt-out** (a build may remove the check) |
| Resync routines | `begin`/`fail`/`discard` as separate bodies | one shared minimal-state reset (implementation detail, no observable change) |
| `parser_init` guards | runtime guards (NULL buffer, timeout clamps) | same guards as `full` |
| `error` field | written on every byte | same semantics as `full` |
| CRC | table or bitwise (build's choice) | bitwise by default, table available |
| Conformance corpus | every case, including `timing.json` | every case **except the `LLP_ERR_TIMEOUT` cases of `timing.json`** when the timeout is disabled |

The profile was sized by measurement (Phase 1 results in the implementation
plan): guard-free init and error-only-on-failure were evaluated and rejected —
the guards fold away when `init` is called with constants and cost a few bytes
with runtime arguments, and the error store saves a few bytes at the cost of
changing the documented `p->error` semantics.

The concrete macro names and their defaults live in the C library
(`llp-protocol`), not here; this document fixes only the semantics. The C
library exposes the profile as `LLP4_PROFILE_LITE` (default 0 = full); the
vendored Python reference mirrors it as `Parser(profile="lite")`.

## 3. The one observable difference

When a `lite` build disables the inter-byte timeout:

- `LLP_ERR_TIMEOUT` is **not reported**. The `LLP_ERR_TIMEOUT` cases of
  `timing.json` do not apply to such builds (full-only); the other
  `timing.json` cases still apply.
- A truncated frame is discarded at the **next magic / resync** instead of
  by a timer.
- Nothing partial is ever delivered: the "no corrupted frame reaches the
  application" guarantee is untouched, because the CRC check is unchanged.

Everything else — frames delivered, error codes, resync behaviour, event
ordering — must remain exactly what the v4 vectors demand. A lite build
that cannot reproduce the corpus (minus `timing.json`) is **not conformant**
and must not ship.

## 4. How sizes are measured

No size belongs in this document permanently: derive them with the commands
in the implementation repository.

```bash
# C library budgets (ATmega328P, host) — llp-protocol
python3 scripts/measure_v4.py --budget

# Tiny-MCU parser footprint (Gate 0 method, avr-gcc -Os, no LTO)
#   parser = text(probe.o) - text(baseline.o)
#   see llp-protocol/docs/plans/LITE-PROFILE.md §1 for the exact command
```

The reference target motivating the profile: an ATtiny13A receive-only node
whose complete firmware occupies ~1016 B of 1024 B, of which the parser is
the largest component. The profile aims to reduce the parser by roughly a
quarter; re-derive both numbers with the commands above before using them.

## 5. Out of scope

- Profile R1 (reliable command channel) is untouched: it is optional today
  and stays optional with the lite profile.
- No new channels, no new error codes, no negotiation, no dual-format mode.

## 6. Conformance expectations for `lite`

An implementation claiming the lite profile **must**:

1. Pass every conformance case in `vectors/` except the `LLP_ERR_TIMEOUT`
   cases of `timing.json` when the timeout is disabled — same frames, same
   errors, same order (the other `timing.json` cases still apply).
2. Document which profile it ships (full or lite) and, for lite, whether
   the timeout is present.
3. Keep the "no side effects before CRC validation" invariant (SPEC-v4 §6)
   — the profile never relaxes it.

---

**Document:** low-resource profile guide (non-normative)
**Wire:** v4.0.0, unchanged
**Decisions:** ADR-012 in `llp-protocol/docs/DECISIONS.md`
