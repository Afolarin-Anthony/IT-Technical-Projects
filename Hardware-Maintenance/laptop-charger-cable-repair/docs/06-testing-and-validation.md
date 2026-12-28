# 06 — Testing and validation

## Test summary

The adapter was checked with a digital multimeter and then tested on the laptop. The available photographs visibly support the initial 19.66 V reading and laptop startup/charging progression. The corrected 19.59–19.60 V readings and 100% battery completion are reported by the project author.

## Electrical measurements

| Stage | Measurement | Result | Evidence status |
|---|---|---:|---|
| Before wiring correction | DC output voltage | 19.66 V | Visible in supplied multimeter photographs |
| After wiring correction | DC output voltage | 19.59 V | Reported by author; no photograph supplied |
| After wiring correction | DC output voltage | 19.60 V | Reported by author; no photograph supplied |
| Nominal output used for comparison | DC output | 19.5 V | Recorded in original project notes; adapter label is not fully legible |

### Voltage comparison

Using the stated 19.5 V nominal output:

| Reading | Difference from 19.5 V | Percentage difference |
|---|---:|---:|
| Initial: 19.66 V | +0.16 V | +0.82% |
| Corrected: 19.59 V | +0.09 V | +0.46% |
| Corrected: 19.60 V | +0.10 V | +0.51% |

These calculations compare recorded readings with the nominal value only. They do **not** determine whether the adapter is within its manufacturer's tolerance because the exact model specification and tolerance were not readable or otherwise verified. The load condition and measurement accuracy are also not documented.

## Functional test

| Check | Result | Evidence status |
|---|---|---|
| Initial laptop power test | Unsuccessful; wiring mix-up identified afterward | Reported by author |
| Laptop startup after correction | Successful | Photograph supplied and author-confirmed |
| Charging progression | 7%, 21% and 97% shown | Photographs supplied |
| Battery reached 100% | Successful | Reported by author; no 100% screenshot supplied |

## Tests not completed or not documented

The following were not established by the available notes or images:

- Output voltage under rated load.
- Output current capability.
- Output ripple/noise.
- Insulation resistance and dielectric withstand.
- Leakage current or other applicable electrical safety checks.
- Temperature rise during sustained operation.
- Mechanical integrity of the cable repair and strain relief under an appropriate inspection/test.
- Long-duration or repeated-use reliability.

## Conclusion of testing

The evidence supports a **successful functional test with the laptop** after the conductor mix-up was corrected. It does not support a claim of formal electrical safety certification, manufacturer-specification compliance under load, or long-term reliability.
