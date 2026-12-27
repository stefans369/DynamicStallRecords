# Dynamic stall pressure records

Pressure records from two-dimensional dynamic stall tests in the University of Glasgow's 5 ft by 7 ft
low-speed wind tunnel, one array file per test.

`dynamic_stall_records_v1.tar.gz` (release `v1`, 88,477,140 bytes, sha256
`3032a5387310ea8bb3d6a53bf425ef32af441e5d25998bd5d4505df60d30b8f1`) unpacks to `records/` with 3,595
files `<test>.npz`. Each holds:

- `t_s`: time of each sample, seconds
- `alpha_deg`: incidence, degrees
- `q_Pa`: tunnel dynamic pressure, pascals
- `cp`: pressure coefficient at each surface transducer, samples by transducers

The files cover the static, sinusoidal, ramp and turbine-cycle tests of eight sections (NACA 23012,
23012A, 23012B, NACA 0015, NACA 0015 with a short chord, NACA 0018, NACA 0021, SSC-A09) under their
source test numbers, and the static tests on the clean model of five further sections, labelled A to E
and renumbered.

## Source and licence

R. B. Green and M. Giuni, "Dynamic stall database R and D 1570-AM-01: Final Report", University of
Glasgow, 2017, doi:10.5525/gla.researchdata.464, licensed under Creative Commons Attribution 4.0
International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/.

Changes from the source: the text files were converted to 32-bit binary arrays; time was computed from
the sample number and the sampling rate in each file's header; a subset of the tests was taken; five
sections were relabelled and their tests renumbered. These files are shared under the same licence.
