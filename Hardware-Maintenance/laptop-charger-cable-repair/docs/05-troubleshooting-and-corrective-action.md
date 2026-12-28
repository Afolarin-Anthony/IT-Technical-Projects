# 05 — Troubleshooting and corrective action

## Initial functional-test failure

After the first reconnection, the adapter produced an initial measured DC output of **19.66 V**. The author considered this reading unexpected relative to the adapter's stated **19.5 V** nominal output. However, the adapter did not initially power the laptop.

Further inspection revealed that the **positive-voltage conductor and the identification/data-signal conductor had been connected to the wrong points** during the first reconnection.

## Corrective action

The author reopened the adapter casing, corrected the conductor connections, checked the DC output again and repeated the laptop test.

## Outcome after correction

- Corrected DC output readings were reported as **19.59 V and 19.60 V**.
- The laptop powered successfully from the adapter.
- The laptop battery charged; the author reports that it reached **100%**.
- Supplied screenshots show battery states of 7%, 21% and 97%. The 100% completion is reported by the author but is not included in the supplied photographs.

## Troubleshooting lesson

**Continuity is not the same as correct connectivity.** A continuity check can show that an electrical path exists, but it does not by itself prove that a conductor is connected to the correct terminal or performs the intended function. A repair therefore needs both electrical checks and a controlled functional test.

## Measurement interpretation caution

The project records 19.66 V before the wiring correction and 19.59–19.60 V after it. The available evidence does not establish why the readings differ. The documentation records the sequence but does not claim that the conductor mix-up caused the voltage difference. Probe locations, measurement repeatability, load conditions and instrument accuracy were not fully documented.
