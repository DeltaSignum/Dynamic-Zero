![Dynamic Zero](images/cover-01.jpg)

<br>

# Dynamic Zero (DZ)
### *(originally referred to as Dynamic Diffuser Mass)*

**A Delta Signum Open Engineering Project**

**Dynamic Zero is an experimental implementation of
Pneumatic Continuity Acoustics (PCA),
an acoustic architecture based on pneumatic state
continuity between successive half-cycles.**

Dynamic Zero explores alternative approaches to loudspeaker design. Rather than treating the enclosure as a passive structure, the project investigates whether acoustic energy normally dissipated behind the diaphragm can become an active part of the system.

The architecture is based on Pneumatic Continuity Acoustics (PCA), an acoustic approach founded on pneumatic state continuity between successive half-cycles. Dynamic Zero operates around dual dynamic reference points (+0 and −0), forming a balanced mechanical-pneumatic system rather than a conventional resonant enclosure.

While currently not a commercial product, the project remains open to future practical applications.

## The First Question — 1 or 0?

**Does it happen at all?**

We built the miniature 2-inch prototype to look for an observable effect of the Dynamic Zero architecture. With the same driver and input signal, would DZ produce a higher low-frequency sound pressure level than the sealed reference?

- **0** — No increase detectable under the test conditions.
- **1** — An observable increase worth investigating further.

The comparisons below showed an increase. That observation alone cannot tell us which physical mechanism produced it.

How large is the effect, when does it occur, and what does it mean for efficiency? These questions and performance optimisation belong to the next stages of development.

## Engineering Summary

- **Prototype** — 2″ driver with a free-air resonance (Fs) of about 160 Hz. The estimated lower operating limit (Fsys) for this prototype is 37 Hz.
- **Measured response** — At 40 cm, DZ produced up to 10 dB higher low-frequency SPL than the sealed reference, with comparable group delay.
- **SHEE** — Subsonic excitation produced harmonics in the audible range. Their contribution to perceived bass remains under investigation.

---

> **Core Design Principle:**  
> The defining principle of Dynamic Zero is documented separately in [DESIGN_PRINCIPLE.md](DESIGN_PRINCIPLE.md).
> 
---

## Origins

![DZ first prototype, circa 2000](images/dz-prototype-2000-10inch.jpg)

*First DZ prototype, circa 2000. 10-inch driver implementation.*

The core architectural ideas behind Dynamic Zero were first implemented around 2000 in a system built around a 10-inch driver.

The project remained dormant for many years. Financial constraints at the time of development, relocation, and the 2008 economic crisis interrupted its development rather than ending it.

The current work began after the original prototypes were found for sale in a Vilnius audio showroom — more than two decades after they were built. That discovery prompted a return to the original architectural framework.

This repository documents the current state of that continuation.

---

## Why?

Conventional loudspeaker systems primarily treat the rear diaphragm wave as an unavoidable by-product that must be absorbed, vented or delayed.

Dynamic Zero explores a different engineering question:

> **Can the rear acoustic wave become a useful system resource rather than an unavoidable loss?**

The project investigates methods for dynamically managing pneumatic energy inside the enclosure instead of simply dissipating it.

This approach may influence diaphragm loading, system behaviour and low-frequency performance while preserving a modular and scalable architecture.

Current implementations represent experimental prototypes intended for research rather than definitive engineering conclusions.

---

## Preliminary Measurements

> **Reading the Block 4 plots** — Compare the red signal trace with the black noise floor. Where the traces approach each other, background noise limits how accurately we can estimate the prototype’s SPL at the microphone.

---

![Block 4 SPL — signal vs. noise floor, 2 Hz–20 kHz](images/block4-workshop.jpg)
![Block 4 SPL — open air](images/block4-open-air.jpg)

*Block 4 configuration (4 Modules, 2" full-range drivers). Red: signal. Black: no-signal noise floor.
MiniDSP UMIK-1, ~50 cm, workshop environment. Sweep 2 Hz–20 kHz.
Outdoor measurements (open air, Tenerife) show consistent results.*

---

## DZ vs. Sealed Box - SPL and Impedance

![DZ vs. sealed box](images/2026_09_25_SPL_impdc_sealed_vs_DZ_rerrace_2_points.jpg)

Same 2-inch driver, same 0.35 L primary volume, same sealed/DZ input.

**Green:** Dynamic Zero\
**Red:** sealed reference

The combined measurement shows two simultaneous changes:

-   the main impedance peak shifts from approximately 200 Hz to 170 Hz
    while increasing from approximately 22 Ω to 25 Ω;
-   the DZ configuration produces approximately 10 dB higher SPL across a broad low-frequency range compared with the sealed reference, while both responses remain similar at higher frequencies.

The important observation is the combination of a downward shift of the
main impedance peak, an increase in its magnitude, and a broadband SPL
increase.

These measurements show that the DZ pneumatic network changes the
electromechanical loading seen by the driver compared with the sealed
reference.

### Measurement Distance — 40 cm

The 40 cm measurement distance was chosen as a practical compromise.

At shorter distances, the result becomes highly sensitive to microphone position relative to the diaphragm and front outlet, and may not represent the combined acoustic output of the system.

At greater distances, environmental reflections and modes become more dominant, while the limited low-frequency output of the 2-inch driver reduces the signal-to-noise ratio.

**This is a comparative DZ vs. sealed-box test. Both configurations were measured under identical conditions, making their relative behaviour the primary observation.**

### Measurement Position Matters

Two microphone positions were used in separate DZ-to-sealed comparisons:

- **Driver near-field (approximately 1–2 cm from the diaphragm):** DZ produced approximately **4–5 dB higher SPL** than the sealed reference. The microphone position was matched between configurations.
- **40 cm measurement distance:** DZ produced up to approximately **10 dB higher SPL** in the measured low-frequency range, with the difference depending on frequency.

The near-field measurement characterizes the local driver response, while the 40 cm measurement captures the combined acoustic output of the DZ system.

These results describe separate comparisons at different microphone positions. **They are not additive** and do not establish independent SPL contributions from the diaphragm and the Dynamic Mass Delta Compensator (DMDC).

The physical explanation for the distance-dependent difference remains under investigation. No 1 m comparison has been measured.

[Possible explanations for the broadband SPL increase](docs/possible-spl-explanations.md) — Working hypotheses and ways to test them.

---

## DZ vs. Sealed Box - Group Delay

![Dynamic Zero — Group Delay](images/group_delay_dynamic_zero.jpg)
*Dynamic Zero.*

![Sealed reference — Group Delay](images/group_delay_sealed_box.jpg)
*Sealed reference.*

Green: Dynamic Zero  
Red: sealed reference

Same 2-inch driver, same input, 40 cm measurement distance, and identical environmental conditions.

Despite the approximately **10 dB broadband increase in low-frequency SPL**, the DZ configuration exhibits practically the same overall group-delay behaviour as the sealed reference, without a corresponding broadband increase in delay.

The sharp fluctuations at very low frequencies are present in both measurements and should not be interpreted as individual system resonances without further verification.

**Key observation:** The increased low-frequency output is achieved without a corresponding increase in group delay relative to the sealed reference.

---

## Key Experimental Observations

- **Subsonic Harmonic Enhancement Effect (SHEE):** In the DZ prototype, subsonic excitation produced higher harmonics in the audible range. The effect weakened as the input frequency approached the driver's free-air resonance (Fs).

SHEE involves nonlinear harmonic generation. The investigation focuses on the spectral structure of these harmonics and their potential psychoacoustic contribution. One hypothesis is that these harmonics may evoke a sense of low bass similar to the effect of a DSP bass enhancer.

[<img src="observations/SHEE.webp" width="180" alt="Spectrum and spectrogram with several rising harmonic bands">](observations/SHEE.webp)

*DZ sweep starting at 10 Hz · Android phone with a miniDSP UMIK-1 microphone.* The lower panel shows several rising bands consistent with harmonics. The starting frequency refers to the input signal. This screenshot alone does not establish how much acoustic output the system produced at 10 Hz.

---

## Research Areas

- Dynamic pneumatic energy management
- Modular acoustic architecture
- Phase coherence and dynamic diaphragm loading
- Low-frequency behaviour below conventional Fs limits
- Large-scale modular array systems
- Experimental measurements and physical modelling

---

## Open Engineering

Dynamic Zero is published as an open engineering project.

The objective is to encourage experimentation, independent verification and collaborative engineering rather than simply publishing finished products.

Successful experiments, unsuccessful experiments and design iterations are considered equally valuable.

This repository does not ask for belief. It provides an engineering architecture, documents its design decisions, and invites independent evaluation.

---


## Documentation

- [Glossary](docs/glossary.md) — Architectural terminology and term definitions
- [Technical Theory & Framework](docs/theory.md) — Core hypotheses, Fd < Fin, +0/−0 architecture, internal mechanics
- [Architecture overview](docs/theory.md#executive-overview) — Four functional nodes of the pneumatic network *(Detailed architecture specification in preparation.)*
- [State model](docs/state-model.md) — Adaptive pneumatic state and distributed physical memory
- [Preliminary measurements](#preliminary-measurements) — SPL, impedance and group delay *(Full measurement report in preparation.)*
- [DIY Guide](DIY/BUILD.md) — Components, sourcing, 3D printing, slicer settings, assembly and wiring

---

## Conceptual Analogies

- [ICE ↔ DZ — Pneumatic Feedback and Timing](docs/dz-ice-analogy.md)
- [Conceptual Continuity: Villchur → Dynamic Zero](docs/dz_villchur_analogy.md)
- [Bellows Analogy — Coupled Pneumatic Mass](docs/dz_bellows_analogy.md)
- [The Solstice Analogy — Delta Signum](docs/dz-solstice-analogy.md)
- [Bi-Engine — Regenerative Braking and PSA HYbrid Air](docs/dz-bi-engine-analogy.md)

---

## Repository Structure

- [Design principle](DESIGN_PRINCIPLE.md)
- [Build guide](DIY/BUILD.md) and [DIY files](DIY/)
- [Documentation](docs/), including the [glossary](docs/glossary.md) and [theory](docs/theory.md)
- [CAD files](cad/), [hardware](hardware/) and [software](software/)
- [Measurements](measurements/) and [observations](observations/)
- [Images](images/) and [website source](index.html)

---

## About Delta Signum

**Delta Signum** is an independent engineering initiative dedicated to experimental system architectures, measurement-driven development and open engineering.

Dynamic Zero is the first public project released under the Delta Signum initiative.

🔗 [deltasignum.org](https://deltasignum.org)  
📬 deltasignumlab@gmail.com

---

## Project Status

Dynamic Zero is an active research project. The architecture continues to evolve through iterative prototyping, measurements and engineering refinement.

---

**Note:** Texts were organized and edited in English with AI assistance.  
All concepts, measurements, and conclusions are the author's original work.

---

## License

Dynamic Zero is licensed under **CERN-OHL-W v2** (CERN Open Hardware Licence Weak Copyleft).

© 2026 Mindaugas Mickus / Delta Signum Lab

The goal of this license is to encourage replication, experimentation, manufacturing, and derivative designs while preserving attribution and project lineage.

See [LICENSE](LICENSE.txt) for details.

For commercial partnerships, custom designs, and author-supported implementations:  
[deltasignumlab@gmail.com](mailto:deltasignumlab@gmail.com)
