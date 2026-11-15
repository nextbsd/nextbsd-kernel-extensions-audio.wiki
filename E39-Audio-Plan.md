# E39: Intel SOF + SoundWire audio — plan

Epic: nextbsd/nextbsd#TBD. Code: [nextbsd/nextbsd-kernel-extensions-audio](https://github.com/nextbsd/nextbsd-kernel-extensions-audio), plus one patch in nextbsd-kernel (T2).

**Status: plan, 2026-11-14. Nothing has started. First machine: Dell XPS 13 9320.**

## Goal

Sound on Intel laptops whose audio goes through the DSP and SoundWire instead of an HDA codec, starting with one machine and done properly on it.

- **Speakers and microphones on the Dell XPS 13 9320** (SKU 0AF3) through `/dev/dsp`. Every OSS, ALSA-on-OSS and virtual_oss client works unchanged.
- **A native BSD driver.** Linux SOF and SoundWire files that are dual-licensed `GPL-2.0-only OR BSD-3-Clause` are reused under BSD-3. GPL-only parts (codec drivers, the machine driver, regmap, ASoC/DAPM) are rewritten.
- **Volume, sleep and HDMI** work before the epic closes.
- **The shape scales.** Other ADL, TGL, RPL and MTL machines need data and codec drivers, not a redesign (phase 3).

## Why

- **The XPS 13 9320 has no sound on NextBSD today.** `hdac` attaches to `8086:51c8` and finds no codecs. The speakers (two RT1316 amps) and the microphones (RT714) are on SoundWire behind the audio DSP, and nothing in NextBSD or FreeBSD drives either one.
- **This is the normal case on new Intel laptops, not a Dell quirk.** Since Tiger Lake most premium designs put the amps and mics on SoundWire, and DMIC-only designs need the DSP even when an HDA codec is present. The legacy HDA codec path that `snd_hda` covers is going away on these platforms.
- **Interim routes are partial.** USB audio (`snd_uaudio`) works today. Bluetooth via virtual_oss waits on E16 (`voss_bt.so`). HDMI via `snd_hda` is unproven on this machine (T23). None of them is the laptop's own speakers or mics.

## The hardware (facts, 2026-11-14)

| | |
|---|---|
| Machine | Dell XPS 13 9320, SKU `0AF3`, Alder Lake-P |
| DSP | `8086:51c8` (cAVS 2.5) |
| SoundWire link 0 | Realtek RT714 (SDCA DMIC codec, `025d:0714`). Linux drives it with the `rt715-sdca` driver. |
| SoundWire links 1, 2 | Realtek RT1316 smart amp on each (`025d:1316`) |
| Jack / headset codec | None |
| Linux topology | `sof-adl-rt1316-l12-rt714-l0.tplg` (from the match table) |
| Linux firmware | IPC3, `sof-adl.ri` (Intel-signed, sof-bin) |
| NextBSD today | `hdac0` attaches and finds no codecs; no `/dev/dsp` from the laptop |

T1 (ACPI dump on NextBSD) and T22 (captures from a Linux live USB on the same unit) confirm these and record what is still unknown, for example Linux's DMI quirk for `0AF3` (no jack, possibly a four-speaker setting).

## Route and licensing

- **Reuse the dual-licensed Linux code under BSD-3.** That covers most of `sound/soc/sof/` (core, IPC3, the Intel HDA DSP code) and most of `drivers/soundwire/` (bus, streams, DisCo, Cadence and Intel masters). The SOF maintainers licensed it that way to allow ports like this (thesofproject discussion #9506). Each derived file keeps its notices, says it was modified for NextBSD, and carries an SPDX tag (README, Licensing).
- **Rewrite the GPL-only parts from behaviour, not from code.**
  - The codec drivers (`rt1316-sdw.c`, `rt715-sdca*.c`) are rewritten from **register sequences observed on the hardware** (T22's regmap traces) plus the public MIPI specifications.
  - The machine driver (`sof_sdw.c`, `sdw_utils`), `intel-dsp-config.c`, regmap-sdw and ASoC/DAPM are replaced by small NextBSD-specific code (T2, T10, T13).
- **T18 makes the rule checkable.** Every Linux file cited by an E39 ticket gets a row in `data/linux-sources.tsv` with its SPDX at a pinned tag, and CI rejects a derived file whose source is GPL-only. Where a ticket says "confirm SPDX", the dual licence is expected but not yet verified file by file.
- **Firmware and topology** come from a pinned sof-bin release under `LICENCE.Intel`, in `firmware/` (T18).

### What the SOF maintainers' advice changes

1. **Hard-code the topology first** (T6). The XPS needs two pipelines. A topology parser (T20) waits until a second machine needs one.
2. **There's no ASoC/DAPM, so no generic power graph.** With one fixed layout, power and mute ordering is an explicit sequence in the machine glue (T13) and the PM code (T16). That is simpler and easier to debug than porting DAPM.
3. **SoundWire codec plumbing is the big part.** It gets its own branch (T8 → T9 → T10 → T11/T12) that runs alongside the DSP work, and the clean-room input (T22) is captured before anyone writes a codec driver.

## Design

```
  /dev/dsp, /dev/mixer  (sound(4) pcm + mixer)                 T14, T15, T17
 ── IntelSOFAudio.kext ────────────────────────────────────────────────────
  machine glue: XPS layout, stream open/close order, mute/power  T13   (replaces ASoC + DAPM + sof_sdw)
  pipelines: static tables (later: topology parser)              T6    (T20)
  IPC3 transport, fw_ready, trace                                T5, T19
  firmware boot (ROM handshake, code loader)                     T4
  HDA controller in DSP mode, host DMA streams, IRQ              T3, T7
 ── SoundWire.kext (library) ──────────────────────────────────────────────
  Intel/Cadence master: shim, link power, multi-link sync        T9
  bus core: enumeration, DisCo, streams, bandwidth               T8
  regmap: SDW paging, MBQ, SDCA addressing                       T10
 ── RealtekSoundWireCodecs.kext ───────────────────────────────────────────
  RT1316 ×2 (links 1, 2), RT714 (link 0)                         T11, T12
 ── nextbsd-kernel ────────────────────────────────────────────────────────
  hdac yields 8086:51c8 in DSP mode (hw.snd.hdac.dsp_driver)     T2
```

- **Audio path, speakers.** `/dev/dsp` → HDA host DMA stream → DSP pipeline (host → PGA → ALH DAI) → ALH on links 1+2 (one stream, aggregated, with multi-link sync) → RT1316 left on link 1, RT1316 right on link 2. The microphones take the reverse path from RT714 on link 0.
- **Interrupts.** The SoundWire link interrupts arrive through the DSP's interrupt registers, so the SoundWire master is a child of the `sof` device.
- **Selection.** `hdac` stays the default driver. `hw.snd.hdac.dsp_driver` (T2) decides whether it yields. Once phase 1 passes on the XPS, the epic flips the default from legacy to auto.
- **Packaging.** Three kexts in `NextBSD-kernel-extensions-audio`, built with the graphics repo's tooling (T21). The names are provisional.

## Scope per phase

- **Phase 0: interim + tooling.** Know the hardware (T1, T22), prepare the kernel hand-off (T2), the firmware and licence groundwork (T18), and packaging (T21). Document and fix the interim routes (T23): USB audio, Bluetooth through virtual_oss, HDMI through `snd_hda`.
- **Phase 1: speakers and mics on the XPS 9320.** Two branches that join at T13.
  - DSP: T3 → T4 → T5 → T6 → T7, with T19 for debugging.
  - SoundWire: T8 → T9 → T10 → T11/T12.
  - The join: T13 (first sound), then T14 (`/dev/dsp`).
- **Phase 2: robustness.** Mixer (T15), runtime idle and system sleep (T16), HDMI/DP audio in DSP mode (T17). After this, the default of `hw.snd.hdac.dsp_driver` goes to auto.
- **Phase 3: more machines.** A topology parser (T20), TGL/RPL SoundWire machines and more codecs (T24), IPC4 and Meteor Lake (T25). These are parked and may become a follow-up epic.

## Phases and tickets

Sizes: XS = 0.25, S = 0.5, M = 1.5, L = 3, XL = 6 person-weeks. Track: **Ship** = can start now, **Sequence** = waits on its needs, **Parked** = phase 3. Repo "audio" is nextbsd-kernel-extensions-audio.

| Phase | Ticket | Repo | What | Size | Track | Needs |
|---|---|---|---|---|---|---|
| 0 | T1 | audio | `sdwacpi` dump tool: link mask, codec `_ADR`s, NHLT endpoints | S | Ship | — |
| 0 | T2 | nextbsd-kernel | `hdac` yields the device in DSP/SoundWire mode; `hw.snd.hdac.dsp_driver` tunable | S | Ship | — |
| 0 | T18 | audio | Firmware/topology packaging; licence audit of every Linux source used | S | Ship | — |
| 0 | T21 | audio | Kext packaging: three kexts, personalities, `NextBSD-kernel-extensions-audio` in nextbsd-pkg + NextBSD-everything | M | Ship | — |
| 0 | T22 | audio | *New.* Linux reference captures on the XPS: IPC, SoundWire and codec register traces | S | Ship | — |
| 0 | T23 | audio | *New.* Interim audio check: USB (`snd_uaudio`), Bluetooth (virtual_oss), HDMI via `snd_hda` | XS | Ship | — |
| 1 | T3 | audio | HDA controller in DSP mode: attach, BARs, cores/power, IPC mailbox, IRQ | L | Sequence | T1, T2 |
| 1 | T4 | audio | Code-loader DMA + ROM handshake; boot `sof-adl.ri` via firmware(9) | M | Sequence | T3, T18 |
| 1 | T5 | audio | IPC3 transport, `fw_ready`, extended manifest | M | Sequence | T4 |
| 1 | T19 | audio | DSP trace + IPC debug logging | S | Sequence | T5 |
| 1 | T6 | audio | Hard-coded pipelines for ADL RT1316 L1/L2 + RT714 L0 (Girdwood's advice), static tables | S | Sequence | T5 |
| 1 | T7 | audio | Pipeline setup + HDA host DMA streams (BDL, position) | L | Sequence | T6 |
| 1 | T8 | audio | SoundWire bus core: enumeration, DisCo, stream state machine | L | Sequence | T1 |
| 1 | T9 | audio | Intel/Cadence master: shim, link power, IRQ via HDA | L | Sequence | T3, T8 |
| 1 | T10 | audio | Minimal regmap with SDW/MBQ/SDCA access | S | Sequence | T8 |
| 1 | T11 | audio | RT1316 amp driver (×2), clean rewrite | M | Sequence | T9, T10, T22 |
| 1 | T12 | audio | RT714 DMIC driver, clean rewrite | M | Sequence | T9, T10, T22 |
| 1 | T13 | audio | DAI glue: pipeline DAIs ↔ SoundWire streams; speaker stream aggregated over links 1+2 | L | Sequence | T7, T9, T11, T12 |
| 1 | T14 | audio | pcm(4) playback + capture | M | Sequence | T13 |
| 2 | T15 | audio | Mixer: DSP gain + codec mute | M | Sequence | T14 |
| 2 | T16 | audio | Suspend/resume: D3, firmware reload, re-enumeration | L | Sequence | T14 |
| 2 | T17 | audio | HDMI/DP audio in DSP mode | M | Sequence | T7, T14 |
| 3 | T20 | audio | Topology parser, replacing T6 for other machines | L | Parked | T7 |
| 3 | T24 | audio | *New.* More SoundWire machines: TGL and RPL (PCI IDs, table-driven glue, RT711 headset codec) | L | Parked | T20 |
| 3 | T25 | audio | *New.* IPC4 + Meteor Lake (ACE DSP, HDA multi-link SoundWire) | XL | Parked | T20 |

## Acceptance per ticket

Unless stated otherwise, everything is tested on the XPS 13 9320. `tone.raw` is a 1 kHz sine, S16LE, 48 kHz, stereo.

### Phase 0: interim + tooling

**T1: ACPI/NHLT/_DSD dump tool: SoundWire link mask, codec addresses, DMIC endpoints** (S; needs —)
- On the XPS 13 9320 it prints `8086:51c8`, SKU `0AF3`, and the enabled link mask (expected `0x7`, links 0–2).
- Link 0 shows `025d:0714` (RT714); links 1 and 2 each show `025d:1316` (RT1316).
- NHLT shows the DMIC endpoint with its microphone count.
- The output matches what Linux reports on the same unit (T22: `dmesg` link mask, `/sys/bus/soundwire/devices`).
- The text and JSON output are committed under `tests/data/xps9320/acpi/`.

**T2: hdac yields the PCI device in DSP/SoundWire mode (hw.snd.hdac.dsp_driver)** (S; needs —)
- With `dsp_driver=1`, behaviour is unchanged: `hdac0` attaches on the XPS, and the UTM VM's ich6 HDA still plays.
- With `dsp_driver=3`, or 0 on the XPS, `hdac` does not attach, `pciconf -lv` shows the device with no driver, and the one-line yield message is logged.
- With `dsp_driver=0` on a non-DSP machine (the UTM VM, or any desktop with an HDA codec), `hdac` attaches as before.
- The boot gate stays green.

**T18: Firmware/topology packaging and licence audit** (S; needs —)
- The firmware tree is in place with its licence, and the README records the sof-bin version and hashes.
- `data/linux-sources.tsv` covers every file cited in the E39 tickets, with the SPDX verified at the pinned tag.
- The CI lint fails on a test file claiming derivation from a GPL-only source, and passes on the real tree.

**T21: Kext packaging: three kexts, personalities, NextBSD-kernel-extensions-audio package** (M; needs —)
- CI builds the three kexts and the package; `check-kext-symbols.py` passes.
- Installing the package puts the kexts in `/System/Library/Extensions`, and kextd builds its cache.
- On the XPS with `hw.snd.hdac.dsp_driver=3`, `IntelSOFAudio` autoloads by personality.
- On the UTM VM nothing from the package loads, and the boot gate stays green with NextBSD-everything.

**T22: Linux reference captures on the XPS 13 9320 (IPC, SoundWire, codec register traces)** (S; needs —)
- Speakers and mics work under Linux on the same unit, which proves the hardware works.
- The capture set and README are committed.
- The per-codec CSVs exist, and every write in them is accounted for (init, stream, mute, power).

**T23: Interim audio on the XPS: USB, Bluetooth via virtual_oss, HDMI via snd_hda** (XS; needs —)
- A USB DAC plays `cat tone.raw > /dev/dsp` on the XPS.
- The status of each route (works, broken + issue link) is on the wiki.
- The `hdac` codec mask with and without `i915kms` is recorded.

### Phase 1: speakers and mics on the XPS 13 9320

**T3: HDA controller in DSP mode: attach, BARs, DSP cores/power, IPC mailbox, IRQ** (L; needs T1, T2)
- `sof0: <Intel Alder Lake-P audio DSP>` attaches on the XPS with `dsp_driver=3`.
- Core 0 powers up and down, and `sysctl dev.sof.0.dsp_state` reports it.
- Interrupts show in `vmstat -i`.
- `kldunload`/`kldload` ×20 with no panic and no leak (`vmstat -m`).

**T4: Code-loader DMA + ROM handshake: boot sof-adl.ri via firmware(9)** (M; needs T3, T18)
- `sof0: loaded sof-adl.ri (N bytes), ROM status FW_ENTERED after N ms` is logged.
- A truncated or corrupted image logs a decoded ROM error, and the driver detaches cleanly.
- 20 consecutive load/unload cycles boot the firmware every time.

**T5: IPC3 transport, fw_ready, extended manifest** (M; needs T4)
- `sof0: fw_ready: SOF <version> (<git tag>, ABI 3.x.y)` is logged with the firmware version.
- 1000 test-IPC round trips with no timeout.
- A forced timeout is logged and recovered by a DSP reset.

**T19: DSP trace + IPC debug logging** (S; needs T5)
- `sysctl dev.sof.0.debug=2` logs each IPC, decoded.
- `sof-logger` decodes the firmware's boot trace from the device node.
- A forced DSP panic prints the oops and recovers.

**T6: Hard-coded pipelines for the ADL RT1316 L1/L2 + RT714 L0 layout, as static tables** (S; needs T5)
- The generator and the tables are committed.
- After `fw_ready`, every component, pipeline, connect and complete IPC is acknowledged with success (visible with T19).
- The widget list equals `tplgtool2.py`'s dump of the pinned `.tplg`.

**T7: Pipeline setup + HDA host DMA streams (BDL, position)** (L; needs T6)
- With the nocodec loopback tables, a 1 kHz tone written to the playback stream comes back on the capture stream (correlation > 0.99).
- The position advances at 48 kHz ±0.1% over 60 s.
- Start/stop ×100 with no IPC error.

**T8: SoundWire bus core: enumeration, DisCo, stream state machine** (L; needs T1)
- Harness tests: bandwidth allocation for the XPS layout gives the same frame shape and port parameters as the Linux trace (T22).
- DisCo properties for the three codecs, parsed from ACPI in-kernel, match T1's output.
- Enumeration on hardware is accepted in T9.

**T9: Intel/Cadence SoundWire master: shim, link power, IRQ via HDA** (L; needs T3, T8)
- On the XPS, links 0–2 come up and three peripherals are enumerated: link 0 `025d:0714`, links 1 and 2 `025d:1316`, all ATTACHED in `sysctl dev.sdw`.
- `SCP_DevId` reads match T1/T22.
- Link power down/up ×50 re-enumerates every time.

**T10: Minimal regmap with SoundWire/MBQ/SDCA access** (S; needs T8)
- Unit tests: SDCA addresses encode to the values seen in the T22 traces.
- On the XPS, reading the RT1316 and RT714 ID and version registers returns the same values as the Linux trace.

**T11: RT1316 amp driver (×2), clean rewrite** (M; needs T9, T10, T22)
- Both amps attach (`rt1316_0` on link 1, `rt1316_1` on link 2).
- A diff script shows the init writes equal the Linux trace, with differences only where documented.
- The amp status registers read ready.
- Sound is accepted in T13.

**T12: RT714 DMIC codec driver, clean rewrite** (M; needs T9, T10, T22)
- It attaches as `rt714_0` on link 0.
- The power domain reads back PS0 on stream start and PS3 on stop.
- Init writes match the Linux trace.
- Capture is accepted in T13/T14.

**T13: DAI glue: DSP pipeline DAIs to SoundWire streams; speaker stream aggregated across links 1+2** (L; needs T7, T9, T11, T12)
- **First sound:** a 1 kHz tone through the test hook is audible on both speakers, and a left-only tone comes only from the left.
- Mic capture of 10 s through the test hook has an RMS that rises clearly with speech.
- Start/stop ×100 with no IPC or SoundWire error.

**T14: pcm(4) playback + capture** (M; needs T13)
- `cat /dev/sndstat` lists `pcmN: <Intel SOF SoundWire> (play/rec) default`.
- `cat tone.raw > /dev/dsp` (1 kHz, S16LE, 48 kHz, stereo) is audible on both speakers.
- A 44.1 kHz file plays at the correct pitch.
- `arecord -D oss -f S16_LE -r 48000 -c 2 -d 10 speech.wav` through ALSA→OSS captures intelligible speech.
- Play and record at the same time.
- One hour of playback with no underrun logged.

### Phase 2: robustness

**T15: Mixer: DSP gain + codec mute** (M; needs T14)
- `mixer vol=0.5` changes the loudness audibly, and the control IPC is logged.
- `mixer vol.mute=toggle` silences through the amp mute (register readback).
- `mixer rec=…` changes the capture RMS.
- Settings survive close and reopen.

**T16: Suspend/resume: D3, firmware reload, SoundWire re-enumeration** (L; needs T14)
- Runtime: 10 s after the last stream, `dev.sof.0.dsp_state=D3`, and the next playback starts within 300 ms.
- System: 20 suspend/resume cycles through NextBSD's sleep path on the XPS (s2idle; the 9320 may have no S3, see E17 #490). Playback and capture work after every cycle, with no errors logged.

**T17: HDMI/DP audio in DSP mode** (M; needs T7, T14)
- With `i915kms` loaded and a monitor on USB-C/DP, `/dev/sndstat` shows an HDMI pcm.
- `cat tone.raw > /dev/dsp1` plays on the monitor.
- Unplug and replug updates the ELD (logged).

### Phase 3: more machines

**T20: Topology parser (IPC3), replacing T6's static tables for other machines** (L; needs T7)
- Parsing `sof-adl-rt1316-l12-rt714-l0.tplg` gives exactly T6's tables (unit test).
- The XPS works with the static tables removed.
- Every `sof-adl-*` and `sof-tgl-*` topology in the pinned sof-bin parses without error.

**T24: More SoundWire machines: Tiger Lake and Raptor Lake** (L; needs T20)
- At least one TGL or RPL SoundWire laptop plays and records with no machine-specific C code.
- Headset playback, capture and jack detection work on a machine with an RT711.

**T25: IPC4 and Meteor Lake (ACE) support** (XL; needs T20)
- An MTL SoundWire laptop plays and records.
- The XPS still works under IPC3, and under IPC4 when selected by tunable.

## Dependencies and critical path

```
DSP branch
  T1, T2 ──► T3 ──► T4 ──► T5 ──► T6 ──► T7 ──────────────────┐
  T18 ─────────────► T4    T5 ──► T19                         │
                                                              │
SoundWire branch                                              │
  T1 ──► T8 ──► T9 ──► T11, T12 ──────────────────────────────┤
  T3 ─────────► T9                                            │
  T8 ──► T10 ─────────► T11, T12                              │
  T22 ────────────────► T11, T12                              │
                                                              ▼
Join (first sound)                                           T13 ──► T14 ──┬──► T15
                                                                           ├──► T16
                                                       T7 ─────────────────┴──► T17

Phase 3      T7 ──► T20 ──┬──► T24
                          └──► T25
Independent  T21, T23
```

The same as a list:

- T3 needs T1, T2. T4 needs T3, T18. T5 needs T4. T6 and T19 need T5. T7 needs T6.
- T8 needs T1. T9 needs T3, T8. T10 needs T8. T11 and T12 need T9, T10, T22.
- T13 needs T7, T9, T11, T12. T14 needs T13.
- T15 and T16 need T14. T17 needs T7, T14.
- T20 needs T7. T24 and T25 need T20.

**Critical path: T1 → T3 → T4 → T5 → T6 → T7 → T13 → T14 → T16.** That is 17.5 person-weeks of serial work, even with unlimited people; T2 runs alongside T1 and T18 alongside T3.

- The path to first sound (T13) is 13 weeks, and to `/dev/dsp` (T14) 14.5 weeks.
- The SoundWire branch (T8 → T9 → T11/T12) finishes at week 8 at the earliest, so it has about 2 weeks of slack against the DSP branch (T7 ends at week 10). It's the natural split for a second person.

**Milestones:**
1. `fw_ready` logged (T5, week 6.5);
2. three codecs enumerated (T9, week 6.5);
3. first tone from the speakers (T13, week 13);
4. `/dev/dsp` with speakers and mics (T14, week 14.5).

## Estimates

| Phase | Tickets | Sum of sizes (person-weeks) |
|---|---|---|
| 0 | T1, T2, T18, T21, T22, T23 | 3.75 |
| 1 | T3, T4, T5, T19, T6, T7, T8, T9, T10, T11, T12, T13, T14 | 24 |
| 2 | T15, T16, T17 | 6 |
| 3 | T20, T24, T25 | 12 |
| **0–2 (the XPS done)** | | **33.75** |
| **All** | 25 tickets | **45.75** |

The phase 3 figure (12 person-weeks) is for one machine on each new platform. Every further codec is about M.

**Assumptions:**
- One experienced kernel developer, with the XPS available full-time and a Linux live USB for reference captures.
- Sizes include tests and review, but not waiting on review.
- The firmware from sof-bin boots on this unit unchanged (Intel-signed; no OEM key problem).
- NextBSD sleep on the 9320 (s2idle; it probably has no S3) is E17's work, not this epic's. T16's system-suspend acceptance depends on it.
- No speaker-protection DSP is needed for the RT1316 at the capped default volume (T11, T15).

**Calendar:**
- **One person:** phases 0–2 are 33.75 person-weeks of work. Hardware bring-up overruns are normal, so allow **+30–50%**, about **44–51 weeks**: roughly 10–12 months to a fully done XPS, and about 7–9 months to `/dev/dsp`.
- **Two people** (DSP and SoundWire): bounded by the critical path, about 17.5 weeks plus the same margin, about **23–26 weeks** for phases 0–2.

## Risks

| Risk | Effect | Mitigation |
|---|---|---|
| Firmware won't boot (ROM handshake, signing, IMR) with little visible error | Phase 1 stalls at T4 | T22 records Linux's boot sequence and ROM status on this unit; T4 decodes ROM errors; T19 trace early |
| Static tables drift from the firmware version | IPC errors, silent pipelines | T18 pins one sof-bin release; T6 generates the tables from the pinned `.tplg`; T5 refuses an ABI mismatch |
| SoundWire timing: clock, frame shape, bandwidth, bank switch | Codecs enumerate but streams fail | Port the dual-licensed bandwidth code as is; compare with T22 traces (T8 acceptance) |
| Multi-link aggregation (links 1+2) and sync | Speakers out of sync, or only one plays | Bring up link 1 alone first (one speaker), then add sync (T9/T13) |
| GPL contamination of the codec and machine code | Licence problem for the repo | Codec drivers from observed register traces (T22) and specs; T18's CI lint; provenance recorded per file |
| No DAPM: wrong power or mute order | Pops, battery drain, amps left on | Fixed explicit sequences (T13, T16); runtime idle to D3 (T16) |
| Speaker damage from full-scale output or wrong amp setup | Hardware harm on the only test unit | Safe default gain in T11; capped default volume in T15; first tests at low level |
| NextBSD sleep on the 9320 not ready (s2idle) | T16 can't pass its system-suspend acceptance | Split acceptance: runtime D3 in this epic; system sleep tracked against E17 (#490), and Track "Needs answer" if blocked |
| HDMI in DSP mode needs i915's display audio power well | T17 slips; HDMI lost when `hdac` yields | `dsp_driver` stays legacy by default until phase 2; T23 investigates the power well early |
| `hdac` yields on the wrong machine | Regression: a machine that had sound loses it | Default legacy until phase 1 done; auto only for listed IDs plus ACPI/NHLT evidence; the boot gate covers the VM |
| One test machine | Bugs other machines would show are missed | Phase 3 adds machines; keep the code free of XPS assumptions outside T6/T13 data |
| Upstream (FreeBSD or Linux) moves | Rebase cost, duplicate effort | Pin a Linux tag (T18); keep the code newbus-shaped so an upstream port or exchange stays possible |
| Single developer (bus factor) | Long stalls | Plan, traces and decisions live on the wiki and in tickets; the two-branch split allows a second contributor |

## Done for the epic

E39 closes when, on a fresh NextBSD install on the Dell XPS 13 9320 with NextBSD-everything:

- [ ] The audio kexts load by personality with no manual tunable: `hw.snd.hdac.dsp_driver` defaults to auto, and `hdac` still owns every non-DSP machine.
- [ ] The speakers play (`cat tone.raw > /dev/dsp`, both channels, correct sides) and the microphones record (`arecord` through ALSA→OSS captures intelligible speech).
- [ ] `mixer(8)` volume and mute work, at a safe default level.
- [ ] Audio works after runtime idle, and after 20 suspend/resume cycles once E17 supports sleep on this machine. If E17 isn't ready, that item moves to E17 with a link, and runtime D3 is still required.
- [ ] HDMI/DP audio works with `i915kms` loaded.
- [ ] USB and Bluetooth audio still work.
- [ ] The boot gate is green, with the package installed on the VM.
- [ ] T18's licence audit and CI lint are in place, and every derived file has its SPDX and provenance.
- [ ] The wiki page "Audio on SoundWire laptops" says what works, how to report a machine, and how to collect a T1 dump.
- [ ] Phase 3 tickets are either done or moved to a follow-up epic, so E39 doesn't stay open for them.

## Project board

On github.com/orgs/nextbsd/projects/1, every E39 ticket gets:

- **Epic:** E39 (a new option).
- **Target:** amd64 desktop.
- **Size:** as in the table.
- **Track:** as in the table.
- **Status:**
  - Ready: T1, T2, T18, T21, T22, T23.
  - Backlog: the other phase 1–2 tickets.
  - Icebox: phase 3.

Suggested labels: `area:audio` (new), `area:kext`, plus `area:power` on T16.

## Changes from the draft ticket list

- **Added T22** (Linux reference captures, phase 0). It is the clean-room input for the GPL-only codecs and the ground truth for bring-up. T11 and T12 now need it.
- **Added T23** (interim audio check, phase 0), so phase 0's interim scope has an owner.
- **Added T24** (TGL/RPL machines) and **T25** (IPC4 + MTL), so phase 3's stated scope has tickets.
- **T4 now needs T18.** It loads the packaged firmware.
- **T17 now needs T14.** It registers a pcm device.
- **T18, T21 → phase 0.** Licensing and packaging come before the first driver code.
- **T19 → phase 1.** It's a bring-up aid.
- **T2's default stays legacy** until phase 1 passes, so the interim HDMI route isn't lost early.

## Out of scope

- Non-Intel audio DSPs (AMD ACP), and Intel's closed AVS/SST drivers.
- Headset jack and headset codecs on the XPS (it has none); other machines are T24.
- Speaker protection / smart-amp DSP processing, and DSP effects beyond gain.
- A Core Audio-style user-space audio server (separate design).
- Bluetooth audio itself (E16), and USB audio, which already works.
