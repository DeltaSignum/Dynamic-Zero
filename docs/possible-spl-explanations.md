# Possible explanations for the broadband SPL increase

**How could the DZ prototype produce higher sound pressure while the diaphragm appeared to move less?**

In the [2-inch prototype comparisons](../README.md#measurement-position-matters), the measured DZ advantage over the sealed reference reached about **10 dB at 40 cm** across parts of the low-frequency range. A separate comparison **1–2 cm from the diaphragm** showed about **4–5 dB**. The two differences cannot be added or subtracted to isolate a source.

The impression of smaller diaphragm excursion comes from visual observation. No synchronised displacement measurement establishes how far the diaphragm moved at each frequency. The following possibilities may overlap.

## 1. Pneumatic assistance and braking within each stroke

The “Bi-Engine” idea concerns the timing of the force on the rear of the diaphragm. Pressure left over from the preceding half-cycle might assist motion through mid-stroke, then oppose it as the diaphragm approaches a turning point (+0 or −0). The same pressure could assist the return stroke once the direction reverses.

There is a constraint on this explanation. For sinusoidal displacement at a fixed frequency, smaller excursion also means lower peak velocity and acceleration. A faster mid-stroke and sharper braking with less travel would require a change in waveform. That could change the harmonics without explaining a larger fundamental.

**Test.** Record diaphragm displacement and pressure on both sides of the diaphragm on the same time base. Compare the direction of the pressure force with diaphragm velocity throughout each cycle. Separate the fundamental from the harmonics in both motion and sound pressure.

## 2. Sound radiated through the compensator

The DM Delta Compensator (DMDC) is designed for [air-mass compensation](../DESIGN_PRINCIPLE.md#atmospheric-mass-balance). Calling its radiation a secondary consequence describes the design intent. The magnitude and phase of its acoustic contribution at the microphone remain unknown. Depending on relative phase, the pressure from the opening could reinforce the diaphragm contribution at some frequencies and partially cancel it at others.

**Test.** Measure both sources with a common phase reference. Account for source geometry and propagation to the 40 cm microphone before comparing their predicted sum with the measured pressure. Closing the DMDC also changes diaphragm loading, so an open-versus-closed comparison alone cannot isolate its radiation.

## 3. A change in the balance between internal motion and atmospheric exchange

At small excursions the DMDC may influence pressure with little air passing through the opening. As the diaphragm displaces more air, a larger fraction of that volume may pass through the DMDC. The [state model](state-model.md#atmospheric-exchange-and-playback-level) also considers how motion inherited from the preceding half-cycle could affect this exchange.

**Test.** Repeat the comparison at several drive levels. At each frequency, compare the volume passing through the DMDC in each direction per cycle with the diaphragm’s swept volume. Check whether that ratio changes alongside the measured bass balance. A level-dependent change would need to be demonstrated separately from the broadband difference seen at one drive level.

## What to check first

Repeat the DZ and sealed measurements at matched driver terminal voltage, recording current, diaphragm displacement and microphone pressure simultaneously. Compare the fundamental at each frequency, then repeat at several microphone positions. The measured impedance differs between configurations, so equal voltage alone does not establish equal electrical input power.

The key question is whether the higher fundamental SPL persists with **measurably smaller diaphragm displacement** across the same frequency band. That result would narrow the possible explanations without assigning the gain to any one component.
