# Bi-Engine — From regenerative braking to the next stroke

*What if the force that slows the diaphragm down could also help it start back?*

A hybrid car can recover some of the energy it would otherwise lose as heat in the brakes. In a familiar electric hybrid, a motor acts as a generator during braking. The battery stores the recovered energy until the motor can help drive the wheels again.

One particularly elegant design brought this idea much closer to loudspeaker mechanics.

## PSA HYbrid Air

![Peugeot 2008 HYbrid Air cutaway with the hydraulic drive exposed beside the front wheel](https://upload.wikimedia.org/wikipedia/commons/1/11/Peugeot_2008_HYbrid_air_SAO_2014_0299.JPG)

*Peugeot 2008 HYbrid Air cutaway, São Paulo International Motor Show, 2014. The blue unit beside the front wheel is the hydraulic motor and pump. [Photograph by Mario Roberto Durán Ortiz (Mariordo)](https://commons.wikimedia.org/wiki/File:Peugeot_2008_HYbrid_air_SAO_2014_0299.JPG), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*

In 2013, PSA Peugeot Citroën presented **HYbrid Air**. A petrol engine and a hydraulic motor could drive the wheels separately or together. The ingenious part was how the system stored energy between braking and acceleration.

![During braking the pump pushes oil into the high-pressure accumulator. At launch the flow reverses through the motor.](../images/psa-hybrid-air-cycle.svg)

*Delta Signum schematic of the two phases relevant to DZ. For the vehicle layout and all four modes (air, petrol, combined and regenerative braking), see the [HYbrid Air infographics published by L’argus in 2014](https://www.largus.fr/actualite-automobile/infographie-psa-hybrid-air-les-quatre-modes-de-fonctionnement-a-la-loupe-4413379.html).*

- **Slowing down.** The wheels drove a hydraulic pump. Oil compressed gas in an accumulator. The resistance to compression helped slow the car.
- **At a standstill.** The wheels had stopped, yet the gas could remain compressed.
- **Moving off.** The gas expanded, pushing oil through the hydraulic motor. The motor could deliver torque as the car pulled away, even with the petrol engine off.

The very act of slowing the car prepared it for its next start.

PSA built and tested prototypes, but the programme stalled before series production. In 2015, reports pointed to the difficulty of finding another manufacturer to share the cost of bringing it to market. Peugeot remained open to a partner. The engineering idea is worth remembering even though the car never reached the showroom.

## A loudspeaker reverses direction

Here the analogy takes a turn of its own. A car usually sets off again in the same direction. A diaphragm starts back the other way **every half-cycle**. That reversal means a pressure force can change from braking to assistance without changing its own direction.

In the DZ **Bi-Engine** hypothesis, the voice coil supplies electromagnetic drive. The coupled air can temporarily store energy and return some of it to the diaphragm. The timing of that exchange depends on the motion of the air and the pressure difference across the diaphragm.

Consider a diaphragm moving inward against rising pressure behind it. Suppose the resulting pressure force continues to point outward through the turn.

| Diaphragm motion | Outward pressure force | Power delivered to the diaphragm |
| --- | --- | --- |
| Moving inward | Opposes motion | Negative |
| At the turn | Can still be substantial | Zero |
| Moving outward | Assists motion | Positive |

The other half-cycle gives the **pull** that complements this **push**. If pressure behind the diaphragm falls below the pressure in front, the net pressure force points inward. It can brake the outward stroke and then assist the inward return.

A sealed air spring can do both. The [spring and flywheel analogy](dz_villchur_analogy.md) adds a question specific to the DZ design. How does air still moving in the DM Impulser at one turn affect the timing of the push or pull in the next half-cycle?

The rotary relation $P = \tau \omega$ has a linear counterpart, $P = Fv$. A hydraulic motor can exert torque at zero shaft speed. A pressure difference can exert force at zero diaphragm velocity. Neither condition alone implies maximum torque or force.

## Where timing matters

[Delta Signum](dz-solstice-analogy.md) marks the turn. The diaphragm is momentarily still, yet its acceleration already indicates the direction of the next stroke. Air elsewhere in the system may still be moving.

**Dynamic Zero** is the proposed optimum in the coupling between the diaphragm and the pneumatic energy store. The question is how much of the stored energy returns at a useful point in the next stroke.

An ordinary sealed enclosure also stores and returns energy. What remains open is whether DZ changes the timing and magnitude of that exchange enough to explain any of the [observed difference in sound pressure](possible-spl-explanations.md#1-pneumatic-assistance-and-braking-within-each-stroke).

## Sources on HYbrid Air

- [Peugeot, 2013 — Operating modes and energy recovery](https://www.media.stellantis.com/em-en/peugeot/press/peugeot-bluehdi-hybrid-air-208-hybrid-fe-a-new-technological-and-environmental-lead)
- [L’argus, January 2015 — The search for an industrial partner](https://www.largus.fr/actualite-automobile/psa-fin-de-partie-pour-le-systeme-hybrid-air-5731386.html)
- [BeVolt, September 2015 — Peugeot’s perspective on the programme](https://www.bevolt.com/fr-fr/automobile/actualites/politique/35865-gouvernement-francais-a-t-il-tue-hybrid-air-psa-peugeot-citroen/)
