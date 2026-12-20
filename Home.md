> These are developer notes. To use NextBSD, see the [documentation](https://www.nextbsd.org/documentation/).

# nextbsd-kernel-extensions-audio

Audio kernel extensions for NextBSD, starting with **Intel Sound Open Firmware (SOF) +
SoundWire**: the speakers and microphones of modern Intel laptops, which sit behind
the audio DSP instead of an HDA codec. The first machine is the Dell XPS 13 9320.

## E39: Intel SOF + SoundWire audio
- **[E39 Audio Plan](E39-Audio-Plan)**: the goal, route and licensing; phases 0–3,
  tickets T1–T25 with acceptance criteria; the dependencies and critical path;
  estimates; risks.
- **[E39 Audio Design](E39-Audio-Design)**: the architecture. It covers:
  - the audio path, from `/dev/dsp` to the SoundWire codecs;
  - the kext layout, and the hand-off from the in-kernel `hdac`;
  - DSP bring-up (IPC3), the hard-coded pipeline, SoundWire, the codecs, the pcm(4) bridge;
  - firmware packaging, debugging, and the Linux reference files with their licences.

## Licensing in one paragraph
This repository is BSD-2-Clause. Linux SOF and SoundWire code that is dual-licensed
GPL-2.0/BSD-3 is reused under BSD-3, keeping Intel's notices. Nothing is copied from
GPL-only Linux files; they are a reference only. Firmware lives under `firmware/`,
next to each vendor's own licence. Details are in the
[README](https://github.com/nextbsd/nextbsd-kernel-extensions-audio#licensing).

## Using audio on a SoundWire laptop today
- **USB audio** (USB headsets, DACs, USB-C headphones): `snd_uaudio` is in the kernel.
- **Bluetooth headphones:** `bluetooth pair <addr>`, then `bluetooth audio <addr> a2dp`.
  The headset then takes `/dev/dsp` through virtual_oss.
- **HDMI/DP audio through `snd_hda`:** untested; see T23 in the plan.
