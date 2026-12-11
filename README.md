# FX TRAIN — Oscilloscope reskin

An unofficial alternative interface for Faust's FX TRAIN pack for the Teenage Engineering OP-1 Field running open-field (OS 1.7.3). The original train illustration is replaced by a continuous, four-color oscilloscope showing the audio signal at successive effects in the chain.

![FX TRAIN four-stage oscilloscope on the OP-1 Field](screenshot.webp)

*Actual OP-1 Field screenshot of the version 46 oscilloscope interface.*

## Download

The precompiled version 46 pack will be available from the [GitHub Releases page](https://github.com/iofthebehodler/fx-train-oscilloscope/releases) once the first release is published.

**Installation:** Requires open-field on OP-1 Field (OS 1.7.3). Back up your existing FX TRAIN pack, then replace it with the downloaded `fx train.pack` using the normal open-field installation procedure. Do not install both variants simultaneously.

## Features

- Four color-coded oscilloscope sections, derived from the audio samples at the respective effect stages.
- Nonlinear display gain for more visible motion at ordinary playing levels.
- Compact effect labels and a per-slot CPU LIMIT warning that dims the affected label and trace.
- Existing FX TRAIN effect selection, routing, presets and processing-budget protection retained.

This repository targets development v26, **internal pack version 46**. Later experimental spectral visualizations are not included.

## Source and build

This is a patch-only distribution, not a fork containing every upstream pack. Apply the patch to the exact upstream revision below. It modifies seven source/build files; other upstream assets can remain in the checkout. The build script targets only `fx train.pack`.

Prerequisites: Git, Python 3, a checkout of [open-field](https://github.com/LaP0573/open-field) containing commit `3e33768553450d3ab3c0ad1e5fca589301837e57`, and the Blackfin toolchain described in [the upstream build documentation](https://github.com/LaP0573/open-field/blob/main/docs/build.md).

From this repository's root:

```bash
git clone https://github.com/LaP0573/open-field-packs.git upstream-packs
git -C upstream-packs checkout --detach eb76f11e3192d9f0e1957b1ebb5fc2216b805ed7
git -C upstream-packs apply --check ../fx-train-v46.patch
git -C upstream-packs apply ../fx-train-v46.patch
python3 -I upstream-packs/build.py --open-field /path/to/open-field --out "$PWD/build-v46"
```

The expected output is `build-v46/fx train.pack`. Use a new output directory for each build. Install via the normal open-field pack workflow; replace the existing FX TRAIN pack, rather than installing both variants at once. The patch application was checked against the original archived upstream source; this publication package was not independently compiled on the Blackfin toolchain.

## LFO compatibility

A separately reskinned LFO pack previously intercepted encoder events on hosted open-field effect pages. The fix was implemented in that LFO pack (development v64) by checking actual page ownership before taking input. If using an affected custom LFO build, update it separately. No LFO source or binary is distributed here.

## Credits and license

Based on Faust's [FX TRAIN / open-field-packs](https://github.com/LaP0573/open-field-packs/tree/eb76f11e3192d9f0e1957b1ebb5fc2216b805ed7/fx%20train) and the [open-field](https://github.com/LaP0573/open-field) project. Original copyright and MIT license retained in `LICENSE`. This is an unofficial community modification, not endorsed or supported by Teenage Engineering or necessarily by upstream maintainers.

Custom firmware carries risks, including making a device unable to boot. Use at your own risk and follow upstream installation and recovery instructions.
