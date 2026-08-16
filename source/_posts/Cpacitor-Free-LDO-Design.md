---
title: Capacitor-Free LDO Design
date: 2026-08-16
categories:
  - Analog IC
tags:
  - LDO
  - CMOS
  - Cadence
  - PSRR
excerpt: >
  Design and simulation of a 65 nm CMOS capacitor-free LDO,
  focusing on PSRR, stability, noise, and low-power operation.
---

## Overview

This project presents the design and simulation of a capacitor-free low-dropout regulator (LDO) in a 65 nm CMOS process.

The design targets low-power applications where the use of a large
external output capacitor is undesirable. The main design objectives
are low quiescent current, high power-supply rejection ratio (PSRR),
low output noise, and stable operation over a wide load-current range.

The circuit was designed and simulated using Cadence Virtuoso with
a TSMC 65 nm CMOS technology.

## Specifications

| Parameter | Value / Target |
|---|---|
| Technology | TSMC 65 nm CMOS |
| Input Voltage | 1.2–1.6 V |
| Load Current | 0–400 μA |
| PSRR Target | < −60 dB |
| PSRR Frequency Range | DC–100 kHz |
| External Output Capacitor | None |

## Architecture

A conventional LDO usually relies on an external output capacitor
to improve transient response and stabilize the feedback loop.

In a capacitor-free LDO, this external capacitor is removed.
Consequently, the internal poles and zeros of the regulator become
critical to loop stability.

The main blocks of the LDO include:

- Error amplifier
- Pass transistor
- Feedback network
- Frequency compensation network
- Feedforward ripple-cancellation path

The compensation strategy is designed to maintain sufficient phase
margin without relying on a large external load capacitor.

## Design Challenges

### Stability Without an External Capacitor

The absence of an external output capacitor significantly changes
the small-signal behavior of the LDO.

The output pole becomes strongly dependent on the load current and
the effective output resistance. Therefore, the loop must remain
stable over the complete load range rather than being optimized for
a single operating point.

A key design requirement is to maintain the desired pole-zero
relationship while avoiding unwanted right-half-plane poles.

For example, the transconductance relationship

$$
g_{mL} \gg g_{m1}
$$

helps maintain the desired frequency response.

The relationship between the transconductances of different stages
also affects the location of higher-frequency poles. In particular,
an inappropriate relationship can introduce a right-half-plane pole
and significantly reduce the phase margin.

### Load Transient and Stability

The LDO is required to operate from 0 to 400 μA load current.

This wide load range is particularly challenging for a
capacitor-free architecture because the output resistance and
therefore the output pole vary significantly with load current.

The stability of the regulator was therefore evaluated at different
load conditions rather than only at the nominal operating point.

### PSRR

Power-supply rejection ratio describes the ability of the LDO to
attenuate disturbances appearing at the input supply.

It can be expressed as

$$
\mathrm{PSRR}
=
20\log_{10}
\left|
\frac{V_{\mathrm{out}}}
{V_{\mathrm{in}}}
\right|.
$$

The design target is a PSRR below −60 dB from DC to 100 kHz.

A feedforward ripple-cancellation technique is used to improve
high-frequency supply-noise rejection.

### Noise

Low output noise is another important requirement for the design.

The integrated output noise is evaluated over the frequency range
from 100 Hz to 10 kHz.

The main noise contributors are associated with the error amplifier,
feedback network, and pass device.

## Circuit Design

### Error Amplifier

The error amplifier compares the feedback voltage with the reference
voltage and controls the pass transistor accordingly.

Its transconductance, gain, and bias current directly affect several
important performance metrics, including loop gain, bandwidth,
stability, and quiescent current.

Therefore, the amplifier must provide sufficient gain while
maintaining low power consumption.

### Pass Transistor

The pass transistor provides the load current and dominates the
output-stage behavior of the regulator.

Its transconductance and output resistance contribute directly to
the loop dynamics and therefore must be considered together with
the compensation network.

### Feedforward Ripple Cancellation

A feedforward ripple-cancellation path is employed to improve PSRR.

The purpose of this path is to generate a compensating signal that
reduces the amount of supply disturbance coupled to the output.

This approach is particularly useful for capacitor-free LDOs because
high-frequency rejection cannot rely on a large external output
capacitor.

### Nested Miller Compensation

Nested Miller compensation is used to control the frequency response
of the multi-stage amplifier.

The compensation network separates the dominant and non-dominant
poles and helps maintain sufficient phase margin over the expected
operating conditions.

The compensation must be carefully designed because excessive
compensation can reduce bandwidth, while insufficient compensation
can result in instability.

## Simulation Results

### DC Performance

The circuit was simulated across the input-voltage and load-current
ranges to evaluate its basic operating behavior.

The quiescent current of the designed LDO is approximately

$$
I_Q \approx 22~\mu\mathrm{A}.
$$

Although this is higher than the original target of 10–15 μA,
the result demonstrates the trade-off between low-power operation,
loop gain, stability, and noise performance.

### PSRR

The PSRR was evaluated from DC to 100 kHz.

The main design objective was to achieve

$$
\mathrm{PSRR} < -60~\mathrm{dB}
$$

throughout the target frequency range.

The feedforward ripple-cancellation path plays an important role in
maintaining high-frequency supply rejection.

### Noise

The integrated output noise from 100 Hz to 10 kHz is approximately

$$
V_{n,\mathrm{rms}} \approx 23~\mu\mathrm{V}.
$$

This result is above the original target of 10 μV and indicates a
trade-off between noise performance and the low-power design
constraints.

### Stability

The regulator was evaluated across the load-current range from
0 to 400 μA.

Particular attention was paid to the transition between light-load
and heavy-load conditions because the output pole changes with load.

An observed oscillation during large load-current transitions
highlighted the sensitivity of capacitor-free LDOs to compensation
and load-dependent pole movement.

## Design Trade-offs

The design illustrates several important trade-offs in low-power
capacitor-free LDO design.

Reducing the quiescent current can decrease power consumption, but
it may also reduce transconductance and loop bandwidth.

Increasing amplifier gain can improve regulation and PSRR, but
additional gain stages introduce more poles and make frequency
compensation more difficult.

Similarly, stronger compensation can improve stability but may reduce
the achievable bandwidth and therefore degrade transient response.

The final design therefore represents a compromise between:

- Quiescent current
- PSRR
- Output noise
- Stability
- Bandwidth
- Load regulation

## Conclusion

A 65 nm CMOS capacitor-free LDO was designed and simulated using
Cadence Virtuoso.

The design targets low-power operation while maintaining high PSRR
and stable operation without an external output capacitor.

The simulation results demonstrate both the advantages and the
challenges of capacitor-free LDO architectures, particularly the
strong interaction between compensation, load-dependent poles,
PSRR, noise, and quiescent current.

The remaining performance gaps also provide clear directions for
further optimization, particularly in reducing output noise and
quiescent current while maintaining sufficient stability and PSRR.