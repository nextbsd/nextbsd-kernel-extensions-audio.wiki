# E39 Intel SOF + SoundWire audio: design

**Repo:** [nextbsd/nextbsd-kernel-extensions-audio](https://github.com/nextbsd/nextbsd-kernel-extensions-audio) (BSD-2-Clause) · **Epic:** E39 · **Status:** design, 2026-11-14

Each statement is tagged by how it was checked:

- **[V]** verified against the named source on 2026-11-14.
- **[I]** inferred, still to be confirmed on hardware or in code.
- **[G]** given: established earlier in E39 (ACPI dumps from the XPS), not re-checked here.

## 1. Goals and non-goals

**Phase 1 goal:** sound through the speakers of the Dell XPS 13 9320 (SKU 0AF3), and its microphones, through `/dev/dsp`. That means the RT1316 ×2 amplifiers on SoundWire links 1 and 2, and the RT714 DMIC codec on link 0.

| Phase | Scope |
|---|---|
| 1 | XPS 9320 only. ADL-P DSP (8086:51c8) on IPC3 with a hard-coded pipeline. 48 kHz stereo playback and capture. DSP gain/mute in the mixer. Power stays on while the device is open. |
| 2 | Other TGL/ADL/RPL SoundWire laptops through a topology (`.tplg`) parser and a table of machines. |
| 3 | HDMI/DP audio (iDisp) in DSP mode, plus runtime D3, suspend/resume and SoundWire clock stop. |
| 4 | IPC4, Meteor Lake and later (ACE), and jack codecs (RT711/RT712/RT722 SDCA). |

**Non-goals:**

- No LinuxKPI port. FreeBSD's LinuxKPI has no `sound/`, regmap, component, auxiliary_bus or `_DSD` property support [G].
- No ASoC/DAPM/DPCM emulation.
- No SST or AVS drivers.
- No HDA-codec laptops: those stay on the in-kernel `hdac`.

## 2. Audio path, end to end

```
 PLAYBACK                                                     CAPTURE
 app ─ write(/dev/dsp)                                        app ─ read(/dev/dsp)
   │  pcm(4) channel, feeders (rate/format/vchan)               ▲
   ▼                                                            │
 HDA host DMA stream (output stream, BDL in host RAM)        HDA host DMA stream (input)
   │  ── PCI BAR0 HDA registers ──                              ▲
   ▼                                                            │
 ┌──────────── SOF DSP (cAVS 2.5, BAR4) ────────────┐   ┌──────── SOF DSP ───────────┐
 │ pipe 3: host PCM2 → buf → PGA "3 Master Playback │   │ pipe 5: ALH 0x002 (SDW0-   │
 │   Volume" → buf → DEMUX3 → buf → ALH 0x102 ──────┼─┐ │  Capture) → buf → EQIIR    │
 │ pipe 4: (fed by DEMUX3) buf → ALH 0x202 ─────────┼┐│ │  (40 Hz HPF) → buf → PGA   │
 └──────────────────────────────────────────────────┘││ │  "5 Master Capture Vol/Sw" │
                                                     ││ │  → buf → host PCM4         │
            ALH = SoundWire gateway (link<<8 | PDI)  ││ └────────────▲───────────────┘
                                                     ▼▼              │
            Intel SHIM + Cadence master, link 1   link 2       link 0
                         │  (aggregated stream,   │              │
                         │   SHIM SYNCGO)          │              │
                         ▼                         ▼              │
                    RT1316 (L) DP1           RT1316 (R) DP1   RT714 DP4/DP6 (mic array)
```

**[V] What the pipeline holds.** The widget names, ALH indices and pipeline IDs come from `sof-adl-rt1316-l12-rt714-l0.tplg`: the strings in the binary from sof-bin `v2.2.x/sof-tplg-v2.2.3` were read and checked against the m4 source (§6).

**[I] Data ports.** The RT1316 sink port is DP1 (`sink_ports = 0x2`), and DP2 is its feedback source. The RT714 source ports are DP4 and DP6 (`0x50`). Both are from the Linux codec drivers [V]. Which DP carries the main mic pair is still to confirm.

## 3. Kext layout

| Kext (bundle ID, proposed) | Contents | How it loads |
|---|---|---|
| `IntelSOF.kext` (`org.nextbsd.driver.IntelSOF`) | PCI driver for the DSP: HDA controller and stream DMA, DSP power and boot, IPC3, the static pipeline, pcm(4) channels and mixer. Also the SoundWire glue: SHIM, ALH, the link-power and interrupt hooks Linux has in `hda.c`/`hda-sdw` code. | IOKit personality: `IOPCIPrimaryMatch` `0x51c88086 0x51c98086 0x51cc8086 0x51cd8086 …` (TGL `a0c8`/`43c8`, ADL `51c8`/`51c9`/`51cc`/`51cd`/`54c8`/`7ad0`, RPL `51ca`/`51cb`/`51ce`/`51cf`/`7a50`), from Linux `pci-tgl.c` and `pci_ids.h` [V]. Phase 1 enables only `51c8`. |
| `SoundWire.kext` (`org.nextbsd.kpi.SoundWire`) | A family kext. It holds the bus core (enumeration, DisCo, register access with paging, the stream state machine, bandwidth and frame shape) and the Cadence master (`sdw` controller driver). It also exports a small KPI for peripheral drivers and for the DSP driver. | No personality (`KEXT_MATCH=none`). It is loaded as a dependency: IntelSOF declares `MODULE_DEPEND(…, soundwire, …)`. |
| `RealtekSdw.kext` (`org.nextbsd.driver.RealtekSdw`) | Peripheral drivers for RT1316 and RT714. They attach to `sdwN` children by MIPI manufacturer and part ID (0x025D / 0x1316, 0x0714). | It cannot autoload by IOKit matching: SoundWire peripherals have `_ADR`, not `_HID` [I, from the ACPI facts]. It is loaded as an `OSBundleLibraries` dependency of IntelSOF. Newbus then attaches its drivers to the bus children that SoundWire.kext creates. |

**How the kexts find each other.** This follows the `Wlan` pattern in nextbsd-kernel-extensions.

- **[V]** `Wlan/kext.env` declares `KEXT_MATCH=none` and `KEXT_CATEGORY=hw-support-lib`. Every Wi-Fi kext depends on it.
- **[V]** The README says each kext's `OSBundleLibraries` is generated from its module's `MODULE_DEPEND` (via `kldxref` + `tools/kext-meta.py`). It also says each kext ships only if "IOKit matching, another kext's `OSBundleLibraries`, or a planned userland loader" brings it in.
- So the chain is:
  1. The matcher loads IntelSOF for 8086:51c8.
  2. kextd resolves IntelSOF's `OSBundleLibraries` and loads SoundWire and RealtekSdw first.
  3. Inside the kernel, plain newbus does the rest: `DRIVER_MODULE(sdw, intelsof, …)` and `DRIVER_MODULE(rt1316, sdw, …)`.

No IORegistry publication is needed in phase 1.

**[I] Build rule.** If the audio repo reuses the nextbsd-kernel-extensions build rule ("a hardware kext must carry a personality"), RealtekSdw is a `hw-support-lib`-style kext, like `Wlan`.

## 4. Taking the device from the in-kernel `hdac`

**Verified facts:**

- **[V] `hdac` claims the device by ID.** FreeBSD `hdac.c` lists `HDA_INTEL_ALLKP1` = 8086:51c8 ("Intel Alder Lake-P") and returns `BUS_PROBE_DEFAULT` for an exact ID match.
- **[V] NextBSD's matcher only serves devices without a driver.** `src-overlay/sys/dev/iokit/iokit_catalogue.c` acts on `device_nomatch` and on a rescan of "present, driver-less devices". `IOProbeScore` only ranks personalities against each other.
- **[V] Loading a better driver later does not help.** FreeBSD's `pci_driver_added()` reprobes only children in `DS_NOTPRESENT`. A kext that probes at `BUS_PROBE_VENDOR` would never be offered a device that `hdac` already attached.

So **a nextbsd-kernel change is required**. These are the options:

| Option | Change | Pros | Cons |
|---|---|---|---|
| **A. DSP-mode check in `hdac_probe` (recommended)** | Add a NextBSD patch to `hdac.c`. For Intel IDs with a DSP, it returns `ENXIO` when SOF should own the device. This is modelled on Linux `snd_intel_dsp_driver_probe()` (see below). The device then stays driver-less, and the IOKit matcher loads IntelSOF. | Automatic. Matches Linux behaviour. HDA-codec laptops are unaffected. | A kernel patch, which needs an ACPI walk (and NHLT for the DMIC case) inside `hdac`. |
| B. Tunable only | `hw.snd.hdac_dsp_mode` / `hint.hdac.0.disabled=1` in loader.conf. | Trivial; good for bring-up. | Manual, and it is per machine. |
| C. Kext evicts `hdac` | IntelSOF `device_detach()`es `hdac` and attaches itself. | No kernel change. | Fragile and racy, and against newbus norms. |
| D. Move `hdac` out to a kext | `hdac` becomes a kext with a lower `IOProbeScore`. | A clean IOKit model. | Bigger change; HDA laptops depend on it at boot. |

**How Linux decides** (`sound/hda/core/intel-dsp-config.c`, **GPL-2.0, reference only** [V]):

- PCI class `0x040300` means legacy HDA.
- Class `0x040100` or `0x040380` means a DSP is present.
- The ADL-P entry is `FLAG_SOF | FLAG_SOF_ONLY_IF_DMIC_OR_SOUNDWIRE`. So SOF is chosen when ACPI shows SoundWire links with peripherals, or when NHLT has a DMIC endpoint.
- Chromebooks and ESSX8336/8326 boards force SOF.

**Plan:** implement A clean-room, with B as an override (`0`=auto, `1`=hdac, `3`=SOF, mirroring Linux `dsp_driver`). The ACPI half (find `\_SB.PC00.HDAS.SNDW`, read the `mipi-sdw-master-count` / link `_ADR` children) can follow `intel-sdw-acpi.c`, which is dual-licensed (`GPL-2.0 OR BSD-3-Clause` [V]).

**Still to check:** **[I]** the 9320's PCI class should be `0x0401xx`; confirm with `pciconf -lv`.

## 5. DSP bring-up (IPC3)

**Sequence** (summarised from Linux `hda-loader.c`, `hda-dsp.c`, `cnl.c`, `tgl.c` [V]):

1. **Controller.** Map BAR0 (HDA) and BAR4 (DSP). Enable the processing pipe capability (PPCAP) and reset the HDA controller. The SoundWire link-power and interrupt plumbing hangs off the same BARs. Per `tgl_chip_info`, the SDW SHIM is at `0x2C000`, ALH at `0x2C800`, links at `0x30000 + n·0x10000` [V].
2. **Cores and power.** `tgl_chip_info` gives `cores_num = 4`, `init_core_mask = 1` and `host_managed_cores_mask = BIT(0)` [V]. Power up core 0 through `ADSPCS` (SPA→CPA), then unstall it.
3. **ROM handshake.** Write `HIPCIDR` = BUSY | `HDA_DSP_ROM_IPC_CONTROL` | `PURGE_FW` | code-loader stream tag. Then poll `ROM_STATUS` (`HDA_DSP_SRAM_REG_ROM_STATUS`) for ROM init, with `rom_init_timeout = 300` ms [V].
4. **Code-loader DMA.** Use one HDA output stream as a DMA engine: build a BDL over a DMA buffer holding `sof-adl.ri`, start the stream, and wait for ROM status FW_ENTERED. Then tear the stream down.
5. **`fw_ready`.** The firmware posts `SOF_IPC_FW_READY` (`GLB_TYPE 0x7` [V]) in the uplink mailbox (`HDA_DSP_MBOX_UPLINK_OFFSET 0x81000` [V]). Its extended data describes the window layout (downlink box, stream box, debug, trace). Record the ABI version, and refuse an ABI mismatch with `include/uapi/sound/sof/abi.h`.
6. **IPC3 mailbox.** The doorbells are `HIPCIDR/IDA/IDD` (host→DSP) and `HIPCTDR/TDA/TDD` (DSP→host). Messages are at most `SOF_IPC_MSG_MAX_SIZE = 384` bytes [V]. Send one message at a time, with a reply timeout, and handle DSP-initiated messages (trace, position, exceptions) in an ithread.

**Firmware loading:** `firmware_get("intel/sof/sof-adl.ri")` (§11).

**DMA:** `busdma(9)` for the BDL, the code-loader buffer and the stream buffers. Host stream programming should reuse FreeBSD `hdac`'s own BSD stream and BDL code, not Linux `sound/hda/core/{stream,controller}.c` and `ext/`, which are **GPL-2.0-only** [V].

**Linux reference files and licences** [V]:

| File | Licence | Use |
|---|---|---|
| `sound/soc/sof/intel/hda-loader.c`, `hda-dsp.c`, `hda-ipc.c`, `cnl.c`, `tgl.c`, `pci-tgl.c`, `hda.c`, `hda.h`, `shim.h`, `hda-stream.c`, `hda-ctrl.c`, `hda-dai.c`, `hda-dai-ops.c`, `hda-pcm.c`, `hda-mlink.c`, `hda-trace.c` | GPL-2.0-only OR BSD-3-Clause | May derive (BSD-3, keep Intel notices) |
| `sound/soc/sof/{core,ipc,ipc3,ipc3-loader,ipc3-pcm,ipc3-control,ipc3-topology,loader,topology,pcm,sof-audio,sof-pci-dev}.c` | dual | May derive |
| `include/sound/sof/{header,topology,dai-intel,control,stream,info}.h`, `include/uapi/sound/sof/abi.h` | dual (uapi: GPL WITH syscall-note OR BSD-3) | May derive: the IPC3 wire format |
| `sound/soc/sof/trace.c`, `ipc3-dtrace.c` | **GPL-2.0-only** | Reference only |
| `sound/hda/core/*.c` (stream, controller, ext/), `intel-dsp-config.c`, `intel-nhlt.c` | **GPL** | Reference only |
| `sound/hda/core/intel-sdw-acpi.c` | GPL-2.0 OR BSD-3-Clause | May derive |

## 6. Pipeline: hard-coded first

Liam Girdwood's advice [G] is to skip the topology parser at first and **hard-code the pipeline**. The pipeline below is what the Linux driver would build from the topology.

**[V] Source of the topology.** It is built by thesofproject/sof `stable-v2.2` `tools/topology/topology1/CMakeLists.txt` from the template `sof-icl-rt711-rt1308-rt715-hdmi.m4`, with these defines:

```
-DPLATFORM=adl -DNOJACK -DAMP_1_LINK=1 -DAMP_2_LINK=2 -DEXT_AMP_REF -DMIC_LINK=0
```

It is not built on `main`; topology1 for Intel SDW was dropped there.

**Contents** (from the m4, confirmed by the widget strings in the shipped `.tplg` [V]):

| Pipe | PCM (id, name) | Widgets (host→DAI) | DAI / BE | Format |
|---|---|---|---|---|
| 3 | 2 "Speaker" (playback) | `PCM2P` → `BUF3.0` → `PGA3.1` ("3 Master Playback Volume", 32 steps −64…0 dB, 20 ms ramp) → `BUF3.1` → `MUXDEMUX3.0` (demux, 2 streams, identity matrices) → `BUF3.2` → `ALH258.OUT` | ALH 0x102 = link 1, PDI 2, "SDW1-Playback", BE id 2 | PCM S32/S24/S16_LE, 48 kHz, 2 ch; DAI s24le |
| 4 | (40, no FE) | demux output → `BUF4.0` → `ALH514.OUT`; scheduled by pipe 3's DAI | ALH 0x202 = link 2, PDI 2, same BE name | s24le, 2 ch |
| 5 | 4 "Microphone" (capture) | `ALH2.IN` → `BUF5.2` → `EQIIR5.0` (40 Hz high-pass) → `BUF5.1` → `PGA5.0` ("5 Master Capture Volume" −50…+30 dB, "5 Master Capture Switch") → `BUF5.0` → `PCM4C` | ALH 0x002 = link 0, PDI 2, "SDW0-Capture", BE id 4 | 48 kHz, 2 ch, s24le DAI |
| 6–8 | 5–7 "HDMI 1–3" | `PCMnP` → buf → PGA → buf → `HDAn.OUT` | iDisp1–3 (HDA link DMA), BE 5–7 | phase 3 |

All pipelines are low-latency, with a 1000 µs period on core 0 and priority 0. The PCM capabilities come from `CAPABILITY_FORMAT_NAME(s32le)` = `S32_LE,S24_LE,S16_LE` [V]. `EXT_AMP_REF` only shifts the BE ids here; there is no feedback capture pipeline in this template [V].

**Static encoding.** Use C tables of IPC3 structs, sent in order at stream open:

1. `SOF_IPC_TPLG_PIPE_NEW` (`sof_ipc_pipe_new`) for each pipeline. Then `COMP_NEW` for each widget: `sof_ipc_comp_host`, `sof_ipc_buffer` (`BUFFER_NEW`), `sof_ipc_comp_volume`, `sof_ipc_comp_process` (demux, with its `sof_mux_config` blob) and `sof_ipc_comp_dai`.
2. `COMP_CONNECT` for each graph edge, then `PIPE_COMPLETE`.
3. `SOF_IPC_DAI_CONFIG` with `sof_ipc_dai_alh_params` (rate 48000, channels 2, and the `stream_id` taken from the Cadence PDI allocated for each link).
4. At `trigger`: `STREAM_PCM_PARAMS` (host page table, format, rate) and then `TRIG_START`.

Each table row is `{ipc_cmd, struct, size}`, built from macros at compile time. The phase 1 simplification is to drop `EQIIR5.0` (connect `BUF5.2` straight to the PGA); that saves the coefficient blob.

**[I] Channel mapping across the two links.** Is it 2 channels per link (the demux sends full stereo to both, and each amp's port takes one slot)? Or 1 channel per link? The topology declares 2 channels per ALH. Linux `soc_sdw_utils.c` splits the codec `ch_mask` by number of codecs. Settle this on hardware first.

**Later: topology parser.** It reads ALSA `snd_soc_tplg_*` sections (the header is in alsa-lib's uapi `asoc.h`; check its licence before reusing) and maps SOF vendor tuples to the IPC3 structs. Linux `sound/soc/sof/topology.c` and `ipc3-topology.c` are dual-licensed and can be derived; the ASoC parser `soc-topology.c` is GPL. With the parser, phase 2 machines need only a machine table: link mask + `_ADR` set → `.tplg` name. Rebuild that table from ACPI facts; do not copy the GPL `soc-acpi-intel-*-match.c`.

## 7. SoundWire

**Enumeration.**

- Walk `\_SB.PC00.HDAS.SNDW` with ACPICA, reading `mipi-sdw-master-count` and the `mipi-sdw-link-N-subproperties` data nodes [V: these are the property names `intel-sdw-acpi.c` / `mipi_disco.c` read].
- Its children with `_ADR` are the peripherals. Each `_ADR` encodes:
  - link ID
  - unique ID
  - manufacturer (0x025D, Realtek)
  - part ID (0x1316, 0x0714)
  - class
- **[V] FreeBSD's ACPI layer can't read these properties.** FreeBSD `acpi.c` parses only the device-properties UUID (`daffd814…`). It does not parse the hierarchical data extension (`dbb8e3e6…`) that DisCo uses, and only for devices on the `acpi` bus. So SoundWire.kext carries its own small `_DSD` walker over `AcpiEvaluateObject`.
- At bus reset, peripherals report on the Cadence status registers. The master reads `DevId_0..5`, matches it to `_ADR` and assigns a device number (1–11).

**Register access.** Use the Cadence command FIFO (read/write/ping), with SCP_AddrPage paging, because both codecs have `paging_support` [V].

**Stream state machine.** Copy Linux's states [V]: `ALLOCATED → CONFIGURED → PREPARED → ENABLED → DISABLED → DEPREPARED → RELEASED`.

- Prepare computes the frame shape and port parameters (offsets, hstart/hstop, block packing).
- It programs DPn on both the master and the peripheral, runs the channel-prepare handshake, and does a bank switch.
- Enable sets ChannelEn and switches banks again.

**Bandwidth.** Read `mipi-sdw-max-clock-frequency`, `mipi-sdw-default-frame-{row,col}-size` and `mipi-sdw-clock-frequencies-supported` from DisCo. Pick rows from `{48, 50, 60, 64, 75, 80, 125, 147, …}` and cols from `{2…16}` (`stream.c` tables [V]); `generic_bandwidth_allocation.c` (dual) is the algorithm reference. **[I]** Phase 1 can fix one shape that fits 2×s24 at 48 kHz on each link, for example 50×4 at a 4.8 MHz bus clock (a 48 kHz frame rate). Read the real clock from ACPI.

**Multi-link aggregation.**

- The amp stream spans links 1 and 2 (`spk_l_endpoint` and `spk_r_endpoint`: `aggregated=1`, `group_id=1`, positions 0/1, in `soc-acpi-intel-adl-match.c` [V]).
- Linux handles this with `bus->multi_link`. It programs both links, then fires one SHIM `SYNCGO` so the bank switch lands in the same frame on both (`intel_bus_common.c`, `intel.c` `sdw_intel_sync_go` [V]). Phase 1 implements exactly this path.

**Clock stop:** not in phase 1. The bus runs while any stream is open, and is reset on the next open.

**Reference files:**

- Dual-licensed, may derive [V]: `drivers/soundwire/{bus,stream,cadence_master,intel,intel_init,intel_bus_common,intel_auxdevice,mipi_disco,generic_bandwidth_allocation}.c`, `include/linux/soundwire/{sdw,sdw_intel,sdw_registers}.h`.
- GPL, reference only: `irq.c`, `debugfs.c`, `bus_type.c`.

## 8. Codecs (RealtekSdw.kext)

The Linux drivers are **GPL-2.0-only** [V]: `sound/soc/codecs/rt1316-sdw.c`, `rt715-sdca.c` and `rt715-sdca-sdw.c`. Use them to learn the hardware behaviour, then write the code fresh.

**SDCA addressing.** `SDW_SDCA_CTL(fun, ent, ctl, ch)` and `SDW_SDCA_MBQ_CTL(reg) = reg | BIT(13)` are in `sdw_registers.h`, which is dual-licensed and so usable [V].

**MBQ (multi-byte quantities).** Write the MSB to the `BIT(13)` alias first, then the LSB to the base address. Read the same way. This is from the SDCA spec; Linux `regmap-sdw-mbq.c` is GPL-2.0, so write our own small helper.

**RT1316** (function `FUNC_NUM_SMART_AMP`) needs, as summarised from the reference:

1. A software reset (`0xc000 ← 0x02`).
2. A vendor "blind write" table of about 70 lines.
3. The SDCA controls:
   - Power: set `REQ_POWER_STATE` = PS0 on PDE23, PDE22 and PDE24 (and PDE27 in the reference) on stream start, and PS3 on stop.
   - Mute: unmute FU21 L/R.
   - XU24 bypass and the UDMPU21 cluster.
4. DP1 sink set up for the stream.

**RT714** (handled by `rt715-sdca`, function `FUN_MIC_ARRAY` = 2):

- Set the sample-rate controls (`CS` / `FREQ_IND`).
- Unmute and set gain on the ADC feature units (FU, MBQ volume registers).
- Power the PDEs.
- Set up DP4/DP6 (source).

**[I] Phase 1 policy.** Set fixed volumes on the codecs and expose only the DSP PGA in the mixer.

## 9. pcm(4) bridge

IntelSOF registers one `pcm` device with a play channel (Speaker, pipe 3) and a record channel (Microphone, pipe 5), through the FreeBSD `channel_if.m` and `mixer_if.m` methods (`sys/dev/sound/pcm/` in releng/15.0 [V]).

- **Formats:** S16_LE, S24_LE and S32_LE at 48 kHz, 2 channels. Report only 48 kHz; pcm's feeders resample everything else.
- **Buffers:** a 2-period minimum. Use the HDA stream BDL with blocksize = period. Read the position from the HDA stream LPIB/DPIB (as `hdac` does) or from the SOF stream mailbox.
- **Mixer:** `vol` maps to "3 Master Playback Volume" and `rec` to "5 Master Capture Volume", sent as `SOF_IPC_COMP_SET_VALUE` (`ipc3-control.c` semantics). `mute` maps to the capture switch and to the playback volume at 0.
- **Linux apps** (Chromium, Jitsi) go through alsa-lib's OSS plugin to `/dev/dsp` [G]. FreeBSD's `virtual_oss` is in base in releng/15.0 (`usr.sbin/virtual_oss` [V]) for routing and loopback.

## 10. Power

- **Phase 1:** D0 from attach to detach. On the first open, power the DSP and the SoundWire links; keep them up while the device is open. No runtime PM, no D0i3, no clock stop. Suspend is refused, or done by full teardown and re-boot of the DSP on resume.
- **Phase 3:** runtime D3 after an idle timeout. That means DSP context loss and a reload (Linux keeps an IMR boot fast path, `hda_dsp_boot_imr`), SoundWire clock-stop mode 0/1 with wake, and ACPI S0ix/S3 hooks. Bossart's warning [G] applies here: Linux gets this sequencing from DAPM, so NextBSD must write it explicitly.

## 11. Firmware packaging

**Source.** [thesofproject/sof-bin](https://github.com/thesofproject/sof-bin), with `LICENCE.Intel` at its root [V].

- **[V] Firmware file.** The last **IPC3** ADL firmware is `v2.2.x/sof-v2.2/sof-adl.ri`, a symlink to `intel-signed/sof-adl.ri`. A `community/` variant also exists.
- **[V] Topology file.** The newest copy of the topology is `v2.2.x/sof-tplg-v2.2.3/sof-adl-rt1316-l12-rt714-l0.tplg`.
- **[I] Later releases are IPC4.** From v2.5/2.6 the ADL directories also hold `dsp_basefw.bin`, so they look like IPC4 builds.
- **Repo layout.** These go in `firmware/intel/sof/` and `firmware/intel/sof-tplg/` with `LICENCE.Intel` and a provenance note, per `firmware/README.md` [V].

**Bundle path.** Install them as `IntelSOF.kext/Contents/Resources/firmware/intel/sof/sof-adl.ri`, plus `…/intel/sof-tplg/*.tplg` once the parser lands.

**[V] How NgUbt and IntelIwlwifi bundle firmware.** Both use `KEXT_FIRMWARE` in `kext.env`:

- NgUbt: `"intel=intel/ibt-* intel=LICENCE.ibt_firmware rtl_bt=…"`.
- IntelIwlwifi: `"intel/iwlwifi LICENCE.iwlwifi_firmware"`.

`tools/kexts.sh` copies them from linux-firmware into `Contents/Resources/firmware[/<subdir>]`. **Note:** this mechanism fetches from linux-firmware. The audio repo keeps its own copy under `firmware/`, so its build needs an equivalent copy step. **[I]** linux-firmware also carries `intel/sof/`, an alternative source.

**[V] How firmware(9) finds the file.** nextbsd-kernel `patches/0004-NextBSD-search-firmware_path-for-raw-firmware-images.patch` changes `try_binary_file()`:

1. It searches the `firmware_path` kenv.
2. Then, for every loaded kext, it searches `<bundle>.kext/Contents/Resources/firmware/<imagename>`. The bundle path comes from the linker file's path (`…/Contents/MacOS/…`).

So `firmware_get("intel/sof/sof-adl.ri")` finds the file inside IntelSOF.kext with no configuration.

## 12. Debugging and test plan

**Tools:**

- **IPC log.** A `dev.intelsof.0.debug` sysctl that logs every IPC header and reply (and payloads at level 2). Plus `ktr(4)` points on doorbells.
- **DSP trace.** IPC3 DMA trace (`hda-trace.c` is dual; `trace.c`/`ipc3-dtrace.c` are GPL, reference only), exposed as a read-only character device that `sof-logger` (from sof-bin `tools-v2.2`) can decode with the matching `.ldc`. Phase 1 fallback: dump the debug window and the ROM/FW status registers on a timeout or panic. "mtrace" is the IPC4 equivalent and arrives with IPC4.
- **SoundWire.** A sysctl tree for each link: peripheral status, the DevId read, and the frame shape. A `sdwctl`-style register peek and poke through ioctl, root only.
- **ACPI/NHLT dump.** A userland `sofinfo` tool:
  - print the SNDW links and peripheral `_ADR`s, decoded;
  - print the DisCo properties;
  - print NHLT endpoints.
  - **[V]** ACPICA defines `ACPI_SIG_NHLT`, and `acpidump -dt` with `iasl` disassembles tables. **[V]** `acpidump` itself does not decode NHLT.

**Test plan on the XPS 9320:**

1. `hdac` stays off (override B). IntelSOF attaches, and `fw_ready` is logged with its ABI version.
2. All three peripherals are enumerated: link 0 RT714, links 1 and 2 RT1316. Their DevIds match `_ADR`.
3. Tone: play a 1 kHz sine at 48 kHz S16 stereo (`cat tone.raw > /dev/dsp`). Test L/R separately to check the aggregation mapping. Check that SYNCGO leaves no glitch at start/stop.
4. Mic loopback: record 10 s through `/dev/dsp`, play it back, and look at the spectrum with `sox`. Check that the gain and switch controls take effect.
5. `mixer vol` and `mixer rec` steps are audible, and mute works.
6. 100 open/close cycles plus overnight playback: no IPC timeouts and no xruns.
7. Linux apps: `speaker-test` and `arecord` through alsa-lib's OSS plugin, then a Chromium + Jitsi call with full duplex.

## 13. Risks and open questions

| # | Item | Notes |
|---|---|---|
| R1 | **Firmware signing** | **[I]** Production ADL laptops accept only the Intel production-key build (`intel-signed/`). The `community/` build would fail ROM authentication, which shows up as `HDA_DSP_ROM_CSE_*` errors [V: the codes are in `hda.h`]. We ship it unmodified, so we cannot patch the firmware. |
| R2 | **NHLT DMIC config for RT714** | **[I]** Not needed. RT714 sits on SoundWire (ALH), not the PCH DMIC, and IPC3 ALH DAIs carry no NHLT blob. NHLT matters for the `hdac`-vs-SOF decision (ONLY_IF_DMIC) and for IPC4. To confirm: dump NHLT and check whether it lists a DMIC endpoint. |
| R3 | **HDMI codec in DSP mode** | `hdac` currently finds *no* codecs. **[I]** The iDisp codec probably appears only after the display driver powers the audio well (i915 `audio_component` in Linux). The `0AF3` quirk sets `SOF_SDW_TGL_HDMI` [V], so Linux expects HDMI. This is deferred to phase 3, and needs coordination with the drm-kmod kext. |
| R4 | **IPC3 vs IPC4** | Linux defaults ADL to IPC3 but supports both (`ipc_supported_mask` [V]). IPC3 firmware for ADL is frozen at v2.2.x: there will be no fixes. MTL and later need IPC4 (and NHLT blobs). Keep the IPC layer behind an ops table. |
| R5 | **Clean-room rewrites** | Codec code, the machine table, NHLT parsing, DSP-mode detection, MBQ and HDA stream code must be fresh BSD code (all are GPL in Linux [V]). The RT1316 blind-write table is a list of vendor register values. **[I]** Facts like these are probably not copyrightable, but record its provenance and prefer the Realtek datasheet or the SDCA spec. Keep a "files read" log per commit. |
| R6 | **Testing without a second machine** | There is no serial console on the XPS. Use a persistent `msgbuf` across reboots, dumps to a file (patch 0084), and `dmesg` over ssh. Keep `hdac` as the fallback through a tunable so a bad kext cannot brick audio-less boot. Develop the IPC/topology code with unit tests in userland against recorded IPC transcripts. |
| R7 | Aggregated channel mapping | See §6. The tone test may need changes to the per-amp channel settings. |
| R8 | Upstream drift | Linux SOF code moves fast. Pin the reference commit in each derived file's header. |

## 14. References

**Project and Linux sources:**

- Project: [nextbsd-kernel-extensions-audio](https://github.com/nextbsd/nextbsd-kernel-extensions-audio) and its `firmware/README.md`. Kext rules: [nextbsd-kernel-extensions README](https://github.com/nextbsd/nextbsd-kernel-extensions), `Wlan/kext.env`, `NgUbt/kext.env`, `IntelIwlwifi/kext.env`, `tools/kexts.sh`.
- NextBSD kernel: [firmware(9) kext search patch](https://github.com/nextbsd/nextbsd-kernel/blob/main/patches/0004-NextBSD-search-firmware_path-for-raw-firmware-images.patch), [`iokit_catalogue.c`](https://github.com/nextbsd/nextbsd-kernel/blob/main/src-overlay/sys/dev/iokit/iokit_catalogue.c), [`iocatalogue.h`](https://github.com/nextbsd/nextbsd-kernel/blob/main/src-overlay/sys/sys/iocatalogue.h).
- Linux, SOF: [`sound/soc/sof/intel/`](https://github.com/torvalds/linux/tree/master/sound/soc/sof/intel) (`pci-tgl.c`, `tgl.c`, `cnl.c`, `hda-loader.c`, `hda-dsp.c`, `hda-ipc.c`, `hda.h`), [`sound/soc/sof/`](https://github.com/torvalds/linux/tree/master/sound/soc/sof), [`include/sound/sof/`](https://github.com/torvalds/linux/tree/master/include/sound/sof).
- Linux, SoundWire: [`drivers/soundwire/`](https://github.com/torvalds/linux/tree/master/drivers/soundwire), [`include/linux/soundwire/`](https://github.com/torvalds/linux/tree/master/include/linux/soundwire).
- Linux, DSP detection and ACPI: [`sound/hda/core/intel-dsp-config.c`](https://github.com/torvalds/linux/blob/master/sound/hda/core/intel-dsp-config.c), [`intel-sdw-acpi.c`](https://github.com/torvalds/linux/blob/master/sound/hda/core/intel-sdw-acpi.c).
- Linux, machine table and quirks: [`soc-acpi-intel-adl-match.c`](https://github.com/torvalds/linux/blob/master/sound/soc/intel/common/soc-acpi-intel-adl-match.c), [`sof_sdw.c`](https://github.com/torvalds/linux/blob/master/sound/soc/intel/boards/sof_sdw.c).
- Linux, codecs: [`rt1316-sdw.c`](https://github.com/torvalds/linux/blob/master/sound/soc/codecs/rt1316-sdw.c), [`rt715-sdca.c`](https://github.com/torvalds/linux/blob/master/sound/soc/codecs/rt715-sdca.c), [`rt715-sdca-sdw.c`](https://github.com/torvalds/linux/blob/master/sound/soc/codecs/rt715-sdca-sdw.c).

**SOF project:**

- Topology: [CMakeLists (stable-v2.2)](https://github.com/thesofproject/sof/blob/stable-v2.2/tools/topology/topology1/CMakeLists.txt), [`sof-icl-rt711-rt1308-rt715-hdmi.m4`](https://github.com/thesofproject/sof/blob/stable-v2.2/tools/topology/topology1/sof-icl-rt711-rt1308-rt715-hdmi.m4), [pipeline macros](https://github.com/thesofproject/sof/tree/stable-v2.2/tools/topology/topology1/sof).
- Firmware: [sof-bin](https://github.com/thesofproject/sof-bin) (`v2.2.x/`, `LICENCE.Intel`).
- Maintainers' advice: [SOF discussion #9506](https://github.com/orgs/thesofproject/discussions/9506). Docs: [thesofproject.github.io](https://thesofproject.github.io/latest/).

**FreeBSD:**

- [`sys/dev/sound/pci/hda/hdac.c`](https://github.com/freebsd/freebsd-src/blob/main/sys/dev/sound/pci/hda/hdac.c), [`sys/dev/sound/pcm/`](https://github.com/freebsd/freebsd-src/tree/releng/15.0/sys/dev/sound/pcm), [`sys/dev/pci/pci.c` (`pci_driver_added`)](https://github.com/freebsd/freebsd-src/blob/main/sys/dev/pci/pci.c), [`sys/dev/acpica/acpi.c` (`acpi_find_dsd`)](https://github.com/freebsd/freebsd-src/blob/releng/15.0/sys/dev/acpica/acpi.c), [`usr.sbin/virtual_oss`](https://github.com/freebsd/freebsd-src/tree/releng/15.0/usr.sbin/virtual_oss).

**Specifications:**

- MIPI SoundWire 1.2, DisCo for SoundWire 2.0, and SDCA 1.0 (MIPI Alliance; member access for the full specs).
