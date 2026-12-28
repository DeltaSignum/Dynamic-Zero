# Dynamic Zero — Core Design Principle

## Design Principle vs. Physical Interpretation

**The core DZ design principle is the dynamic pneumatic interaction between the loudspeaker diaphragm and the coupled pneumatic system.**

**Diaphragm motion changes the pneumatic state of the system, while that pneumatic state subsequently modifies the mechanical/acoustic load acting on the diaphragm.**

**Measurements show that diaphragm behavior can be altered by controlled pneumatic loading of its rear surface.**

The physical mechanisms involved may include acoustic wave propagation, air-mass inertia, pressure evolution, viscous losses, and their phase relationships — all of which may contribute on different time scales.

**Dynamic Zero does not require the discovery of a new physical phenomenon. Its potential novelty lies in the way known physical phenomena are organised, coupled and maintained across successive half-cycles.**

The theoretical model may be refined as new data arrives, but the underlying DZ design principle remains unchanged.

The geometry itself is also not restricted to the present number of chambers, restrictions, or muffling stages. These are implementation parameters rather than the defining principle of the system.

## Atmospheric mass balance

The DM Delta Compensator (DMDC) is designed to let air enter and leave the pneumatic network. In a conventional bass-reflex enclosure, the designer tunes the port and enclosure to contribute to low-frequency sound output. In DZ, the design goal for the opening is to balance the air mass as the diaphragm moves.

At each turning point (+0 or −0), the diaphragm reverses direction. Pressure differences and air motion from the previous half-cycle can persist. The [working hypothesis](docs/state-model.md#atmospheric-exchange-and-playback-level) is that the amount of air exchanged depends on how closely that inherited state matches the pressure and flow needed for the next stroke, and on the volume of air the diaphragm displaces.

Acoustic radiation is secondary in the design brief. Its [contribution to the measured sound pressure](docs/possible-spl-explanations.md#2-sound-radiated-through-the-compensator) could still be substantial and remains to be measured separately.
