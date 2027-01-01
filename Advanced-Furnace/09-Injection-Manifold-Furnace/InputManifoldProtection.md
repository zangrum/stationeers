# Furnace Input Manifold Auto-Ignition Guard (`AF_Manifold_Guard.ic10`)

* **Script File:** [AF_Manifold_Guard.ic10](./AF_Manifold_Guard.ic10)
* **Isolated Network:** Behind `XFMR_4` (`Transformer 4` — **Green**) — see [Injection-Manifold-Furnace.md](./Injection-Manifold-Furnace.md)

## Overview & Purpose
This safety controller prevents accidental premature combustion inside the **Orange Insulated Pipe (`AF_IN`)** before gases enter the **Advanced Furnace**.

* **Fuel + Oxidizer Coexistence Guard:** Monitors `PA_AF_IN` (`d0`) every tick (`0.5 s`), summing total fuel (`RatioMethane` + `RatioHydrogen`) and total oxidizer (`RatioOxygen` + `RatioNitrousOxide`).
* **Immediate Emergency Lockout (`> 300 K`):** If **both** fuel (`> 0.002`) and oxidizer (`> 0.002`) are present inside `AF_IN` while pipe temperature exceeds **`300 K` (`~27 °C`)**, the chip immediately slams shut all four fuel and oxidizer Digital Valves (`VALVE_O2`, `VALVE_CH4`, `VALVE_H2`, `VALVE_N2O`) before auto-ignition can rupture the manifold.
* **Zero Labeller Requirements:** Uses direct screw pins (`d0`–`d5`) only; no Labeller names are required.

---

## Pinout Setup (`XFMR_4` Network)

| Pin | Diagram Tag | Device Type | Role |
| :--- | :--- | :--- | :--- |
| **`d0`** | `PA_AF_IN` | Pipe Analyzer | Monitors `AF_IN` temperature and gas ratios (`CH4`, `H2`, `O2`, `N2O`). |
| **`d1`** | `VALVE_O2` | Digital Valve | Controls Oxygen (`O2`) feed into `AF_IN`. |
| **`d2`** | `VALVE_CH4` | Digital Valve | Controls Methane (`CH4`) feed into `AF_IN`. |
| **`d3`** | `VALVE_H2` | Digital Valve | Controls Hydrogen (`H2`) feed into `AF_IN`. |
| **`d4`** | `VALVE_N2O` | Digital Valve | Controls Nitrous Oxide (`N2O`) feed into `AF_IN`. |
| **`d5`** | `Advanced Furnace` | Advanced Furnace | Reference connection to the Advanced Furnace. |

---

## IC10 Code (`AF_Manifold_Guard.ic10`)

```ic10
# Advanced Furnace Input Manifold Auto-Ignition Safety Guard
# Prevents Methane/Hydrogen + O2/N2O auto-ignition inside AF_IN pipe
#
# Device Pins:
# d0: PA_AF_IN  (Pipe Analyzer on AF_IN manifold)
# d1: VALVE_O2  (Digital Valve from Oxygen tank)
# d2: VALVE_CH4 (Digital Valve from Methane tank)
# d3: VALVE_H2  (Digital Valve from Hydrogen tank)
# d4: VALVE_N2O (Digital Valve from Nitrous Oxide tank)
# d5: AF        (Advanced Furnace)

alias paIn     d0
alias vO2      d1
alias vCH4     d2
alias vH2      d3
alias vN2O     d4
alias af       d5

alias rTemp    r0
alias rFuel    r1
alias rOx      r2
alias rTmp     r3
alias rDanger  r4

define SAFE_TEMP_K 300.0
define MIN_GAS     0.002

main:
    yield
    l rTemp paIn Temperature

    # Sum total fuel ratio (Methane + Hydrogen)
    l rFuel paIn RatioMethane
    l rTmp  paIn RatioHydrogen
    add rFuel rFuel rTmp

    # Sum total oxidizer ratio (Oxygen + Nitrous Oxide)
    l rOx   paIn RatioOxygen
    l rTmp  paIn RatioNitrousOxide
    add rOx rOx rTmp

    # Check if Fuel + Oxidizer coexist above safe temperature
    sgt r0 rTemp SAFE_TEMP_K
    sgt r1 rFuel MIN_GAS
    sgt r2 rOx   MIN_GAS
    and rDanger r0 r1
    and rDanger rDanger r2

    bnez rDanger emergency_lockout
    j main

emergency_lockout:
    # Immediately slam shut all fuel and oxidizer valves
    s vO2  On 0
    s vCH4 On 0
    s vH2  On 0
    s vN2O On 0
    j main
```
