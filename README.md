# Enveloppe Live Reaper

A port of **[Envelop for Live (E4L)](https://github.com/EnvelopSound/EnvelopForLive)**, Envelop's
spatial audio (ambisonics) toolkit for Ableton Live, to **REAPER**, plus a live looping set-up
for performing with a synth in **quadraphony**.

E4L's Max for Live devices (`.amxd`) only run inside Ableton Live. Here they are rewritten as
**JSFX**, REAPER's native plug-in format: nothing to compile, they run on macOS, Windows and
Linux, and every parameter can be automated with REAPER envelopes.

On top of the port there is a **live performance set-up**: an Ableton-style bar-synced looper,
a one-window **Live Panel** to play and move every loop, a subwoofer output, binaural
headphone monitoring and a one-click updater.

![E4L Live Panel](docs/live_panel_preview.png)

> **Quick visual guide (PDF, 10 pages):** [`docs/E4L_Quick_Guide.pdf`](docs/E4L_Quick_Guide.pdf) ·
> full user guide: [`docs/E4L_REAPER_Guide.pdf`](docs/E4L_REAPER_Guide.pdf). Both are also
> installed in REAPER's resource folder › `Data/E4L` by the updater.

---

## Contents

- [What is included](#what-is-included)
- [How it works](#how-it-works)
- [Installation](#installation)
- [Quick start: a live project](#quick-start-a-live-project)
- [The Live Panel](#the-live-panel)
- [Movement (the E4L LFOs)](#movement-the-e4l-lfos)
- [Plug-in reference](#plug-in-reference)
- [Scripts](#scripts)
- [Conventions](#conventions)
- [Differences from E4L](#differences-from-e4l)
- [Repository layout and tests](#repository-layout-and-tests)
- [License and credits](#license-and-credits)

---

## What is included

### Plug-ins (`Effects/E4L`)

| Plug-in | Port of | What it does |
|---|---|---|
| **E4L Source Panner** | E4L Source Panner | Mono/stereo source, polar or XYZ position, spread, distance |
| **E4L Mono Panner** | E4L Mono Panner | One point, with azimuth and elevation LFOs |
| **E4L Stereo Panner** | E4L Stereo Panner | Left/right points, with azimuth, elevation and spread LFOs |
| **E4L Quad Panner** | E4L Quad Panner | Four inputs, LR / X / W spread modes, four LFOs |
| **E4L Multi-Panner** | E4L Multi-Panner | Up to 16 inputs with their own offsets, plus azimuth/elevation and scale LFOs |
| **E4L Master Bus** | E4L Master Bus (decoders) | Binaural (3rd order, IRCAM HRIRs), stereo, quad, octo, 5.1, 7.1, 5.1.2, 7.1.4, ambiX pass-through, optional sub output |
| **E4L Looper** | *(new)* | Bar-synced live looper: record / play / overdub / clear, quantised to the bar |
| **E4L Sub Out** | *(new)* | On REAPER's master: sends the sum of everything to a subwoofer output |
| **E4L Sync Out** | *(new)* | Clock / reset pulses for an analog sequencer, from a free interface output |
| **E4L B-Format Reverb** | E4L B-Format Convolution Reverb | Shared room reverb: a first-order (B-format) impulse response of a real room, with size, rotation, early / late and level |

All of them work in **3rd order ambisonics, 16 channels, ambiX (ACN / SN3D)**, the same format
as E4L and compatible with the IEM Plug-in Suite, SPARTA and others.

### Scripts (`Scripts/E4L`)

| Script | What it does |
|---|---|
| **E4L - New live project** | New project + live template + Live Panel, in one click |
| **E4L - Live Looper template** | Builds the live set-up (synth input, loops, quad master, headphone cue, sub) |
| **E4L - Live Panel** | One dockable window to play everything (see below) |
| **E4L - Update from GitHub** | Downloads the latest version from this repository and installs it |
| E4L - Setup session | Spatialises the selected tracks (no looper): 16 channels, panner, send to the master bus |
| E4L - Add sub to master | Adds the subwoofer output to an existing project |
| E4L - Binaural mix of the session | Turns a session recorded with ● REC into a binaural stereo file |
| E4L ctl - … (81 actions, `Scripts/E4L/Controls`) | Every panel button as an action, for MIDI controllers or keys |

### Not ported (yet)

Spinner, HOA Transform, Multi-Delay, Spatial Slicer, Brownian Delay, Delay Boids, AuraVerb,
the LED / OSC devices. Things REAPER already does (routing between
tracks, recording, export, metering) are done with REAPER itself.

---

## How it works

```
Analog synth ─► SYNTH IN ──────────────────────────────────────► headphones (outputs 7-8)
                   │                                                    ▲
                   ▼                                                    │
              LOOP 1..n  (E4L Looper + E4L Panner) ─┐                  │
              AUDIO 1..n (looped file + E4L Panner) ─┼─► E4L Master ───┴── CUE (binaural)
              LIVE 1..n  (live input + E4L Panner) ──┤   (Master Bus = Quad)
                 (sends) ─► REVERB (B-Format Reverb) ┘
                                                              │
                                                              ▼
                                                        REAPER master ─► outputs 1-4 (speakers)
                                                        + E4L Sub Out ─► output 5 (subwoofer)
```

- Every source track carries an **E4L panner** that encodes it into 16 ambisonics channels
  (where the sound comes from). All of them are sent to the **E4L Master** track.
- **E4L Master Bus** decodes the ambisonics mix to the speakers. Changing one option (quad,
  binaural, 5.1, 7.1.4…) changes the whole output; panners and automation stay the same.
- **CUE** decodes the same mix to binaural for the headphones, so you hear the loops in 3D while
  you play. The synth input goes to the headphones only, never to the speakers, until you record it.
- **E4L Sub Out** on REAPER's master sends everything that reaches the master to the sub.
- **REVERB** (optional, + REVERB in the panel) is one room reverb shared by every track through
  sends; it returns to the E4L Master in ambisonics.
- **SYNC OUT** (optional, + SYNC in the panel) sends clock / reset pulses to an analog sequencer.

Quad speaker order (as in E4L, clockwise): **1** front-left (−45°), **2** front-right (+45°),
**3** rear-right (+135°), **4** rear-left (−135°).

---

## Installation

1. Download this repository (**Code › Download ZIP**) and unzip it.
2. In REAPER open the resource folder: action list (`?`), search **resource path**, run
   *Show REAPER resource path in explorer/finder*
   (macOS: `~/Library/Application Support/REAPER`, Windows: `%APPDATA%\REAPER`).
3. Copy the folders **`Effects`**, **`Data`** and **`Scripts`** into it, **merging** with the
   existing folders:
   - `Effects/E4L` – the plug-ins
   - `Data/E4L` – HRTF filters for the binaural decoder
   - `Scripts/E4L` – the scripts
4. In REAPER's FX browser press **F5** (Mac laptops: **fn + F5**). The plug-ins show up as `JS: E4L …`.
5. Load **E4L - Update from GitHub** once (*Actions › Show action list › New action › Load
   ReaScript…*) and run it: it installs the latest version and puts every E4L script and the
   `E4L ctl` MIDI actions in the action list for you.

### Updating

Run **E4L - Update from GitHub**. It downloads the latest `main` (curl + unzip on macOS/Linux,
PowerShell on Windows), replaces only `Effects/E4L`, `Data/E4L` and `Scripts/E4L`, tells you when
you are already up to date, registers new scripts in the action list, removes scripts that are
no longer used, restarts the Live Panel and offers to reopen the project so the new plug-ins
are loaded (loops recorded in memory are lost when the project is reopened).

---

## Quick start: a live project

1. Set up the audio interface (*Settings › Audio › Device*) with outputs 1-4 for the speakers.
2. Run **E4L - New live project**. In the dialog:

   | Field | Default | Notes |
   |---|---|---|
   | Loop tracks to add | 8 | |
   | Synth input (first channel) | 1 | interface input of the synth |
   | Synth input: 1 mono 2 stereo | 1 | |
   | Headphones output (first channel) | 7 | outputs 7-8; set the interface's headphone source to them |
   | Loop panner: 1 Mono 2 Stereo | 1 | |
   | Sub output (0 = none) | 5 | |
   | Sync pulse output (0 = none) | 0 | output for an analog sequencer's clock (also later with + SYNC) |

   It creates `SYNTH IN`, `LOOP 1-8`, `E4L Master` (quad) and `CUE (headphones)`, configures the
   master (outputs 1-2, 3-4 and the sub on 5), measures the recording latency compensation and
   opens the Live Panel.
3. Set the **tempo and time signature** (double-click them in the transport bar).
4. Press **play** (space bar). The running project is the "global loop": every loop follows its bars.
5. Play the synth (headphones only), then press **REC** on a loop: it waits for the next bar,
   records the chosen number of bars and starts playing it, spatialised, on the speakers.

**Headphones on an Avid Mbox Pro (3rd gen):** each headphone output has its own mix. In the Mbox
control panel, set *Headphones A* to the computer's outputs 7-8.

**Note:** recorded loops live in the plug-in's memory. They are **not saved** with the project
(set-ups, positions and movements are). Render the project to keep a performance.

---

## The Live Panel

One window, dockable in REAPER (right-click the top area), to play the whole set-up without
opening any plug-in.

- **Header:** big bar . beat counter, beats of the bar, a 4-bar phrase indicator, **IN** level
  meters for every interface input, tempo, **● REC** (records the session, see below),
  **PLAY / STOP** (STOP goes back to bar 1), **PAUSE** (freeze; PLAY continues), **STOP ALL LOOPS**.
- **Toolbar:**
  - **+ LOOP** – another loop track.
  - **+ AUDIO** – a pre-recorded file on a new `AUDIO n` track, looped from bar 1. If it is close
    to a whole number of bars it is fitted to the tempo (pitch preserved). It starts muted and
    enters on the next bar with **PLAY**. Files can also be dragged from the Finder onto the
    panel. The panner follows the file: mono → Mono Panner, stereo → Stereo Panner (L/R on
    speakers 1-2), quad → Quad Panner (each channel on its speaker), 5+ channels →
    Multi-Panner. **DELETE** (click twice) removes the track.
  - **+ INPUT** – another interface input (`SYNTH IN 2`…). Loops record **ALL** inputs by
    default; each loop's input button switches between **ALL**, **IN 1**, **IN 2**…
  - **SAVE / LOAD TEMPLATE** – save / load the set-up (tracks, inputs, audio files,
    positions, movements, tempo) in `E4L_Templates` inside the resource folder, to move from one
    piece to the next.
  - **NEW TEMPLATE** – a new live project from scratch.
  - **REC: BAR / BEAT / NOW** – when every loop's REC starts: next bar, next beat or at once.
  - **+ LIVE** – a live input (VCV Rack through BlackHole, another synth…) played in the room,
    spatialised with its own MOVEMENT, not looped: a `LIVE n` track (interface input, mono or
    stereo). Its row: **ON AIR / MUTE** (at once), the input level, MOVEMENT, DELETE. It starts
    muted. To also loop that input, add it with **+ INPUT** as well.
  - **+ SYNC** – adds the `SYNC OUT` track (E4L Sync Out) to a free output (6 on the Mbox Pro);
    afterwards the button (**SYNC**) opens a menu: **Turn sync OFF / ON** (no pulses at all; the
    button then reads **SYNC OFF**), its settings, the output for the pulses (with a warning if
    that output already carries the speakers, the sub or the headphones), or remove the track.
    New projects have no SYNC OUT unless you add it.
- **One row per loop:** state (empty, waiting, recording, playing, stopped, paused), length
  (1-32 bars), input (**ALL** / **IN n**), **REC**, **PLAY**, **PAUSE**, **OVERDUB**, **CLEAR**,
  **MOVEMENT** (movement editor) and the position inside the loop. Record, play and stop are
  quantised to the next bar – or, with the toolbar's **REC: BAR / BEAT / NOW**, REC starts on
  the next beat or **at once** (you sync it). Length **FREE**: REC starts, REC again (the button
  reads END) closes the loop where you press it. **PLAY** starts the loop from its beginning; **PAUSE** silences it at
  once and, pressed again, continues it at once from the exact point where it was paused (like a
  tape: it shifts against the bars by the paused time; PLAY puts it back on the bars).
  Audio rows show where the file is: the bar fills over the file's whole length and the row says
  the time left ("4 bars · 0:12 left"), in orange in its last bar (or last 5 s) – the cue to come
  in with the next thing. Audio rows have **PLAY** / **PAUSE** too (resuming on the next bar from the bar where they were
  paused; the file is moved only while it is silent) and **DELETE**. The movement (LFOs) freezes while REAPER is paused and continues from there.
- **MIDI control:** every panel button is also a REAPER action, `E4L ctl - LOOP 3 REC`,
  `E4L ctl - MASTER PLAY-STOP`, `E4L ctl - LIVE 1 ON-OFF`… (loops 1-12: REC, PLAY, PAUSE,
  OVERDUB, CLEAR; audio 1-6: PLAY, PAUSE; live 1-4; master: PLAY-STOP, PAUSE, REC SESSION,
  STOP ALL LOOPS, REC START). Bind them to a controller: Actions › Show action list › select ›
  Add… › press the button. With the panel open they act exactly like a click; with it closed,
  loops, live inputs and the transport still respond. The plug-in parameters (looper, reverb,
  panners) can also be learnt directly (Param › Learn).
- **Room view**, seen from above: the four speakers and one dot per loop, moving live with its
  animations. Drag a dot to move that loop.
- **REVERB console** (under the room view): **+ REVERB** adds one `REVERB` track (E4L B-Format
  Reverb) shared by every track, fed by sends and going to the E4L Master. Then: **ON / OFF**,
  the **room** menu (the impulse responses in `Data/E4L/ir`), **Size**, **Rotation**, **Early**,
  **Late**, **Level**, and the **Send** of one track: pick it in **Reverb of: ▾** (the menu
  lists every track with its amount) or click a row's name (the selected row gets a blue edge);
  "off" at the left end. The send takes the track's omni (W) signal, post-fader.
- **Keys:** space = play/stop, 1-9 = record on loop 1-9, 0 = stop all loops, Esc = close the editor.

### Movement editor

![Movement editor](docs/live_panel_editor.png)

The **MOVEMENT** button of each loop opens all its spatial controls in the same window:

- **E4L effect menu:** one point (Mono Panner), two points (Stereo Panner) or fixed position
  (Source Panner). Switching keeps the position and animations.
- **Position:** direction ("45° right"), height and distance (shown as dB of attenuation).
- **Automatic rotation:** full turn or swing, free speed ("1 turn every 10 s") or synced to the
  tempo ("1 turn every 4 bars"), clockwise / counter-clockwise, swing depth.
- **Up and down:** the elevation LFO (barely audible in quad: there are no speakers above).
- **Stereo width:** spread and "breathing" (spread LFO).
- **Random movement (inside the room):** the sound wanders along a smooth path between random
  points of the floor plan (not only around the circle; near the centre it spreads over all the
  speakers). A new point every N seconds or every N bars; Area from "near the centre" to "whole
  room". Combines with the rotation; freezes on pause. (Mono, Stereo and Quad panners.)
- **Quick movements:** still, slow turn, 4-bar turn, whirl, front / right / back / left swing,
  wander, wander 1 bar.
- **● REC** (header): records the whole session – what goes to the 4 speakers, after the quad
  decoder – on two tracks `REC 1-2 (speakers)` and `REC 3-4 (speakers)` (REAPER "record output,
  latency compensated"). REC again or STOP ends it; the files go to the project's folder (save
  the project first; the status line shows the folder when REC starts).
- **Binaural version of a recorded session:** run the action **E4L - Binaural mix of the
  session**. It plays the 4 recorded speaker feeds as 4 virtual speakers at their places and
  decodes them to binaural (same HRTFs as the headphones), on a `BINAURAL MIX` track, and opens
  REAPER's Render window already set (that track only, stereo, over the recording, "Session
  binaural" in the project folder): press Render. To listen first, solo `BINAURAL MIX` (it also goes
  to the headphone outputs). Files of an earlier session (e.g. copied to the Desktop): run it in
  any project with no recording and answer Yes – it asks for the speakers 1-2 file, then 3-4.

---

## Movement (the E4L LFOs)

The Mono, Stereo, Quad and Multi panners keep E4L's LFOs and parameters:

| Parameter | Meaning |
|---|---|
| Azimuth LFO Mode | *Cycle*: full 360° turns · *Sin*: swing ± *Depth* around *Azimuth* |
| Elevation LFO Polarity | *Unipolar*: 0 to *Depth* upwards · *Bipolar*: ± *Depth* |
| Time Mode | *Freq*: Hz × *Rate* (negative rate = other direction) · *Sync*: tempo synced |
| Sync (bars) | 1/4, 1/2, 1, 2, 3, 4, 6, 8, 16, 32, 64 bars per cycle |
| Direction | Clockwise / Counter (Sync mode) |
| Spread LFOs | (Stereo, Quad) open and close the image |
| Scale LFOs | (Multi-Panner) expand and contract the whole group; depth −1 to 1 |

In *Sync* mode, while REAPER plays, the LFO phase is locked to the project position (like E4L's
`phasor~ @lock 1`): the movement is identical on every playback and in the render. Any parameter
can also be automated with envelopes or REAPER's parameter modulation.

---

## Plug-in reference

**E4L Sync Out:** reset pulses for an external (analog) sequencer, on its own `SYNC OUT` track
(no master send, output 1 → a free interface output, patched to the sequencer's RESET input).
A pulse on the bar line where an E4L Looper starts recording (so the sequence starts on step 1
with the loop; the looper tells it through shared memory), when REAPER starts from STOP (not
from PAUSE) and optionally every N bars. Output 2: optional clock (1 per bar, 1/2, 1/4 … 1/32,
24 PPQN).
Optional MIDI Start / clock / Stop. Voltmeter Test Signal: a steady square 50 Hz (or DC) at
the pulse level on output 1, to measure with a multimeter the voltage the interface gives. **Output 1 sends = Clock** puts the clock on output 1
instead (1/16 if no rate is chosen) for sequencers that only have a clock input: the first pulse
falls exactly where REAPER starts, so with the sequencer on step 1 when you press PLAY and a
sequence of 1 (2, 4…) bars, every loop starts on step 1. Pulse length, level, polarity and timing offset; a test
button. The interface's latency is already undone by the looper's latency compensation, so
step 1 lands on the start of the loop. Line outputs are usually AC coupled and give ~1.5-2 V:
try a longer pulse or the other polarity if the sequencer does not react.

**E4L Looper:** Length (1-32 bars), Record, Play, Overdub, Clear, Loop Volume, Input Thru,
Recording Latency Compensation (set automatically from the interface latency), Loop Seam
Crossfade (default 50 ms; the end of the loop crossfades into the sound that preceded the
recording). With steady tones the looper also finds the shift, at most half a cycle, that puts
the end of the loop in phase with its start, and reads the loop that much longer or shorter (a
few cents, spread over the whole loop), so the seam has no dip, blip or click. Non-periodic
sounds keep their exact speed. Seam Level Compensation (Auto / Off / Full) only matters when no
phase match is found,
and Start / Stop Fade (default 30 ms). REAPER
must be playing. After STOP, PLAY starts the loops from their beginning on the current bar; after
PAUSE they continue where they were. In the Live Panel, STOP (or the space bar) also goes back to
bar 1 so audio files restart too; PAUSE keeps the position. Maximum loop length about 5 minutes at 48 kHz. Hidden read-only parameters publish its
state for the Live Panel.

**E4L Master Bus:** Decoder, Order Weighting (*In-phase (E4L)* by default, recommended for quad;
*max-rE*; *Basic*), Ambisonics Order, input/output gain, optional Sub Output channel, level and
low-pass. Binaural uses the 25 IRCAM Listen HRIRs shipped with E4L, folded into 16 FIR filters
(`tools/make_binaural_filters.py`); latency 512 samples (1024 at 88.2/96 kHz), compensated by REAPER.

**E4L B-Format Reverb:** convolution with a first-order ambisonic impulse response
(FuMa W X Y Z or AmbiX), on a 16-channel track fed with mono sends (channel 1 = W of each
track); it outputs first-order ambiX, decoded by the Master Bus like everything else, so the
reflections come from around the room. Room (any 4-channel B-format WAV dropped into
`Data/E4L/ir` appears in the menu), Size 50-150 % (resamples the response: smaller / larger
room), Rotation / Pitch / Roll of the reflections, Early Reflections and Late Reverb levels
(split at about 170 ms), Length (shorter = less CPU), Low / High Cut, Reverb Level. Partitioned
FFT convolution, 256 samples of latency, about 20 % of one core for a 10 s room; the response
is rebuilt (a second or two, "building…") after a change of room, size or length.

**E4L Sub Out** (on the master): sub output channel, which master channels to sum (1-4 quad, 1-2,
1-6), level, optional 24 dB/oct low-pass, mute.

**Quad Panner spread modes** (as in E4L): *LR* square, *X* rear pair crossed, *W* fan
(E4L's non-linear W1/W2 curves).

---

## Scripts

All scripts are Lua ReaScripts; `e4l_lib.lua` and `e4l_control.lua` are shared code, not
actions. The live template, the panel and the updater keep their settings in the project
(`E4L` project ext-state) and in REAPER's ext-state (`E4L_LivePanel`, `E4L_Update`).

---

## Conventions

- **Azimuth** (as in E4L): 0 = front, +90 = right, −90 = left, ±180 = back (clockwise).
- **Elevation:** 0 = ear level, +90 = above.
- **Distance:** `distance = Radius × Range`. Inside 1 unit the source becomes omnidirectional;
  beyond it, −1.5 dB per unit. With E4L's defaults (Radius 1, Range 10) a source is 13.5 dB down;
  use Radius = 1/Range (0.1) for full level (the live template does).
- **XYZ** (Source Panner): X = right, Y = front, Z = up.
- **Stereo spread** (as in E4L): left = azimuth − spread and elevation + elevation spread; right
  the opposite.

---

## Differences from E4L

- E4L uses the ICST Ambisonics externals, whose source is not available. The same maths is
  implemented (SN3D/ACN encoding, sampling decoders with order weighting), but decoder levels are
  energy-normalised and may differ slightly from E4L.
- LFOs are computed every 32 samples with linear interpolation (E4L: every 10 ms).
- OSC and Envelop's LED control are not included.

---

## Repository layout and tests

```
Effects/E4L/    JSFX plug-ins (+ e4l_ambix.jsfx-inc, e4l_gfx.jsfx-inc)
Data/E4L/hrtf/  binaural filters (44.1, 48, 88.2, 96 kHz)
Scripts/E4L/    ReaScripts
docs/           quick guide and user guide (PDF), their generators, panel previews
tools/          binaural filter generator, panel preview renderer
tests/          automated tests
```

`tests/run_tests.sh` builds [ysfx](https://github.com/jpcima/ysfx) (an open-source JSFX runtime)
and tests the plug-ins without REAPER: encoding, LFOs, tempo sync, decoders, sub output, and the
looper's timing (bar quantisation, latency compensation, overdub, re-record).
`tests/test_scripts.py` runs the Lua scripts (template, panel, toolbar, movement editor, updater
hand-off) against a mocked REAPER API (requires `pip install lupa`).

---

## License and credits

**GNU GPL v2 or later** (see `LICENSE`), the same license as Envelop for Live, since this is a
derivative work of E4L.

- Envelop for Live © Envelop (envelop.us), Mark C. Slee and contributors. If E4L is useful to you,
  consider [supporting Envelop](https://envelop.us/memberships).
- HRTFs: IRCAM Listen database (subject 1052), as shipped with E4L.
- Reverb impulse response "York Minster": OpenAIR, University of York, CC BY 4.0, as shipped
  with E4L (see `Data/E4L/IR_CREDITS.txt`).
- Encoding and decoding modelled on the ICST Ambisonics tools (ZHdK).
