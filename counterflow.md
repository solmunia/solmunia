# Counterflow Lab

**Interactive engineering study · JavaScript · Numerical verification**

![Exchanger cutaway beside the model question and two simulator controls](heat.png)

With total pumping power fixed, routing more power to one stream leaves less for the other. The simulator sweeps the split and compares the selected setting with an equal split and the best sampled point. The cutaway shows why heat can cross the wall while the streams stay separate.

## Model checks

Seven local tests passed. One checks both energy balances and the heat transfer bounds across 12,012 operating points. Other cases cover zero flow, equal heat capacity rates, resistance terms, sweep coverage, hydraulic power and a fixed-UA reference problem.

The best point belongs to a finite sweep. The study uses a mathematical model and has no physical test rig measurements.


[Back to selected work](README.md)
