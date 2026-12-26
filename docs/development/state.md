# cyrius-polyomino — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures
> (durable); this file is **state** (volatile).

## Version

**0.6.3 — Cyrius 6.7.24, and no system call by raw number** (cut 2026-12-24).
vani is a git dependency instead of a file copied into the repo, the agnos build
runs its smoke once instead of twice and says that it cannot play there instead
of quitting without a word, and CI now runs the fuzz target and both cross
builds. On Linux the game plays as 0.6.2 did: a scripted game of 195 frames
draws and sounds the same.
(Prior: 0.6.2 — code audit and repair sweep, 2026-11-08: lock delay bounded,
lock out ends the game, split arrow sequences, the aarch64 seed and framebuffer
seek, argument handling ([audit](../audit/2026-11-08-audit.md)); 0.6.1 — Cyrius
6.7.9 → 6.7.18 + every public function documented, 2026-11-08; 0.6.0 — Cyrius
6.6.20 → 6.7.9 + dependency refresh, taking the number M5 had reserved (M5 is
now v0.7.0), 2026-11-08; 0.5.5 — audio fix, the M4 path had been silent (now 48 kHz S16_LE stereo on an
explicit 32768-frame ring, silent rather than hung on a busy or refusing
device) + Cyrius 6.6.6 → 6.6.20, 2026-11-08; 0.5.4 — Cyrius 6.6.2 → 6.6.6 +
dependency refresh, 2026-09-26; 0.5.3 — Cyrius
6.3.5 → 6.6.2, Result value form,
2026-09-11; 0.5.2 — vani-core 0.9.6 → 0.9.9, 2026-07-04; 0.5.1 — Cyrius
6.2.2 → 6.3.5 + audio routed to card 1 device 0 via the `AudioDev` constants,
2026-06-29; 0.5.0 — M4 audio pass, 2026-06-14: square-wave synth + six SFX
cues routed to ALSA via vani's `audio_*` shim, its `core` profile vendored as a
single file (a git dependency since 0.6.3);
0.4.0 — M3 modern guideline layer; 0.3.0 — M2 progression; 0.2.2/0.2.1 —
input/geometry fixes; 0.2.0 — M1 playable core; 0.1.0 — scaffold.) The version
files are bumped to 0.6.3; the git tag is the user's to create.

- **DCE binary**: 62,368 B (x86_64, static, stripped), from 81,096 B at 0.6.2. Plain build, which is what a release ships: 158,504 B, from 183,496 B. aarch64 199,464 B (269,424), agnos 170,984 B (196,232). The drop is the toolchain's. vani 1.3.2 in place of 1.2.10 adds 4,096 B to the plain, DCE and agnos builds of these sources, and nothing to the aarch64 one.
- **Tests**: 369 assertions, 0 failed (340 at 0.6.2), on x86_64 and on aarch64 under qemu, and a real fuzz sweep. fmt + lint + vet clean, and `cyrius audit` exits 0 across fmt, lint, docs (0 undocumented public fns), tests and bench. The audit does not run the fuzz target, so CI has a step of its own for it. A new public fn needs its comment on the line directly above `fn`.
- **Benchmarks**: all four are faster than 0.6.2. Best of eight alternating runs on a heavily loaded machine, 0.6.2 → 0.6.3: piece_word 32 → 22 ns · board_collides 73 → 53 ns · board_clear_lines 284 → 267 ns · render_world 665 → 509 µs/frame. Read these as a comparison only: on a quiet machine 0.6.2 measured 25 / 51 / 174 ns and 376 µs (`bench-history.csv`), and 0.6.3 has no quiet run yet.
- **Security**: latest audit 0 CRIT/HIGH, 3 MED + 9 LOW, all fixed ([2026-11-08 audit](../audit/2026-11-08-audit.md)); earlier P(-1) pass [2026-05-26](../audit/2026-05-26-audit.md). M4 adds no external input surface (synth is pure; vani-core opens `/dev/snd` read-of-caps only on a real device).
- **Deps**: bare stdlib (ten modules) + **vani 1.3.2, `core` profile** (`[deps.vani]`, audio). sankoch / sigil are wired at M5.
- **Caveat**: the interactive loop + `/dev/fb0` present are confirmed running
  live on a real console (0.2.2). The M2/M3 *feel* layers and the M4 *audio*
  layer — SFX timing/mix as it lands during play — build + headless-test but
  want a console playtest to tune. (ALSA writes no longer stall the loop: the
  32768-frame ring holds any one frame's cues, and `audio_play` measured
  11–180 µs on the hardware.) Known tty limitation: a raw terminal has no
  key-release event, so DAS and soft-drop "hold" ride the kernel autorepeat
  stream (documented in `das.cyr`). In dev/CI (no console/framebuffer/sound)
  the simulation is proven by the 369 deterministic assertions + the seedable
  `<frames>` smoke (varies by seed; renders a valid 210×240 PPM); `audio_play`
  no-ops with no device, so the headless path never touches sound.

## Toolchain

- **Cyrius pin**: `6.7.24` (in `cyrius.cyml [package].cyrius`) — bumped from 6.7.18 at the 0.6.3 cut; the move itself needed no code changes. `lib/` is materialised by `cyrius deps`, not committed; `cyrius.lock` records the 32 resolved files (31 stdlib, one of them test-only, and vani-core), vani's commit, and a `cyrius 6.7.24` toolchain trailer.
- **`continue` in loop nests**: no longer a constraint on this pin. 6.6.20 fixes the miscompile 6.6.6 still had (a `continue` in the innermost `for` of a `for > while > for` nest) and removes the 8-`continue` cap that 6.6.3 added. polyomino's two `continue`s (`input_decode`) sit in a single un-nested `while` and were never affected. Do not pin below 6.6.20 without re-checking new nested `continue`s (see cyrius-doom's `docs/audit/2026-09-26-toolchain-6.6.6-nested-continue.md`).
- **History**: 6.7.18 at 0.6.1; 6.7.9 at 0.6.0; 6.6.20 at 0.5.5; 6.6.6 at 0.5.4; 6.6.2 at 0.5.3 (Result value form); 6.3.5 at 0.5.1 (the `bench` harness became a manual include, so `tests/cyrius-polyomino.bcyr` and `benches/polyomino.bcyr` `include "lib/bench.cyr"` explicitly); 6.2.2 at 0.4.0; 6.0.1 before that.

## Source

M1–M4 complete on the dev tip — the deterministic integer core + self-rolled
I/O + progression/feel + the modern guideline layer + audio, per
[ADR 0003](../adr/0003-self-rolled-primitives.md):

- `src/piece.cyr` — seven tetrominoes × four rotations, packed SRS cell geometry (pure)
- `src/board.cyr` — 10×20 grid: collision, lock, full-row detect, line-clear compaction; **`board_solid` corner probe for T-spin** (M3)
- `src/gravity.cyr` — per-level gravity curve (documented NES frames-per-cell table) + soft-drop / lock-delay constants (M2)
- `src/rng.cyr` — **seedable LCG + 7-bag Fisher-Yates shuffle** (M3, split out of `world.cyr`)
- `src/srs.cyr` — **Super Rotation System wall-kick tables** (JLSTZ + I, board-space; pure) (M3)
- `src/world.cyr` — state + step: spawn/top-out, move, **SRS rotate with kicks**, gravity, soft/**hard drop**, **hold**, **ghost (`world_ghost_y`)**, lock→clear→score→spawn with **T-spin/B2B/combo** (`world_tspin_kind`); real-time `world_tick` + `world_grounded`; upcoming-piece queue (`world_peek`/`world_draw_next`)
- `src/score.cyr` — base scoring (100/300/500/800 × level) + **T-spin `score_base`, `is_difficult` (B2B), `combo_bonus`** + level-per-10-lines (M3)
- `src/framebuf.cyr` / `src/render.cyr` — offscreen surface + flat-cell renderer (placeholder palette, ADR 0002) + **dim ghost piece** (M3) + PPM dump
- `src/hud.cyr` — 3x5 bitmap font (cyrius-bb pattern) + side-panel HUD (score/level/lines) + **multi-piece NEXT queue + HOLD slot** (M3)
- `src/synth.cyr` — **square-wave PCM synthesis** (48 kHz S16_LE stereo, L == R, decay envelope; pure) (M4; 8-bit mono through 0.5.4)
- `src/audio.cyr` — **SFX event→note map (`sfx_render`) + vani playback shell + mute** (M4); device half is best-effort, no-ops with no `/dev/snd`. Opens card 1 device 0 by default (`AudioDev` constants, 0.5.1) — the verified analog target, not card 0 (often no PCM). 48 kHz S16_LE stereo on an explicit 1024 × 32 = 32768-frame ring with silence-filled sw params; re-prepares on XRUN (`audio_write_recoverable`); a device that refuses the format stays closed (silent); a busy one (held by PipeWire or any other app) fails vani's open at once (vani ≥ 1.2.6), so the game runs silent instead of waiting on it
- vani's `core` profile (ALSA `audio_*` shim) — from `[deps.vani]`, resolved into `lib/vani-core.cyr`; not in `src/`
- `src/input.cyr` / `src/tick.cyr` / `src/present.cyr` — raw-tty input + decoder (now incl. **hard drop = space, hold = c, mute = m**), ~60 fps pacing, geometry-probed (`FBIOGET_{V,F}SCREENINFO`) integer-scaled + centred `/dev/fb0` blit
- `src/main.cyr` — interactive loop (tick model + DAS + hard drop + hold + HUD + **audio cues** + game-over screen + line-clear flash) + deterministic headless `<frames> [seed]` smoke

Planned: `src/save.cyr` (M5, sankoch + sigil).

## Tests

- `tests/cyrius-polyomino.tcyr` — **369 assertions, 0 failed** (340 at 0.6.2): piece, board, rng (LCG + 7-bag permutation/two-bag stream), world (move/SRS rotate/gravity/clear/top-out), SRS (decode/transitions/wall+floor kick/boxed-fail), hard drop, hold, scoring (combo/B2B/T-spin), world tick, gravity curve, DAS, score helpers, render (pixels + ghost), HUD (multi-queue/HOLD/layout), **synth (48 kHz waveform / ms→frames / decay / S16_LE byte order / L == R + amplitude bound / frame offsets)**, **audio (SFX frame counts for all seven cues / render-buffer + ring sizing / tone sample / XRUN-retry policy / a failed open is a null handle / mute toggle / no-device no-op)**, input (key decode incl. hard drop / hold / mute, split escape sequences, the game-over wait, argument validation), lock delay + lock out, present geometry + PPM dump, **raw mode and key reads on a pseudo-terminal, the length of a frame, and the scaled blit into a regular file** (0.6.3). Headless; no real framebuffer or sound card is opened.
- `tests/cyrius-polyomino.bcyr` — benchmark stub (no-op; `include`s `lib/bench.cyr` since 6.3.x; real benches at the P(-1) pass)
- `tests/cyrius-polyomino.fcyr` — random play checked against the world's invariants (cell conservation, no surviving full rows, piece never overlapping the stack, field ranges, replay determinism) + random bytes through the input decoder. Pass a seed count for a longer sweep.
- Playtest gate: the interactive loop + `/dev/fb0` present need a real Linux console (off the console it is verified up to the device: a scripted game on a pseudo-terminal, with a regular file as the framebuffer, draws the same 195 frames in 0.6.2 and 0.6.3).

## Dependencies

Direct (declared in `cyrius.cyml`): bare stdlib — `string, alloc, fmt, io, fs,
str, vec, syscalls, args, assert` ([ADR 0003](../adr/0003-self-rolled-primitives.md)).

External: **vani 1.3.2**, `core` profile (audio), a `[deps.vani]` git dependency
pinned by tag and, in `cyrius.lock`, by commit and hash. It was a file copied
into `vendor/` through 0.6.2, because a git dependency once pulled in vani's
whole tree and made the binary four times as large. That is no longer so: the
two ways give binaries of the same size, on 6.7.18 and on 6.7.24. Taking vani
from the stdlib instead (`lib/vani.cyr`, the full profile) would bring patra,
yukti and sakshi: 589,480 B plain, 78,752 B with `CYRIUS_DCE=1`.

Earmarked (commented out until their milestone): `sankoch` 2.10.2 + `sigil`
3.14.9 (M5 high-score save; the versions the pinned stdlib bundles).
Those bundled copies are an alternative to the git deps for M5 to weigh.

## Consumers

_None — this is a leaf binary (game)._

## Next

See [`roadmap.md`](roadmap.md). Immediate sequence:

1. **M2–M4 console playtest** — verify on a real Linux console that the M2/M3
   *feel* (speed ramp, lock delay, DAS, soft drop, SRS kicks, hold, hard drop,
   ghost, T-spin/B2B/combo scoring) and the M4 *audio* (the seven SFX cues
   landing in time, mix balance, mute) all feel right. Tune `gravity.cyr` /
   `das.cyr` / the SFX note tables accordingly. Cues queue rather than mix (a
   cue fired mid-fanfare waits for it); if that feels late in play, the next
   step is cyrius-doom's per-frame mixer.
   **Resolved in 0.5.5: "sound may never play."** Flagged at 0.5.4 from
   the code + codec caps, then confirmed with a silent hardware probe: the
   card-1 PCM answers `(11025, 1, 8)` with `-EINVAL` (it takes only S16_LE /
   S32_LE, 2 channels, ≥ 44.1 kHz). Fixed along with the XRUN that would have
   dropped every cue after the first, the 21 ms default ring that would have
   stalled the loop on long cues, and the stale-ring tails a deeper ring
   exposes — see the CHANGELOG's `[0.5.5]`. By-ear check on the dev box:
   _pending_. If the game is silent there, check whether something holds the
   PCM (`/proc/asound/card1/pcm0p/sub0/status` not `closed` — e.g. PipeWire
   playing another app's audio): a busy device is now skipped, not waited on.
   vani's open is checked against a FIFO (fails fast, blocking fd) but not yet
   on the card: the 0.5.5 through 0.6.2 build sessions had no device ACL
   (`-EACCES`), and 0.6.3 did not open it. That session drove a scripted game
   against a stand-in device: every cue it fired sent the same samples as 0.6.2.
2. **M5 — high-score persistence** (v0.7.0): `src/save.cyr` — top-10 table at
   `~/.cyrius-polyomino/scores.cyb`, sankoch-compressed + sigil-hashed, with
   tamper detection and a score-entry UI on a qualifying game-over.

Deferred (not blocking): M3's richer per-row line-clear animation (needs
splitting lock/detect/clear in `world.cyr`); M4's optional user `.ogg` music
slot from `~/.cyrius-polyomino/music/` (silent by default). The decoder it
waited for exists for Opus in Ogg; what is left is in the
[roadmap](roadmap.md).

Resolved at the 0.2.0 cut: benchmarks + CSV trail, P(-1) security audit (2 LOW
fixed), and the `CONTRIBUTING` / `CODE_OF_CONDUCT` / `SECURITY` root files
(`cyrius init` 6.0.1 does not emit these three — sourced from the cyrius-bb
template lineage and adapted).
