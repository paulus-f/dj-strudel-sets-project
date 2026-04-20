---
name: Acid Darkwave Techniques
description: Effective Strudel patterns, effect chains, BPM ranges, and structural templates for acid/darkwave DJ sets
type: reference
---

## BPM Ranges
- Acid Darkwave / Dark Techno: 125–132 BPM (setcps(128/60/4) is the sweet spot)
- Gothic / Doom: 70–95 BPM
- Witch House: 60–85 BPM

## Acid 303 Bass Formula
- `s("sawtooth")` or `s("square")` as oscillator
- `irand(N).sub(7).seg(16)` for randomized low pitch selection
- `.scale("e1:minor")` to keep pitches in key (append octave to root)
- `.rib(46, 1)` for ratchet/gate rhythmic feel
- `.lpf(200–900)` with `.lpq(18–28)` — high resonance is essential
- `.lpenv(slider(X, 0, 8))` so filter sweep is live-tweakable
- `.distort("2.2:.3")` for saturation (first value = amount, second = mix)
- `.orbit(4)` to isolate on its own FX bus

## Sidechain / Duck Pattern
```
s("sbd!4").duck("2:3:4").duckattack(.15).duckdepth(.9)
```
Apply `.duck("2:3:4")` on any element that should pump with the kick.

## Supersaw Pad Template
```
s("supersaw").note("<e4 g4 b3 d4>").detune(1.4).rel(6)
  .beat(2,32).slow(2).fm(1.5).fmh("3")
  .room(1).roomsize(7).lpf(2400).orbit(3)
```
`.beat(N, divisions)` creates rhythmic pulsing gating effect.

## Dark Atmosphere / Pulse Drone
```
s("pulse").note("<e2 b1 g2>").o(6).seg(8).dec(.4)
  .fm(time.range(.5,2.5)).fmh(time.range(1,4))
  .room(1).roomsize(9).lpf(900).pan(sine.slow(7).range(.2,.8)).orbit(5)
```
`time` as FM source creates slow evolving timbral drift.

## Glitch / Degradation Trick
- `.degradeBy(.15)` — 15% random note dropout, good for rebuild sections
- `.speed(perlin.range(.9,1.1))` — pitch wander on percussive elements
- `.lpf(perlin.range(200,1200))` — unstable filter sweep for tension

## DJ Set Section Structure (128 BPM, ~96 bars = ~3 min)
1. INTRO (0–16 bars): kick + sub drone only. No acid. Let room breathe.
2. BUILD (16–32 bars): acid enters with filter closed (lpf ~300). Ghost snare.
3. DROP (32–48 bars): full stack — acid open (lpf ~800+), supersaw, tight hats.
4. BREAKDOWN (48–64 bars): kick drops. Slow arpeggiated acid, pads swell, pulse drone.
5. REBUILD (64–80 bars): kick returns. Acid glitchy (degradeBy), perlin filter sweep.
6. OUTRO (80–96 bars): half-time kick, filter closes, elements drop one by one.

## Key / Scale Choices That Work
- E minor: dark but not oppressive, good sub note at E1
- B minor: colder feel
- D minor: more gothic/dramatic
- `.scale("e1:minor")` — always append octave to root for bass register

## Orbit Assignments (convention)
- orbit(1): drums / percussion
- orbit(2): sub / bass drone
- orbit(3): pads / supersaw
- orbit(4): acid bass
- orbit(5): atmosphere / pulse

## Visualization Helpers
- `._scope()` on kick for waveform monitoring
- `._pianoroll()` on acid bass to see melodic pattern
