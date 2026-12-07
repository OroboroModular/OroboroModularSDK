# Changelog

What changed in each version of the Oroboro Modular SDK.

## [Unreleased]

## [0.1.11] - 2026-12-07

- `oromod` for macOS: the release has a macOS archive, one program for Apple silicon and
  Intel Macs, signed and notarized by Apple, beside the Windows and Linux ones.

## [0.1.10] - 2026-12-04

- `oromod check` and `oromod render` read a Sampler's SFZ instrument (a
  `.sfz` file in the samples folder, with its samples) and play each note's
  samples for its key and velocity, as Oroboro Modular 1.17.0 does.
- `oromod check` and `oromod render` take less time on big patches: they
  have the engine's CPU savings made since Oroboro Modular 1.17.0. What
  they render is the same.

- `oromod check` and `oromod render` know Oroboro Modular 1.16.0's modules:
  Studio Out and Studio In (a patch's sound into Oroboro Studio's device
  rack and back, with a Send and a Return number; outside Studio a Studio
  Out is an Out to one of the plugin's output pairs and a Studio In an In),
  and Mod Out by the name it shows under, StudioModulatorOut. A knob a patch
  stores no value for is played at its default as it's turned, as the
  plugin plays it.

- `oromod check` and `oromod render` know Oroboro Modular 1.15.0's modules:
  Mod Out (it sends a patch's signals to Oroboro Studio; in `oromod` it
  does nothing) and CC Out's MIDI 2 mode.

- `oromod check` and `oromod render` know the modules Oroboro Modular has
  added since November 6: the Phase modules (Phasor, Warp, Ratio, Split)
  and the Phase inputs of the VCO, Wavetable, Sampler, Shape and Seq; LPG,
  SallenKey, Chebyshev, Allpass, Recorder, Snap, Repeat, Chord, Meter and
  AttenOne; the Keys' Chan, Press and Timbre jacks, Note Out's MIDI 1, MPE
  and MIDI 2 modes, the Distortion's Diode and Rectify.
- Patches keep what Oroboro Modular saves now: knobs locked from the patch
  mutator (`locked`) and each variation's own amounts of the cables into
  knobs (`amounts` in a variation).
- `oromod check` and `oromod render` take Opus files (`.opus`, and an
  `.ogg` holding Opus) in a Sampler's, Grains' or Convolver's bank and as a
  Wavetable's table, as Oroboro Modular plays them now.

- `oromod check` and `oromod render` no longer crash ("overflowed its
  stack") on a patch with the Comb (`faust/Comb`): the engine of Oroboro
  Modular 9166548 makes Faust modules on the heap, and oromod works on a
  thread with room for big modules.
- The legacy FltVoice renders at 44.1 and 48 kHz (`--rate`) as at 96 kHz:
  with its Freq at about 90 and up it rang at the highest pitch.
- `oromod check` and `oromod render` know Oroboro Modular's **Core**
  modules (`core/…`): plain-number primitives (Add, Mul, Pow, Sin, Clip,
  Compare, Z1, Phasor, Delay, Table, Latch …), played compiled as in the
  plugin. Before, a patch with them failed the check and rendered without
  them. A Core knob stored past its travel (a number typed in its menu, as
  261.6256 for C4 in Hz) is a note in the check, not an error: the plugin
  plays it as stored.
- The Keys module's **Gain** and **Pan** jacks (a note's own gain and pan,
  as a DAW draws them per note) check and render.
- Renders take less time: the VCO, Wavetable, SVF, Ladder, Noise, LFO,
  ADSR and Delay skip what nothing reads and keep maths that hasn't
  changed, as in the plugin. The sound is the same.
- **Projects of layers are `.orolayers` files**, as Oroboro Modular saves
  them now. `oromod check` and `oromod render` still take your
  `.oroproject` projects from before. Oroboro Studio's projects are
  `.oroproject` files too (zips): given one, oromod says it's an Oroboro
  Studio project and to open it there, instead of failing to read it.

## [0.1.9] - 2026-11-01

- `oromod` reads, checks and renders patches with the engine of Oroboro
  Modular 1.7.0: it knows the modules added since (Shape, Pan,
  Crossfade, Distortion, Dynamics, PitchShift, Convolver, Limiter, Gate,
  Transient, Ensemble, Flanger, Disperser, Formant, Crossover, TranceGate,
  GraphicEQ, TapeStop, Crush, PhaseDist, PitchTrack), the new knobs and
  jacks of the VCO, Wavetable, ADSR, Noise, VCA, Delay, Plate and Sampler,
  and MP3, Ogg Vorbis, FLAC and AIFF samples and tables.
- `oromod check` and `oromod render` take **projects** (`.oroproject`):
  several patches as layers under a master effects patch. The check
  checks each layer's patch and the master's, and every LayerIn's link (a
  layer the project has, a LayerOut there sending as the name it hears);
  the render plays the layers as the plugin does, LayerOuts into LayerIns,
  the master over their mix. `--channel` picks the MIDI channel the notes
  play on. docs/patch-format.md, "Projects".
- A patch imported into Oroboro Modular names the files it plays in your
  samples folder (`samples:Imported/…`). `oromod check` and `oromod
  publish` treat them as samples: if one isn't there, that's a note and
  not an error, and they're never published with the patch.

## [0.1.8] - 2026-10-16

- `oromod` reads, checks and renders patches with the engine of Oroboro
  Modular 1.4.0: it knows the Expr module's new functions (`asin`,
  `acos`, `atan`, `sinh`, `cosh`, `log10`, `rand(a, b)`) and `noise`.
- A module file can carry the module's documentation, a page of
  Markdown that Oroboro Modular shows from the **?** beside the module:
  `oromod build` takes `docs.md` from the crate's folder, `oromod faust
  build` `<Name>.md` beside the source, `oromod rack build`
  `oroboro/<Slug>.md`, and `oromod pack` a file given with `--docs`.
  `oromod check` says it's there (docs/native-modules.md, "Its
  documentation").
- A build added to a module file keeps what the file says of the module
  (its description, licence, web page, documentation) unless the new
  build says otherwise: a `--version` alone dropped the rest.
- `oromod check` passes a patch with the compiled modules built into
  Oroboro Modular (Doppler, Tape, EQ …, `native/Oroboro/…`): it says
  they play in the plugin and not in its renders, where it called them
  modules it skips.
- `oromod check` notes a VCO or Wavetable (in either area, or a part of a
  composite) with a cable into its FM whose values stop before its
  hidden FM knob (knob 3): Oroboro Modular reads that as a patch from
  before the knob was hidden, at 0, and mutes the cable. Stored as 1
  (`[tune, fine, kbt, 1, …]`), the cable's amount sets how deep the FM
  goes; stored as anything else, the note says how far it turns the
  cables down.

## [0.1.7] - 2026-10-15

- `oromod` reads, checks and renders patches with the engine of Oroboro
  Modular 1.3.0: it knows the Utilities modules (Math, Compare, Counter,
  Flip, Pulse), the Expr module's lines and its four outputs, and an LFO
  locked to a stopped clock runs on as the plugin's does.
- A module can send MIDI out of Oroboro Modular (1.3.0 and later):
  `Spec::midi_out()` and `Module::midi_out(send)` in Rust, and a Rack
  module's `midi::Output` (on the output's channel). `oromod check` says
  what a module sends (docs/native-modules.md, docs/rack-modules.md).

## [0.1.6] - 2026-10-11

- `oromod` reads, checks and renders patches with the engine of Oroboro
  Modular 1.2.0: it knows the new Note Out and CC Out modules, the In
  module's Source and the Out module's Out 2, 3 and 4, and a patch from
  before whose VCO, Wavetable, Comb or Notch used its FM knob or input
  reads as the plugin reads it now.

## [0.1.5] - 2026-10-10

- A screen can turn its module's knobs: answer `Screen::knob` for them
  (kept in atomics the module reads), and what's dragged on the screen
  is heard at once and kept in the patch when it's let go
  (docs/native-modules.md, "A screen that turns knobs"). Oroboro
  Modular before 1.1.0 plays such a module but doesn't keep what its
  screen turns.

## [0.1.4] - 2026-10-10

- `scripts/build-all.ps1` (Windows) and `scripts/build-all.sh` (Linux,
  macOS) build a Rust or Faust module in Docker for Windows and Linux,
  each for x86-64 and ARM64, into one module file: run either in the
  module's folder (docs/native-modules.md, "Every platform at once").

## [0.1.3] - 2026-10-05

- The Rack bridge (`rack/include`, `rack/src`) is GPL-3.0-or-later with
  an exception: modules built with it may still be released under any
  licence, closed-source and commercial included
  (`rack/LICENSE-EXCEPTION.md`). The rest of the SDK stays MIT.

## [0.1.2] - 2026-10-05

- `oromod` checks and plays patches with the engine of Oroboro Modular
  1.0.1.

## [0.1.1] - 2026-10-05

- `oromod` has a licence of its own, `bin/LICENSE.txt`: free to use, for
  modules you sell too. The SDK's source files stay MIT.
- Each archive lists the licences of the third-party code in `oromod`, in
  `bin/THIRD_PARTY_NOTICES.txt`.

## [0.1.0] - 2026-10-05

The first release.

- **`oromod`**, ready to run on Windows and Linux (x64 and ARM64): create,
  check, build, install and publish modules.
- **Faust modules**: a `.dsp` file the plugin compiles as it runs, or a
  compiled module built with `oromod faust build`.
- **Compiled modules** in Rust (the `oroboro-module` crate) or C
  (`oroboro_module.h`, module ABI version 1), with saved state, menus,
  MIDI input, jack types, and custom panels with screens and lights.
- **VCV Rack 2 modules**: `oromod rack build` compiles a Rack plugin's
  source, unchanged, into Oroboro modules, with its panel, menu, saved
  state and custom-drawn widgets.
- **Publishing** to the Community Library, which signs every compiled
  build.
