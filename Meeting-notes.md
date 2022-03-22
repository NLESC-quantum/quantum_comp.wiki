## Meeting 2022-03-22

### Agenda:
* Prepare the backlog / plan for next week's sprint
* Proof of concept applications
* Details of the sprint (who when where?)
* Last sprint / finishing the project
* Do we need to extend the duration of the project beyond June 30th?

### Present
* CB
* NR
* JH
* SW

### Minutes

We do not need to extend the project hopefully, but we do still have quite a lot of hours remaining. 

Continue work on redundancy calibration and document the work. Redundancy calibration relies on non-square arrays and the complexity of HHL *may* be a lot lower for that kind of array than using conventional methods. Discussion on scaling of unique versus redundant baselines. The description of the complexity of HHL (https://github.com/NLESC-quantum/quantum_comp/tree/main/redcal#complexity-with-hhl-quantum-algorithm) needs work to clarify the content.

We need a constant factor of redundant baselines for a good speedup using HHL and QC.

Closure calibration is probably a dead-end, but maximum entropy calibration should be further investigated. 
JH will spent left-over time next week on an initial investigation of maximum entropy calibration

NR will work on VQLS for linear solvers

Explore whether Issue #17 is viable or too challenging

We'll reconvene Monday for the sprint kick-off
