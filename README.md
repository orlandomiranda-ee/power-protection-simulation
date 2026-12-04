# Power Distribution & Protection Simulation

A MATLAB/Simulink model of a single-phase distribution system that applies a short-circuit fault and clears it with an overcurrent relay and circuit breaker.

**MATLAB, Simulink, Simscape Electrical**

![Simulink model of the distribution system with source, transformer, two loads, fault branch and relay logic](docs/circuit.png)

## The system

| Component | Value |
|-----------|-------|
| AC source | 220 V RMS, 60 Hz |
| Step-down transformer | 220 V / 110 V, 10 kVA |
| Load 1 and Load 2 | 10 Ω resistive each, in parallel |
| Fault resistance | 0.001 Ω (near short circuit) |
| Fault applied | t = 0.05 s |
| Relay trip threshold | 50 A |
| Simulation stop time | 0.1 s |

In normal operation the secondary sits at 110 V RMS (about 155 V peak) and the feeder carries 22 A RMS (about 31 A peak) at unity power factor.

## Protection logic

```
Feeder current -> |u| -> Relay (trips at 50 A) -> Breaker control input
```

The relay watches the absolute value of the feeder current. Once it goes above 50 A, the relay output drops and opens the breaker.

The relay's switch-off point is set to -1. Since the absolute value block never outputs a negative number, the relay can never switch back once it trips. That gives a latching trip with no extra logic blocks, the same way a real overcurrent relay stays open until someone resets it by hand.

## Results

### Normal operation

Clean 60 Hz feeder current (left) and load voltage (right) with no fault.

![Normal operation: feeder current about 31 A peak and load voltage about 155 V peak](docs/normal_operation.jpg)

### Fault with no protection

The fault is applied at t = 0.05 s with no relay trip. Feeder current jumps to about 1,500 A peak, limited only by the transformer's leakage impedance, and the load voltage collapses. This run shows what the relay has to protect against.

![Fault without a relay trip: feeder current near 1,500 A peak and load voltage collapsing](docs/fault_no_protection.jpg)

### Relay trip and isolation

With the relay in the loop, the relay output drops from 1 to 0 in under one 60 Hz cycle (16.7 ms) after the fault and stays latched. The breaker opens and the load voltage goes to zero for the rest of the run.

![Relay output dropping from 1 to 0 at the fault and the load voltage going to zero](docs/relay_trip.jpg)

## Running it

You need MATLAB with Simulink and Simscape Electrical (Specialized Power Systems). The model was saved in R2025a.

1. Open `simulation/power_protection_sim.slx`.
2. Check that the stop time is 0.1 s.
3. Click Run, then open the Scope blocks to see the waveforms.

## Repository layout

```
simulation/power_protection_sim.slx   Simulink model
docs/                                 Model diagram and result plots
```

## License

MIT License, see `LICENSE`.

## About

Orlando Miranda, B.S. Electrical and Computer Engineering, New Mexico State University, graduating May 2027.
