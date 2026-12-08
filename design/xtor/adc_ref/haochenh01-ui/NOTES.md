# adc_ref, candidate haochenh01-ui: the same follower at half the current

The topology is the project's native thick-oxide follower with a 1:28 scaled
replica servo, the reference-absent startup clamp and the MOS VCM divider: the
main driver `MDRV` supplies `VREFP`, the fixed-gate `MSINK` takes the pull-down
current, and the 1:28 replica pair `MREP`/`MSREP` sets the operating point, so
the standing current of the whole block is 28x whatever the replica carries.

This candidate changes one thing: how big the devices are for that current.

## What changed

| device | original `many-question` | this candidate | effect |
|---|---|---|---|
| `MREP`, `MDRV` | 64u/800n, nf32, x28 | **256u/800n, nf32, x28** | 4x wider, same length |
| `MSREP` | 16u/500n, nf8 | **8u/500n, nf8** | half the replica current |
| `MSINK` | 64u/500n, nf32, x7 | **32u/500n, nf16, x7** | half the sink current, still 28:1 to `MSREP` |
| divider, servo, caps | unchanged | unchanged | VCM, loop, startup unchanged |

The replica and sink stay a matched 28:1 pair, and `MREP`/`MDRV` stay identical
devices at a 1:28 multiplier ratio, so the servo still sets `VREFP` the same
way. Only the current per unit width changed.

## Why this keeps the transient response

`REF-21` is set by how fast `VREFP` is replenished during the decision windows,
i.e. by the follower transconductance: `gm ~ sqrt((W/L) * I)` in the square-law
region. The model set gives `nch_na18` a shortest allowed length of 720 nm, so the
length cannot be shortened (a 400 nm version is rejected at read-in), and the
width is the only lever. Quadrupling `W` and halving `I` leaves `gm` where it
was while the standing current halves:

- power: **25.0 mW** at `tt_nom_27` (13.909 mA on AVDD18) against 47.0 mW
  (26.134 mA) for the original, and 37.8 mW worst case (21.011 mA at
  `ff_high_m40`) against 72.5 mW.
- the gate load on `VG` is `W*L*Cox`, and `W*L` grew 4x, so the servo now drives
  about four times the gate capacitance; the compensation caps are left as they
  were and the loop still settles.

## Sizing sweep (tb_ref_replay, ss_low_125 unless noted)

| variant | current | REF-21 | REF-14 | verdict |
|---|---|---|---|---|
| 64u/multi28 (original) | 26.1 mA | 0.9423 | 49.1 | reference |
| 128u, half | 13.9 mA | 1.043 | 53.8 | fails: not enough `gm` |
| 192u, half | 13.9 mA | 0.9934 | 55.6 | passes with no margin |
| **256u, half (this candidate)** | **13.9 mA** | **0.9631** | **69.8** | passes |
| 384u, half | 13.9 mA | 0.956 | 82.2 | better REF-21, worse memory |
| 512u, quarter | 6.9 mA | 1.547 | 84.4 | fails: slew-limited, not `gm`-limited |

The quarter-current point is where the idea stops: with the same `gm` but a
quarter of the current the follower can no longer move the 3.7 pF at `VREFP`
inside a decision window, so 13.9 mA is the floor for this topology.

## Results (45 corners, Spectre APS, ULL v1.8 models)

Worst case per spec over all 45 corners (180 recorded runs, all fresh):

| spec | worst | corner | limit |
|---|---|---|---|
| REF-01 VREFP - VREF_IN (DC, 200 uA) | 1.90 mV | ff_low_125 | -5 .. 5 mV |
| REF-02 VCM | 0.4510 V | ff_low_125 | 0.44 .. 0.46 V |
| REF-04 line regulation | 0.85 mV/V | fs_low_125 | <= 5 mV/V |
| REF-08 noise, 10 kHz - 100 GHz | 69.7 uV | tt_nom_27 | <= 120 uV |
| REF-11 VREF_IN current | 0 uA | all | <= 1 uA |
| REF-12 ENOB loss (charge replay) | 0.0526 bit | fs_low_27 | <= 0.10 bit |
| REF-13 VREFP change, decisions 12..14 | 135.5 uV | ss_low_125 | <= 200 uV |
| REF-14 VREFP p-p before start | 69.8 uV | sf_high_125 | <= 100 uV |
| REF-15 VREFP max during power-up | 0.9775 V | ss_high_m40 | <= 1.1 V |
| REF-17 VCM max during power-up | 0.4888 V | ss_high_m40 | <= 1.1 V |
| REF-19 ready error | 2.63 mV | ff_low_125 | <= 5 mV |
| REF-20 VCM at ready | 0.4513 V | ff_low_125 | 0.44 .. 0.46 V |
| REF-21 decision deviation / tolerance | 0.9631 | ss_low_125 | <= 1 |

`REF-21` is 3.7 % under its limit at the worst corner while the block uses
about half the power; noise is slightly lower than the original (69.7 uV
against 72.9 uV) because the wider follower has the same `gm` with less
inversion.

## Cost

The follower and sink are four times the area (`MDRV` alone is 28 x 256u x 800n
= 5.73e3 um^2 against 1.43e3 um^2), and `VG` carries about four times the gate
capacitance, which the servo has to drive. Both are acceptable here because the
comparator and the CDAC dominate the block area and the noise budget.

Two specs move the other way, both still well inside their limits: the DC error
`REF-01` goes from 0.095 mV to 1.90 mV (limit 5 mV) and the memory term
`REF-14` from 49.1 uV to 69.8 uV (limit 100 uV), because the wider follower
sits at a lower `Vov` and the loop drives a larger gate load.

## Reproduce

```
python -m adcflow sim tb_ref_dc      --view adc_ref=xtor:haochenh01-ui --corners all
python -m adcflow sim tb_ref_noise   --view adc_ref=xtor:haochenh01-ui --corners all
python -m adcflow sim tb_ref_startup --view adc_ref=xtor:haochenh01-ui --corners all
python -m adcflow sim tb_ref_replay  --view adc_ref=xtor:haochenh01-ui --corners all
```
