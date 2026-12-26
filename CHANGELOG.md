# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.6.3] - 2026-12-24

**Cyrius 6.7.24, and no system call by raw number.** On x86_64 Linux a scripted
game plays, draws and sounds as it did in 0.6.2. The repairs are in the agnos
build, the aarch64 build's warning, and CI.

### Fixed

- **The agnos build ran everything twice.** The program ended in the literal
  call 60, which is `exit` on Linux and `winsize` on agnos, so it went on past
  its last line and ran again: the headless smoke printed its result twice. It
  now ends in `SYS_EXIT`, as do the tests, the fuzz target and the benches.
- **The agnos build no longer pretends to play.** Started without arguments it
  exited 0 at the first frame without a word, because the literal call 0 that
  reads a key on Linux is `exit` there. This game draws and reads keys only
  through Linux's `/dev/fb0` and terminal ioctls. agnos has neither; it has
  framebuffer and keyboard calls of its own, which the game does not use. So
  this build cannot play there: it now says so, prints the usage and exits 2.
  Both were seen, and checked after the repair, by running the agnos build on
  Linux under mirshi, not on agnos itself.
- **No literal syscall numbers are left.** Keys, terminal modes, the
  framebuffer probe, the frame timer, the seed's clock and the sound card's
  software parameters go through the stdlib's `sys_*` calls. The aarch64 build
  loses its one warning, a local `SYS_NANOSLEEP` that overrode the stdlib's.
  This closes INFO-3 of the 2026-11-08 audit.
- **CI never ran the fuzz target.** The workflow said `cyrius audit` runs it; it
  does not. It has its own step now.
- **CI and release download the installer before they run it.** With
  `curl … | sh`, a failed download is an empty script that succeeds, and the job
  stopped later at `cyrius: not found`.

### Changed

- **Cyrius pin `6.7.18` → `6.7.24`.** `lib/` and `cyrius.lock` regenerated from
  an empty `lib/`: 28 → 32 files (`alloc_scope`, `mmap`, `bench`, `vani-core`).
- **vani `1.2.10` → `1.3.2`, now a `[deps.vani]` git dependency** on its `core`
  profile, pinned in `cyrius.lock` by commit and hash. The copy in `vendor/` is
  gone. It was there because a git dependency once pulled in vani's whole tree
  and made the binary four times as large; today both ways give a binary of the
  same size, on 6.7.18 as on 6.7.24. What the game asks of the sound card changes
  only after a failure: a refused configure is followed by one status query,
  before the fallback that lets the kernel pick the ring. A card opened as
  descriptor 0 is now closed on exit too.
- **CI builds for aarch64 and agnos** and fails on a compiler warning there. It
  also fails on a literal syscall number in `src/`, `tests/` or `benches/`.
- **Earmarked M5 deps** (still commented out): `sankoch` `2.8.9` → `2.10.2`,
  `sigil` `3.13.15` → `3.14.9`, the versions 6.7.24 bundles.
- **Smaller**: the plain build, which a release ships, 183,496 → **158,504 B**;
  with `CYRIUS_DCE=1` 81,096 → **62,368 B**; aarch64 269,424 → 199,464 B; agnos
  196,232 → 170,984 B. The toolchain does this. vani 1.3.2 takes some of it
  back: with 1.2.10 in its place the plain, DCE and agnos builds of this release
  are 4,096 B smaller each, and the aarch64 build is the same size.
- **Faster**: best of eight alternating runs of 0.6.2 and 0.6.3 on a heavily
  loaded machine, `piece_word` 32 → 22 ns, `board_collides` 73 → 53 ns,
  `board_clear_lines` 284 → 267 ns, `render_world` 665 → 509 µs/frame. No quiet
  run was taken, so these do not compare with earlier entries.
- **Docs**: `CLAUDE.md` and `CONTRIBUTING.md` said `var buf[N]` is always N
  bytes; at the top level of a file it is N × 8 (INFO-6 of the audit).
  `SECURITY.md` described argument handling from before 0.6.2 and did not list
  the 2026-11-08 audit. `CONTRIBUTING.md` named Cyrius 6.0.1 as the current pin.
  The roadmap's music item no longer waits for a decoder where the file is Opus.

### Added

- **29 assertions for code no test ran before**: raw mode entered, read and
  left on a pseudo-terminal, and refused when stdin is no terminal; the length
  of a frame, against 1/60 s; and the scaled, centred blit, into a regular file.

### Verified

- `cyrius test tests/cyrius-polyomino.tcyr`: **369 / 369** (340 before), also on
  aarch64 under qemu. Of 41 faults put into the terminal, timer and blit code on
  purpose, 38 make a test fail. Two of the others drop a check whose work the
  next lines do as well. The third ignores a terminal that answers the mode
  query and then refuses the change, a case no test sets up.
- **The two new CI checks fail on the 0.6.2 sources**: the cross build on the
  aarch64 warning, the syscall check on twelve lines.
- **The same game**: a scripted game on a pseudo-terminal, with a regular file
  as the framebuffer and a stand-in for the sound card, gives the same 195
  frames, the same sound samples and the same terminal modes on exit in 0.6.2
  and 0.6.3.
- **Determinism**: the headless smoke over five seed / frame pairs is
  byte-identical to 0.6.2, in plain and DCE builds.
- `cyrius fuzz`: clean. `cyrius audit`: exit 0. `cyrius fmt --check` and
  `cyrius lint`: clean. `cyrius vet`: 16 deps, 0 untrusted, 0 missing. Builds
  for x86_64, `--aarch64` and `--agnos` with no warnings.
- **Not exercised**: a real framebuffer picture, the sound card, and agnos
  itself. The by-ear check is still pending a console session.

## [0.6.2] - 2026-11-08

**Code audit and repair sweep.** The whole codebase read against the project's
rules and the documented mechanics, with each defect reproduced before it was
fixed. Full findings in
[`docs/audit/2026-11-08-audit.md`](docs/audit/2026-11-08-audit.md). No toolchain
or dependency changes. Two game rules change at the edges of play: lock delay
is properly bounded, and a piece locking wholly above the well ends the game.

### Fixed

- **A piece can no longer be held up forever.** The lock-reset budget and timer
  refilled whenever the piece was airborne, so kicking up and falling back onto
  the same row restarted them; a T survived 2,000,000 frames that way. Now only
  a new lowest row refills the budget, every move or rotate after touchdown
  spends it, the timer pauses in the air instead of restarting, and a spent
  budget locks on landing. That sequence now locks in 432 frames.
- **A split arrow key no longer quits the game.** A read ending inside `ESC [ x`
  was taken for a lone ESC. The new pure `input_decode` waits for the rest; a
  real ESC still quits.
- **aarch64**: the seed used `syscall(201)`, which is `listen` there, so every
  game dealt the same pieces, and `syscall(8)` is not `lseek`, which broke the
  framebuffer blit. Now `clock_gettime` and stdlib `sys_lseek`.
- **Lock out.** A piece kicked wholly above the well locked with all four cells
  discarded and play continued. It now ends the game.
- **No hang without a terminal.** `wait_key` spun forever on top-out when stdin
  was not a tty.
- **The game-over screen stays up.** A key still held at top-out dismissed it
  at once; a 45-frame grace window now ignores keys.
- **Ctrl-C quits.** Raw mode turns signals off, and byte 3 was unmapped.
- **Framebuffer probing.** `fb_present_open` ignored its ioctl results, assumed
  32 bpp, and computed negative offsets on a too-small screen. Any of those now
  leaves the framebuffer unavailable rather than drawing garbage.
- `input_init` checks `TCSETS`. The PPM dump truncates an existing file and
  reports a failed write; the headless smoke exits 1 when it could not write.
- **Arguments are validated.** Non-numeric text was read as 0, so `--help` ran a
  0-frame smoke and overwrote the PPM. Bad usage now prints help and exits 2.
- **Trademarked name removed** from an enum, comments, test labels and two docs
  (ADR 0001): the four-line cue is now `SFX_QUAD`.

### Changed

- **The fuzz target is real.** `tests/cyrius-polyomino.fcyr` was an empty stub;
  it now plays random games against the world's invariants (cell conservation,
  no surviving full rows, no overlap, field ranges, replay determinism) and
  feeds random bytes to the input decoder.
- **CI** takes the installer from the pinned tag instead of `main`, runs
  `cyrius deps --verify` and `cyrius audit`, and fails on the trademarked name.
- Removed `world_soft_drop`: no callers, no tests, and it locked instantly,
  unlike the real soft drop.
- Corrected stale comments (`das.cyr`, `piece.cyr`, `srs.cyr`, `hud.cyr`,
  `world.cyr`) and the README status. `docs/standards/srs-rotation.md` documents
  lock delay, top-out, and the no-hidden-rows deviation.

### Verified

- `cyrius test tests/cyrius-polyomino.tcyr`: **340 / 340** (277 before), also on
  aarch64 under qemu. Every repair was broken on purpose to confirm a test
  fails: 18 mutations, all caught.
- **Fuzz**: clean over 8,000 seeds (16,000 games), and over its default sweep
  with `CYRIUS_BOUNDS=1 CYRIUS_POISON=1`.
- **End to end**: the real game driven through a pseudo-terminal, ten checks
  including quit keys, split sequences, the game-over wait and terminal modes
  restored on exit.
- **Determinism**: the headless smoke over five seed / frame pairs is
  byte-identical to 0.6.1, in plain and DCE builds.
- `cyrius audit`: exit 0. `cyrius lint` and `--strict`, `cyrius fmt --check`:
  clean. `cyrius vet`: 17 deps, 0 missing. Builds for x86_64, `--aarch64` and
  `--agnos`. `CYRIUS_DCE=1`: 80,832 → **81,096 B**. Bench over 4 interleaved
  pairs: flat.
- **Not exercised**: a real framebuffer blit and the sound card, so the
  busy-device and by-ear checks are still pending a console session.

## [0.6.1] - 2026-11-08

**Toolchain bump to Cyrius 6.7.18, and every public function documented.** The
game plays exactly as 0.6.0 did, which the cross-toolchain determinism
fingerprints below confirm. `cyrius audit` now exits 0.

### Changed

- **Cyrius pin `6.7.9` → `6.7.18`.** `lib/` and `cyrius.lock` regenerated from a
  clean `rm -rf lib` + `cyrius deps` — 28 files, the same set as 0.6.0,
  `deps --verify` 28 / 0. No code edits needed.
- **Earmarked M5 deps moved to their latest releases** (still commented out):
  `sankoch` `2.8.3` → `2.8.9`, `sigil` `3.13.11` → `3.13.15`. These are also the
  versions 6.7.18 bundles.
- **`vani-core` stays at `1.2.10`**: already vani's latest release and the one
  6.7.18 bundles, so `vendor/vani-core.cyr` is untouched.
- **Doc comments on all 81 public functions `cyrius audit` flagged** — 51 in
  `src/`, 30 in `tests/` and `benches/`. A public function counts as documented
  when a comment sits on the line directly above its `fn`. Comments only: no
  code changed.
- `docs/development/state.md` and `vendor/README.md` refreshed.

### Verified

- `cyrius build`: clean, no warnings. `CYRIUS_DCE=1`: 80,808 → **80,832 B**
  x86_64 static ELF. Plain build 175,016 → 179,136 B.
- `cyrius test tests/cyrius-polyomino.tcyr`: **277 / 277**.
- **Determinism across the bump:** the headless smoke over five seed / frame
  pairs prints identical score / lines / level / state / cells and writes
  byte-identical PPMs under 6.7.9 and 6.7.18, in plain and DCE builds alike.
- **The doc pass changed no code:** the `src` / `tests` / `benches` diff is 81
  added lines, every one a comment, and 0 removed. The plain, DCE, `--aarch64`,
  `--agnos`, test, fuzz and bench builds are each byte-identical before and
  after it.
- `cyrius audit`: **exit 0**, with fmt, lint, docs (0 undocumented), tests and
  bench all passing. `cyrius lint` (CI's hard-gate form) and `cyrius fmt
  --check`: clean. `cyrius vet`: 17 deps, 0 missing, 1 untrusted (the vendored
  vani-core).
- Bench over 4 interleaved pairs, same machine: flat. 6.7.9 → 6.7.18:
  `piece_word` 25 → 24–25 ns, `board_collides` 53 → 52–53 ns,
  `board_clear_lines` 183–184 → 182–184 ns, `render_world` 388–393 → 387–392
  µs/frame.
- **vani's open, against a FIFO** (`_audio_open_pcm` built on 6.7.18): no reader
  returns `-ENXIO` at once; with a reader the fd comes back write-only with
  `O_NONBLOCK` cleared and `FD_CLOEXEC` set. **Not exercised on the sound card:**
  the build session's device ACL refused the node (`-EACCES`), where `audio_init`
  returned in 63 µs with `audio_dev` 0. The busy-device and by-ear checks are
  still pending a console session.

## [0.6.0] - 2026-11-08

**Toolchain bump to Cyrius 6.7.9 + dependency refresh.** The first pin on the
6.7.x minor. No source changes: the game plays exactly as 0.5.5 did, which the
cross-toolchain determinism fingerprints below confirm. This cut takes the
number the roadmap had reserved for M5 high-score persistence; M5 moves to
v0.7.0, and M6 stays v0.9.0.

### Changed

- **Cyrius pin `6.6.20` → `6.7.9`.** `lib/` and `cyrius.lock` regenerated from a
  clean `rm -rf lib` + `cyrius deps` — 28 files, the same set as 0.5.5,
  `deps --verify` 28 / 0. No source edits needed.
- **Re-vendored `vani-core` `1.2.9` → `1.2.10`** (`vendor/vani-core.cyr`) — the
  release the 6.7.9 stdlib bundles, byte-identical to vani's
  `dist/vani-core.cyr` at tag `1.2.10`. The one functional change is that the
  PCM is opened `O_CLOEXEC`, so a spawned child cannot inherit it; polyomino
  spawns no children, so it has no effect here.
- **Earmarked M5 deps moved to the releases 6.7.9 bundles** (still commented
  out): `sankoch` `2.8.1` → `2.8.3`, `sigil` `3.13.10` → `3.13.11`.
- `docs/development/roadmap.md` (M5 → v0.7.0), `docs/development/state.md` and
  `vendor/README.md` refreshed.

### Verified

- `cyrius build`: clean, no warnings. `CYRIUS_DCE=1` **80,808 B** and plain
  175,016 B, both unchanged: the code segment grew 24 B (+8 B toolchain, +16 B
  vani-core) and the page-aligned data segment absorbs it.
- `cyrius test tests/cyrius-polyomino.tcyr`: **277 / 277**.
- **Determinism across the bump:** the headless smoke over five seed / frame
  pairs prints identical score / lines / level / state / cells and writes
  byte-identical PPMs under 6.6.20 + vani 1.2.9 and 6.7.9 + vani 1.2.10, in
  plain and DCE builds alike.
- `cyrius lint` (CI's hard-gate form, all of `src/`) and `cyrius fmt --check`
  (src, tests, benches): clean. `cyrius vet`: 17 deps, 0 missing, 1 untrusted
  (the vendored vani-core). Builds for x86_64, `--aarch64` and `--agnos`; bench
  + fuzz stubs build and run.
- Bench over 4 interleaved pairs, same machine: flat. 6.6.20 → 6.7.9:
  `piece_word` 24–25 → 24 ns, `board_collides` 51 → 50–52 ns,
  `board_clear_lines` 174–176 → 174–180 ns, `render_world` 377–380 → 376–378
  µs/frame.
- **vani's open, against a FIFO** (`_audio_open_pcm` built on 6.7.9): no reader
  returns `-ENXIO` at once; with a reader the fd comes back write-only with
  `O_NONBLOCK` cleared and `FD_CLOEXEC` set. **Not exercised on the sound card:**
  the build session's device ACL refused the node (`-EACCES`), where `audio_init`
  returned in 64 µs with `audio_dev` 0. The busy-device and by-ear checks are
  still pending a console session.

## [0.5.5] - 2026-11-08

**Sound actually plays, and the toolchain moves to Cyrius 6.6.20.** The audio
work below is the only change to how the game behaves; the toolchain and
dependency bump leaves it as it was, which the cross-toolchain determinism
fingerprints under *Verified* confirm. (0.6.0 stays reserved for the M5
high-score milestone.)

**The audio fix.** Hardware probing on the dev box (card 1, the ALC897)
confirmed the M4 audio path has been silent since 0.5.0, behind unchecked
return values. The fix renders in the device's own format, keeps the stream
recoverable between cues, and fails silent rather than broken — or hung.

### Fixed

- **A format the device accepts.** `audio_init` asked the raw `hw:1,0` PCM for
  11025 Hz mono 8-bit, but the codec takes only S16_LE / S32_LE, exactly 2
  channels, at 44.1 kHz and up, and a raw hw PCM does no conversion:
  `HW_PARAMS` returned `-EINVAL`, and with its return unchecked every later
  write failed silently. `synth.cyr` now renders **48 kHz S16_LE interleaved
  stereo** (L == R), programmed via vani's explicit-format
  `audio_set_params_fmt(…, SND_PCM_FORMAT_S16_LE, …)` — same square wave +
  linear decay, still integer-only and deterministic; `SYNTH_AMP` 40 → 10240
  keeps the same fraction of full scale. This also retires a latent sign bug:
  the synth wrote *unsigned* 8-bit (silence = 128) while vani's `bits = 8`
  programs *signed* S8.
- **Every cue after the first.** The ring is fed only on events, so each cue
  ends with it running dry and the kernel stops the stream (XRUN — the default
  `stop_threshold` is the buffer size); every later write got `-EPIPE` until a
  PREPARE nothing issued. `audio_play` now re-prepares and retries once on
  `-EPIPE` / `-ESTRPIPE` (the policy is the pure, tested
  `audio_write_recoverable`). On the hardware, every cue after the first takes
  that path.
- **No loop stalls on long cues.** Left to pick, the kernel gives this codec a
  1024-frame (21 ms) ring, so the blocking write of the 240 ms fanfare would
  hold the 60 fps loop ~220 ms. The ring is now explicit: 32 periods × 1024
  frames = 32768 frames (~683 ms; HD-Audio caps periods at 32) — deeper than
  the worst one-frame burst (quad + level-up, 18240 frames). Measured:
  `audio_play` returns in 11–180 µs, re-prepare included.
- **No stale-ring tails.** With 1024-frame periods the kernel notices an
  underrun only at the next period interrupt, so after each cue the DMA played
  up to 21 ms of whatever an earlier cue left in the ring (measured: 353
  frames past the end of a rotate tick before the stop). `audio_init` now sets
  sw params with `silence_threshold = silence_size = buffer`, so the kernel
  keeps the ring past the queued audio zeroed. vani's `audio_set_sw_params`
  pins both silence fields to 0, so `audio_set_sw_silence` issues the ioctl on
  vani's handle with vani-core's own `AlsaSwParamsLayout` (`#ifdef`'d to a
  no-op on agnos, where the kernel owns the ring — as vani's own is).
- **Fail silent, never unconfigured.** `audio_init` checks HW_PARAMS and
  PREPARE. A device that refuses the ring shape falls back to kernel-chosen
  period / buffer (sound plays; long cues can stall the loop; no silence
  fill); one that refuses the format — or the prepare — is closed and
  `audio_dev` stays 0, so no write reaches an unconfigured PCM.
- **No startup hang on a busy device.** vani through 1.2.5 opened the PCM
  `O_WRONLY` without `O_NONBLOCK`, and the kernel's `snd_pcm_open` answers a
  busy PCM by sleeping until the holder closes it. Card 1's analog PCM has one
  subdevice, so any holder made it busy — PipeWire / wireplumber (which get the
  device ACL with the console session) or any other app — and the game hung
  before its first frame instead of running silent. vani 1.2.6 made that open
  fail at once, and this cut's re-vendor picks it up (see *Changed*):
  `audio_open_playback` returns 0 on `-EBUSY` as on `-ENOENT` / `-EACCES`, and
  `audio_init` leaves `audio_dev` 0. An interim guard during development
  (`audio_probe_playback`, a non-blocking open-and-close ahead of vani's open)
  was removed before this release, which also closes its reopen race.

### Changed

- **Cyrius pin `6.6.6` → `6.6.20`.** `lib/` and `cyrius.lock` regenerated from a
  clean `rm -rf lib` + `cyrius deps` — 28 files (new: `lib/poison.cyr`),
  `deps --verify` 28 / 0. No source edits needed. 6.6.20 fixes the
  `for > while > for` `continue` miscompile that 6.6.6 still had and removes the
  8-`continue` cap; neither could reach polyomino, whose only `continue` is in
  `input_poll`'s single, un-nested `while`.
- **Re-vendored `vani-core` `1.2.5` → `1.2.9`** (`vendor/vani-core.cyr`) — the
  release the 6.6.20 stdlib bundles, deliberately not vani's newest (1.2.10);
  byte-identical to vani's `dist/vani-core.cyr` at tag `1.2.9`. Every name
  polyomino uses is unchanged. One behaviour change reaches it: since vani
  1.2.6 `audio_open_playback` fails at once on a busy PCM instead of sleeping,
  then hands back a blocking fd, which is now what keeps a busy device from
  hanging startup. The rest is an internal `_audio_ioctl` wrapper (same syscall
  on Linux) and a `# Requires` include block naming `syscalls` / `alloc` /
  `string`, all already in the manifest.
- **Earmarked M5 deps moved to the releases 6.6.20 bundles** (still commented
  out): `sankoch` `2.8.0` → `2.8.1`, `sigil` `3.13.2` → `3.13.10`. The manifest
  had tracked each repo's newest tag; it now tracks the bundled ones.
- `vendor/README.md` provenance and `docs/development/state.md` refreshed.
- **Render buffer `SFX_MAX_BYTES` 4096 → 65536** (new `SFX_MAX_FRAMES` 16384),
  sized for the longest cue at 48 kHz S16 stereo (the 320 ms top-out sting,
  61,440 B). Still heap-allocated, so the CI gate against ≥ 64 KB stack
  buffers is unaffected; the tests `alloc` theirs too.
- **Frames, not bytes.** `synth_samples_for_ms` → `synth_frames_for_ms`;
  `synth_square` / `sfx_render` offsets and counts are frames (4 bytes each),
  the unit `audio_write` takes.
- `audio.cyr`'s header said vani's `audio_*` symbols come from a
  `[deps.vani]` module; they come from `vendor/vani-core.cyr`, which
  `src/main.cyr` and the test suite include explicitly before `synth.cyr`.
  `vendor/README.md` now lists the vani calls polyomino makes.

### Verified

The toolchain and dependency bump (6.6.6 + vani 1.2.5 → 6.6.20 + vani 1.2.9):

- `cyrius build`: clean, no warnings. `CYRIUS_DCE=1`: 75,376 → **80,808 B**
  x86_64 static ELF (+5,416 B toolchain, +16 B vani-core). Plain build
  153,200 → 175,016 B. Dropping the interim probe shrinks the code segment
  256 B but not the file, whose data segment stays page-aligned.
- `cyrius test tests/cyrius-polyomino.tcyr`: **277 / 277**. The two assertions
  that covered the probe now cover `audio_open_playback` returning null for an
  absent PCM and an unencodable card; mutating either return fails exactly its
  assertion.
- **Determinism across the bump:** the headless smoke over five seed / frame
  pairs prints identical score / lines / level / state / cells and writes
  byte-identical PPMs under both toolchains, in plain and DCE builds alike.
- `cyrius lint` (CI's hard-gate form, all of `src/`) and `cyrius fmt --check`
  (src, tests, benches): clean. `cyrius vet`: 17 deps, 0 missing, 1 untrusted
  (the vendored vani-core, as on 6.6.6). Builds for x86_64, `--aarch64` and
  `--agnos`; bench + fuzz stubs build and run.
- Bench over 4 interleaved pairs, same machine: flat. 6.6.6 → 6.6.20:
  `piece_word` 24 → 24–25 ns, `board_collides` 49–51 → 49–50 ns,
  `board_clear_lines` 172–177 → 171–175 ns (one 234 ns outlier on 6.6.6),
  `render_world` 369–393 → 367–376 µs/frame.
- **vani's new open, against a FIFO** (`_audio_open_pcm` built on 6.6.20): no
  reader returns `-ENXIO` at once instead of sleeping; with a reader the fd comes
  back write-only with `O_NONBLOCK` cleared. **Not exercised on the sound card:**
  the build session's device ACL refused the node (`-EACCES`, the same with the
  vani 1.2.5 control), so the busy-device and mechanics checks below were not
  repeated on 1.2.9. That refusal does exercise the failure path: `audio_init`,
  through vani's open alone, returned in 63 µs with `audio_dev` 0.

The audio fix, on 6.6.6 + vani 1.2.5, with the interim busy-device probe:

- **Silent hardware probe** (card 1, no PCM written): `audio_set_params(11025,
  1, 8)` → `-22`; `(48000, 2, 16)` → `0`. `HW_REFINE`: formats S16_LE + S32_LE
  only, channels 2..2, rate 44100..192000 (22050 refused); the kernel's own
  pick is period 32 / buffer 1024.
- **Mechanics run** (all-zero PCM through the real `audio_init` and
  `audio_play`'s write/recover path): negotiated 48000 / S16_LE / 2, period
  1024, buffer 32768, silence 32768 / 32768; all 22 cues landed in full.
- **Busy-device check** (card 1, kernel 7.2.6; a holder process keeps the
  PCM open, unconfigured — `subdevices_avail: 0`; silent, the harness writes
  only all-zero PCM): without the probe, `audio_init` never returned — killed
  after 5 s, still blocked in `snd_pcm_open` on `open(…, O_WRONLY)`. With it,
  `audio_init` returned in 6 µs with `audio_dev == 0` (the probe's open got
  `-EBUSY`). Holder gone: the device opens, and a 576-frame write lands, as
  before. The probe's extra open costs nothing measurable: `audio_init` on a
  free, warm device is 116–129 µs without it and 117–133 µs with it.
- **Listening test**: _pending the console playtest._
- `cyrius test tests/cyrius-polyomino.tcyr`: **277 / 277** (was 253; the
  synth/audio groups went 17 → 41 assertions — 48 kHz values, S16_LE byte
  order, L == R, amplitude bound, buffer and ring sizing, retry policy, and
  the probe failing closed on an absent PCM or an unencodable card). Five
  targeted mutations (inverted R channel, unsigned silence, byte-swapped
  samples, a dropped `-ESTRPIPE` retry, a halved ring) each fail the suite,
  as do an inverted probe fd check and an always-free probe. Dropping
  `O_NONBLOCK` from the probe passes it — a busy PCM needs hardware, so the
  busy-device check above is that property's gate.
- Headless smoke: output and PPMs byte-identical to 0.5.4 over six seed /
  frame pairs (audio is off the headless path), and to the pre-probe tree
  over four more.
- `cyrius lint` (CI's hard-gate form, all of `src/`) and `cyrius fmt --check`:
  clean. `CYRIUS_DCE=1`: 75,328 → 75,376 B. Builds for x86_64, `--aarch64` and
  `--agnos` (as 0.5.4 did).

## [0.5.4] - 2026-09-26

**Toolchain bump to Cyrius 6.6.6 + dependency refresh.** No source changes:
the game plays exactly as 0.5.3 did, which the cross-toolchain determinism
fingerprints below confirm. (0.6.0 stays reserved for the M5 high-score
milestone.)

### Changed

- **Cyrius pin `6.6.2` → `6.6.6`.** `lib/` and `cyrius.lock` regenerated from a
  clean `rm -rf lib` + `cyrius deps` — 27 files, `deps --verify` 27 / 0. 6.6.6
  writes the lock sorted with a `cyrius 6.6.6` toolchain trailer, drops the stale
  `sakshi` / `yukti` / `patra` / `vani-core` rows left from 0.5.0's short-lived
  `[deps.vani]` git dep, and adds `alloc_cx.cyr` (the allocator peer for the new
  cx bytecode target). No source edits needed. The nested-loop `continue`
  miscompile fixed in 6.6.3 (and the one `for > while > for` shape 6.6.6 still
  gets wrong) cannot reach polyomino: its only `continue` is in `input_poll`'s
  single, un-nested `while`.
- **Re-vendored `vani-core` `0.9.9` → `1.2.5`** (`vendor/vani-core.cyr`) — vani's
  latest release, and the one the 6.6.6 stdlib bundles. For the six `audio_*`
  calls polyomino makes it is hardening only: null-handle guards, an idempotent
  `audio_close`, UAPI-correct `HW_PARAM` numbering (never reached the wire —
  every use site subtracts the same base), and an S24_LE frame-stride fix
  (polyomino writes 8-bit, so bytes == frames still). `audio_open_playback`
  still returns 0 on failure. vani 1.2.3's Result value-form break is confined
  to the `vani_*` layer, which polyomino never calls. The core profile now needs
  only `syscalls` / `string` / `alloc` from the stdlib.
- **Earmarked M5 deps re-pointed at their latest releases** (still commented
  out): `sankoch` `2.1.0` → `2.8.0`, `sigil` `2.9.3` → `3.13.2`. The manifest
  now notes that the 6.6.6 stdlib also bundles both (sankoch 2.8.0, sigil
  3.12.18) as an alternative for M5 to weigh.
- `docs/development/state.md` refreshed (it had stalled at 0.5.1);
  `vendor/README.md` provenance updated.

### Verified

- `cyrius build`: clean, no warnings. `CYRIUS_DCE=1`: **75,328 B** x86_64 static
  ELF (0.5.3 on 6.6.2: 75,072 B — +192 B toolchain, +64 B vani guards). Plain
  build 144,704 → 153,152 B.
- `cyrius test tests/cyrius-polyomino.tcyr`: **253 / 253**.
- **Determinism across the bump:** the headless smoke (`<frames> [seed]`) over
  8 seed/frame combinations prints identical score / lines / level / state /
  cells and writes byte-identical PPMs under 6.6.2 + vani 0.9.9 and 6.6.6 +
  vani 1.2.5, in plain and DCE builds alike.
- `cyrius lint` (CI's hard-gate form, all of `src/`) and `cyrius fmt --check`
  (src, tests, benches): clean. `cyrius vet`: 17 deps, 0 missing.
- Bench + fuzz stub build and run. Bench over 3 interleaved pairs, same machine:
  `piece_word` 22–23 → 24 ns and `board_collides` 49 → 51 ns (consistent in
  every pair, so a real compiler-side cost — the source is unchanged);
  `board_clear_lines` (~177 ns) and `render_world` (~381 µs/frame) are flat
  within noise. `scripts/bench-history.sh` still parses 6.6.6's bench output
  (the new `[per op in ps …]` sub-lines don't match its grep).

## [0.5.3] - 2026-09-11

### Changed

- **Toolchain `6.3.5` → `6.6.2`.** Migrated to the `Result` value form:
  1 first-party file(s) changed. Every surface re-verified — build, tests, and any
  bench/fuzz/distlib target the repo ships.


## [0.5.2] - 2026-07-04

### Changed

- **Re-vendored `vani-core` 0.9.6 → 0.9.9** (`vendor/vani-core.cyr`). Currency bump —
  0.9.9 adds the agnos `#ifdef` branches (compiled out on the host build) and is
  stdlib-folded (cyrius 6.4.3). No functional change on the host audio path.

## [0.5.1] - 2026-06-29

**Toolchain bump to Cyrius 6.3.5 + audio card-routing fix.** (Patch — 0.6.0 is
reserved for the M5 high-score milestone.) Pins Cyrius
`6.2.2 → 6.3.5` (clears the pin-drift warning) and refreshes the vendored
vani-core to 0.9.6. Audio now defaults to the verified analog card instead of
card 0 device 0, which frequently has no PCM endpoint (left sound silent).
253 assertions green; lint clean.

### Fixed
- **Audio routes to a playable card.** `audio_init` opened
  `audio_open_playback(0, 0)`, but card 0 device 0 often has no PCM endpoint,
  leaving sound silently degraded. The default is now card 1 device 0 (vani's
  verified ALC897 analog target) via editable `AudioDev` constants
  (`AUDIO_CARD` / `AUDIO_DEVICE`); the no-device silent-degrade path is unchanged.

### Changed
- **Cyrius pin `6.2.2` → `6.3.5`** — clears the build-time pin-drift warning.
  polyomino's minimal stdlib (no sigil / thread_local) needs no other dep edits.
- **Vendored vani-core `0.9.5` → `0.9.6`** (`vendor/vani-core.cyr`) — header-only
  refresh; the `audio_*` core API is byte-identical, no call-site changes.
- **Bench harness**: `tests/cyrius-polyomino.bcyr` now `include "lib/bench.cyr"`
  explicitly — the harness became a manual-include module at 6.3.x (it was
  auto-prepended by `cyrius bench` before).

### Verified
- `CYRIUS_DCE=1 cyrius build`: clean, 137,032 B x86_64 ELF (no pin-drift).
- `cyrius test tests/cyrius-polyomino.tcyr`: **253 / 253** pass.
- `cyrius bench` (noop) + fuzz build: clean under 6.3.5.
- `cyrius lint` + `cyrius fmt`: clean across changed files.

## [0.5.0] - 2026-06-14

**M4 — audio pass.** Era-spirit sound effects on the proven core: original
square-wave synthesis (ADR 0002 — no sampled audio, no canonical theme tune)
routed to ALSA through vani. The synthesis and event mapping are pure integer
PCM, headless-tested (253 assertions, up from 235); the device routing is
best-effort and silent without a sound card (CI / no `/dev/snd`), the way
`present.cyr` fronts the framebuffer. Sound is inherently playtest-gated.

### Added
- **`synth.cyr` — square-wave tone synthesis.** Pure 8-bit mono PCM at
  11025 Hz: `synth_square` renders a frequency for N samples with a linear
  decay envelope (chiptone fade, no click). Deterministic, no float, no I/O —
  assertable sample-by-sample.
- **`audio.cyr` — SFX events + vani playback.** `sfx_render` maps a game
  event to a short note sequence (the six cues: move/rotate blip, soft-lock
  thud, line-clear chime, quad-clear fanfare, level-up cue, top-out sting) in
  an original frequency set (ADR 0002). The device shell (`audio_init` /
  `audio_play` / `audio_shutdown`) drives vani's `audio_*` ALSA API; it
  no-ops cleanly with no device or when muted.
- **Mute toggle** — `m` key (`ACT_MUTE` / `audio_toggle_mute`).
- **Audio wired into the loop** — move/rotate blips on a successful
  move/rotate; lock/clear/quad cues distinguished after a hard drop or
  gravity lock (clear count, or a board-cell gain for a clear-less lock);
  level-up cue on a level tick; top-out sting on game over.

### Changed
- **vani vendored as a single file** at `vendor/vani-core.cyr` (the playback
  `core` profile) rather than a `[deps.vani]` git dependency. The git dep
  drags vani's whole manifest tree (patra ~160 KB + yukti ~211 KB + sakshi)
  into the link — DCE can't prune vendored modules, so it bloated the binary
  ~4× (488 KB → 136 KB once vendored). `vani-core` is self-contained (raw
  ALSA over syscalls), so the stdlib list stays the lean ten. Provenance +
  refresh steps in `vendor/README.md`.

## [0.4.0] - 2026-06-14

**M3 — modern guideline layer.** Layers the modern "feel" features on top of
the proven classic core: SRS rotation with wall kicks, a 7-bag randomiser,
hold, ghost, hard drop, a multi-piece NEXT queue, and the full guideline
scoring extensions (back-to-back, combo, T-spin). The simulation stays a
pure, deterministic integer core — every new mechanic is headless-tested
(235 assertions, up from 160); the replay/seed invariant still holds with
the 7-bag seeded. fmt + lint + vet clean. DCE binary 112,216 B (+12,144 vs
0.3.0). The render items (ghost, NEXT queue, HOLD slot) build and pixel-test
headless but still want a console playtest for *feel*.

### Added
- **`srs.cyr` — Super Rotation System wall kicks.** The documented SRS kick
  tables (a shared J/L/S/T/Z table + a distinct I table; O never kicks),
  stored already converted to the engine's row-down +y. `world_rotate` now
  tries the five kick offsets in order and commits the first that fits, so
  rotations slide off walls and floors per the guideline. Cited per
  [ADR 0001](docs/adr/0001-original-puzzle-from-observation.md);
  reference pinned in [`docs/standards/srs-rotation.md`](docs/standards/srs-rotation.md).
- **`rng.cyr` — seedable 7-bag randomiser.** Split the LCG out of `world.cyr`
  and added a Fisher-Yates bag shuffle (`rng_fill_bag`): every 7-piece window
  contains each tetromino once. The world holds an upcoming-piece queue
  (`world_peek` / `world_draw_next`) topped up a bag at a time, giving the
  multi-piece preview its lookahead. Still fully seedable + deterministic.
- **Hold piece (`world_hold`).** Stash the active piece and bring out the
  held one (or a fresh queue piece), once per drop; a placed piece re-arms
  hold. Bound to `c`.
- **Ghost piece.** `world_ghost_y` projects the hard-drop landing row;
  `render.cyr` draws the landing shadow dim behind the active piece.
- **Hard drop (`world_hard_drop`).** Slams the piece to its landing row,
  scores two points per cell, and locks immediately. Bound to space.
- **Multi-piece NEXT queue + HOLD slot in the HUD.** `hud.cyr` reads the
  upcoming queue (`HUD_PREVIEW_COUNT` pieces) and renders the held piece.
- **Scoring extensions (`score.cyr` + `world_lock_sequence`).** T-spin-aware
  base scoring (`score_base`: mini 100/200/400, proper 400/800/1200/1600),
  back-to-back +50% on consecutive difficult clears (`is_difficult`), and
  combo bonus (`combo_bonus`, 50 × combo × level). T-spin detection is the
  documented 3-corner rule (`world_tspin_kind` + `board_solid`), mini vs
  proper by the front-corner rule with the outermost SRS kick promoting.

### Changed
- **Controls remapped for the new actions.** Space is now hard drop (was soft
  drop); soft drop stays on `s` / down-arrow; `c` holds. Decoder is
  unit-tested.
- **`world.cyr` struct grew** for the bag queue, hold slot, and
  rotation/back-to-back/combo/T-spin tracking; the deterministic mutators
  remain timing-free. The single `WO_NEXT` slot was replaced by the queue.
- **Toolchain pin bumped 6.0.1 → 6.2.2** (`cyrius.cyml [package].cyrius`),
  clearing the long-standing pin↔wrapper drift warning.
- **CI/release workflows repaired** to install the toolchain via the upstream
  `install.sh` (reads the pin from `cyrius.cyml`, lays out the versioned
  `~/.cyrius/versions/<v>/` tree that `cyrius deps` resolves from) instead of
  a manual flat tarball copy; lint is now a hard gate (any `warn` fails CI).
- **`lib/` is no longer committed** — the resolved stdlib snapshot is
  gitignored and materialised by `cyrius deps` from the version-pinned
  toolchain, so the repo can't carry a stale copy (removed 81 vendored files;
  the `cwd ./lib/ shadows version-pinned …` note no longer fires).

## [0.3.0] - 2026-06-03

**M2 — progression & feel.** Turns the playable core into a game with a
difficulty curve and modern input feel, now that the interactive loop is
confirmed running live (0.2.2). The simulation stays a pure, deterministic
integer core — all new timing logic lives in headless-testable modules and
is proven by unit tests (160 assertions, up from 121). The render/feel
items (HUD layout, next preview, game-over screen, line-clear flash) build
and pixel-test headless but still want a console playtest for *feel*.

### Added
- **`gravity.cyr` — per-level gravity curve.** `gravity_frames(level)`
  implements the documented classic NES-era frames-per-cell table (48
  frames/cell at level 0 tightening to 1 at level 29+), the public
  reference curve cited per [ADR 0001](docs/adr/0001-original-puzzle-from-observation.md).
  Plus soft-drop cadence + lock-delay constants.
- **Frame-tick model + lock delay (`world.cyr`).** New `world_tick(wd, soft)`
  is the loop's heartbeat: gravity falls on its own per-level schedule and a
  grounded piece commits only after a `LOCK_DELAY_FRAMES` grace window, with
  bounded move/rotate lock-delay resets (`world_grounded`, `world_lock_reset`).
  Soft drop tightens the fall cadence and scores per cell. The deterministic
  `world_gravity` step (1 cell/frame) is retained for the headless smoke.
- **`das.cyr` — delayed auto-shift.** Pure horizontal-movement state machine:
  tap = one cell, hold = initial delay then auto-repeat. Documents the
  raw-tty no-key-up constraint.
- **`hud.cyr` — HUD + next-piece preview.** Adapts the proven cyrius-bb 3x5
  bitmap font (digits + A-Z); side panel renders SCORE / LEVEL / LINES and a
  NEXT-piece preview. The offscreen surface widens to well + 90px HUD panel.
- **Game-over screen + line-clear flash** in the interactive loop: an
  explicit GAME OVER overlay (HUD stays visible, waits for a key) and a
  brief white well-border strobe on a clear.

### Changed
- **`main.cyr` interactive loop rewritten to the tick model.** Horizontal
  input routes through DAS; soft drop drives `world_tick`'s `soft` flag;
  gravity + lock delay are owned by the world, not a loop-side counter. The
  fixed `GRAVITY_FRAMES` constant is gone (replaced by the per-level curve).

### Fixed
- **Cyrius `literal * ENUM + literal` mis-parse, defensively parenthesised.**
  `10 * CELL + 90` compiled to `CELL + 90` (the multiply dropped), which
  would have sized the render surface to 102px instead of 210; now written
  `(10 * CELL) + 90` (and the same guard in `hud_panel_x`). This is the
  concrete case behind CLAUDE.md's "mixed expressions require explicit
  parens".

## [0.2.2] - 2026-06-03

Interactive-loop input fix. The raw-tty setup wrote the `c_cc[VMIN]` /
`c_cc[VTIME]` control bytes one slot too low, so `VMIN` (byte 23) was never
zeroed and kept its inherited canonical-mode value (1). With `VMIN=1`,
`read()` on stdin blocked until a key arrived, freezing the whole frame
loop — gravity and rendering only advanced on a keypress, making the
falling piece appear locked to player input. The pure key decoder and the
121 headless assertions never exercised the live tty path, so this only
surfaced on a real console playtest. First confirmed working live with the
fix in place.

### Fixed
- **`input.cyr` — `c_cc` offset off-by-one.** `input_init` now writes
  `c_cc[VMIN]` at byte 23 and `c_cc[VTIME]` at byte 22 (the array starts at
  byte 17, after the four 4-byte flag words + the 1-byte `c_line`; `VTIME`
  is index 5, `VMIN` index 6). This matches the proven cyrius-bb /
  cyrius-doom termios setup, whose comment documents this exact trap.
  `read()` is now genuinely non-blocking (`VMIN=0`/`VTIME=0`), so the loop
  free-runs at ~60 fps and gravity falls on its own while input is polled
  non-destructively.

## [0.2.1] - 2026-06-01

Framebuffer geometry fix. The live `/dev/fb0` present path assumed the
console was exactly the surface size with a packed `width*4` pitch and
blitted a tightly-packed block at offset 0. On any real panel (e.g.
1920×1080) this tiled the surface horizontally and collapsed it into the
top band of the screen. The offscreen surface + PPM path is
self-describing, so the headless smoke never caught it. `present.cyr` now
probes the real geometry and integer-scales + centres the blit — the same
fix already shipped in cyrius-bb (and cyrius-doom v0.27.4).

### Fixed
- **`present.cyr` — real panel geometry.** `fb_present_open` now issues
  `FBIOGET_VSCREENINFO` (0x4600) + `FBIOGET_FSCREENINFO` (0x4602) ioctls
  to read `xres` / `yres` / `line_length`, with defensive fallbacks if the
  driver reports nothing. Computes the largest integer scale (capped at
  4×) that fits both axes and the centring letterbox offsets once at open,
  and blacks the whole screen once.
- **`fb_present_blit` — correct stride-aware blit.** Builds each scaled
  BGRX row in a scratch buffer and `lseek`s to the true `(oy + sy*s)*stride
  + ox*4` offset per row instead of streaming a packed block from offset 0,
  so the frame lands centred at the right pitch instead of tiling.

## [0.2.0] - 2026-05-26

### Added
- **M1 playable core** (classic MVP, self-rolled on bare stdlib per ADR 0003) — the deterministic integer simulation plus a self-rolled renderer / input / loop:
  - `src/piece.cyr` — the seven tetrominoes in four rotation states each, packed SRS cell geometry (`piece_word` / `cell_x` / `cell_y`); pure, no allocation.
  - `src/board.cyr` — 10×20 grid: collision, lock-down, full-row detection, and bottom-up line-clear compaction.
  - `src/world.cyr` — game state + step: seedable LCG piece RNG, spawn/top-out, move, naïve rotate (no wall kicks yet), gravity, soft drop, lock→clear→score→spawn.
  - `src/score.cyr` — guideline base scoring (Single/Double/Triple/Quad = 100/300/500/800 × level) + level-per-10-lines.
  - `src/framebuf.cyr`, `src/render.cyr` — offscreen RGB surface + flat-cell renderer (placeholder per-type palette per ADR 0002) + PPM dump.
  - `src/input.cyr`, `src/tick.cyr`, `src/present.cyr` — raw-tty input (pure `poly_key_action` decoder + arrow keys), ~60 fps pacing, best-effort `/dev/fb0` blit.
  - `src/main.cyr` — interactive loop and a deterministic headless `<frames> [seed]` smoke mode (dumps a PPM, prints score/lines/level/state/cells).
  - `tests/cyrius-polyomino.tcyr` — **121 headless assertions** across piece, board, rng, world (move/rotate/gravity/clear/top-out), score, render, and input; deterministic. fmt + lint + vet clean. DCE binary 85,912 B.
- Project identity set: an original falling-block puzzle in Cyrius — a generic, trademark-clean homage to the 1984-era genre (not branded as the trademarked title).
- ADR 0001 (original puzzle, mechanics from observation), ADR 0002 (original assets only), ADR 0003 (self-rolled primitives; defer kiran / impetus / mabda) — mirroring the cyrius-bb / cyrius-doom pattern.
- Roadmap through v1.0: M0 scaffold → M1–M2 classic playable core → M3 modern guideline layer (SRS, 7-bag, hold, ghost, hard drop) → M4 audio → M5 high-scores → M6 polish.
- **Benchmarks**: `benches/polyomino.bcyr` (piece_word 22ns, board_collides 48ns, board_clear_lines 173ns, render_world 381µs/frame) + `scripts/bench-history.sh` CSV trail; baseline captured in `bench-history.csv`.
- **P(-1) security audit**: `docs/audit/2026-05-26-audit.md` — full 8-point checklist; 0 CRITICAL/HIGH/MEDIUM, 2 LOW (both fixed below).
- Root governance files: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` (the first-party required-root-files set).

### Changed
- `cyrius.cyml`: filled in `description`, switched `version` to `${file:VERSION}`, added `repository`, fixed `output` to `build/cyrius-polyomino`, removed a stray `---` line, and documented the earmarked external deps (vani / sankoch / sigil) as commented-out blocks.
- `CLAUDE.md`, `README.md`, `docs/development/state.md`: filled in from `cyrius init` placeholders to reflect the project identity, self-rolled approach, Cyrius conventions, and homage/assets constraints.

### Security
- **LOW-1** (audit 2026-05-26): `fb_get` now bounds-checks `x`/`y` like `fb_set` — out-of-range reads return 0 instead of touching memory.
- **LOW-2** (audit 2026-05-26): `input_init` now checks the `ioctl(TCGETS)` return and leaves the terminal in cooked mode (returns -1) when stdin is not a tty, rather than configuring raw mode from uninitialised termios.

## [0.1.0]

### Added
- Initial project scaffold
