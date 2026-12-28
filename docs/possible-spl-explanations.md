# Possible explanations for the broadband SPL increase

**How could the DZ prototype produce higher sound pressure while the diaphragm appeared to move less?**

In the [2-inch prototype comparisons](../README.md#measurement-position-matters), the measured DZ advantage over the sealed reference reached about **10 dB at 40 cm** across parts of the low-frequency range. A separate comparison **1–2 cm from the diaphragm** showed about **4–5 dB**. The two differences cannot be added or subtracted to isolate a source.

The impression of smaller diaphragm excursion comes from visual observation. No synchronised displacement measurement establishes how far the diaphragm moved at each frequency. The following possibilities may overlap.

## 1. Pneumatic assistance and braking within each stroke

The [Bi-Engine hypothesis](dz-bi-engine-analogy.md) concerns the timing of the force on the rear of the diaphragm. Pressure left over from the preceding half-cycle might assist motion through mid-stroke, then oppose it as the diaphragm approaches a turning point (+0 or −0). The same pressure could assist the return stroke once the direction reverses.

There is a constraint on this explanation. For sinusoidal displacement at a fixed frequency, smaller excursion also means lower peak velocity and acceleration. A faster mid-stroke and sharper braking with less travel would require a change in waveform. That could change the harmonics without explaining a larger fundamental.

## 2. Sound radiated through the compensator

The DM Delta Compensator (DMDC) is designed for [air-mass compensation](../DESIGN_PRINCIPLE.md#atmospheric-mass-balance). Calling its radiation a secondary consequence describes the design intent. The magnitude and phase of its acoustic contribution at the microphone remain unknown. Depending on relative phase, the pressure from the opening could reinforce the diaphragm contribution at some frequencies and partially cancel it at others.

## 3. A change in the balance between internal motion and atmospheric exchange

At small excursions the DMDC may influence pressure with little air passing through the opening. As the diaphragm displaces more air, a larger fraction of that volume may pass through the DMDC. The [state model](state-model.md#atmospheric-exchange-and-playback-level) also considers how motion inherited from the preceding half-cycle could affect this exchange.

## Note on measurements

If the proposed state-dependent behaviour exists, the measurement process itself may influence the state being investigated. The suitability of conventional measurement methods for identifying such behaviour remains an open question.
