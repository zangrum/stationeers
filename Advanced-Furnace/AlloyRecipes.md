# Stationeers Advanced Furnace — `F1`-Verified Alloy Recipe Table

* **Referenced by:** [AF_Recipe_Controller.md](./AF_Recipe_Controller.md) (`IC_UI` / [AF_UI_Controller.ic10](./AF_UI_Controller.ic10), `IC_FURN` / [AF_Furnace_Controller.ic10](./AF_Furnace_Controller.ic10), `IC_AF_LED` / [AF_Status_Displays.ic10](./AF_Status_Displays.ic10))
* **Source:** Verified directly from **Stationeers Stationpedia (`F1`)**.

## Alloy Dial (`DIAL_RECIPE`, `Mode = 11`) Lookup Table (`0`–`11`)

| Dial Setting | LED String (`Mode = 10`) | Alloy / Mode | `F1` Temp Window | Target Temp (`K`) | `F1` Press Window | Target Press (`kPa`) | Ore Ratio | Target Note |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **`0`** | `EXPEL` | **Expel (Gas + Ore)** | — | `0 K` | — | `0 kPa` | — | Evacuates chamber gas (`F_PUMP` On, `SettingOutput = 100`) **and** opens mould (`Open = 1`) to dump ores/reagents. |
| **`1`** | `PURGE` | **Purge / Idle (Gas Only)** | — | `0 K` | — | `0 kPa` | — | Safe boot default. Evacuates chamber gas (`F_PUMP` On, `SettingOutput = 100`), keeps mould closed (`Open = 0`). |
| **`2`** | `STEEL` | **Steel** | `900 – 100,000 K` | **`1,000 K`** | `1 – 100 MPa` | **`2,000 kPa`** | `3x Iron` + `1x Coal` | Conservative low-end above minimum (`+100 K` / `+1 MPa`) to save fuel & gas. |
| **`3`** | `ELECTR` | **Electrum** | `600 – 100,000 K` | **`800 K`** | `800 kPa – 2.4 MPa` | **`1,600 kPa`** | `1x Gold` + `1x Silver` | Conservative low-end temp (`+200 K`); exact pressure midpoint. |
| **`4`** | `SOLDER` | **Solder** | `350 – 550 K` | **`450 K`** | `1 – 100 MPa` | **`1,500 kPa`** | `1x Iron` + `1x Lead` | Exact temp midpoint; conservative low-end pressure (`+500 kPa`). |
| **`5`** | `INVAR` | **Invar** | `1,200 – 1,500 K` | **`1,350 K`** | `18 – 20 MPa` | **`19,000 kPa`** | `1x Iron` + `1x Nickel` | Exact temp & pressure midpoints. |
| **`6`** | `CONSTN` | **Constantan** | `1,000 – 100,000 K` | **`1,150 K`** | `20 – 100 MPa` | **`21,000 kPa`** | `1x Copper` + `1x Nickel` | Conservative low-end above minimum (`+150 K` / `+1 MPa`). |
| **`7`** | `INCONL` | **Inconel** | `600 – 900 K` | **`750 K`** | `23.5 – 24.0 MPa` | **`23,750 kPa`** | `2x Nickel` + `1x Gold` + `1x Steel` | Exact midpoints (**tightest pressure window: `500 kPa` / `± 250 kPa`**). |
| **`8`** | `WASPAL` | **Waspaloy** | `400 – 800 K` | **`600 K`** | `50 – 60 MPa` | **`55,000 kPa`** | `2x Nickel` + `1x Silver` + `1x Lead` | Exact temp & pressure midpoints. |
| **`9`** | `HASTEL` | **Hastelloy** | `950 – 1,000 K` | **`975 K`** | `25 – 30 MPa` | **`27,500 kPa`** | `2x Nickel` + `1x Silver` + `1x Cobalt` | Exact midpoints (**tightest temp window: `50 K` / `± 25 K`**). |
| **`10`** | `ASTROL` | **Astroloy** | `1,000 – 2,000 K` | **`1,500 K`** | `30 – 40 MPa` | **`35,000 kPa`** | `2x Steel` + `1x Cobalt` + `1x Copper` | Exact temp & pressure midpoints. |
| **`11`** | `STELLT` | **Stellite** | `1,800 – 2,500 K` | **`2,150 K`** | `10 – 20 MPa` | **`15,000 kPa`** | `1x Silver` + `1x Silicon` + `2x Cobalt` | Exact midpoints (`N2_HOT` target is **`2,447.5 K`** = `85%` of `+350 K` above `2,150 K`). |

## Global Controller Tolerance & Display Color Bands
All automated regulation (`IC_FURN`) and status coloring (`IC_AF_LED`) currently use the tightest smelting half-widths globally: **`± 25 K`** (Hastelloy `50 K` span) and **`± 250 kPa`** (Inconel `500 kPa` span).

| Metric | `±` Half-Width | **Green** (`≤ 50%` from target) | **Yellow** (`50%–85%` of `±`) | **Red** (`≤ 15%` from edge or outside) |
| :--- | :---: | :---: | :---: | :---: |
| **Temperature (`ΔT`)** | `± 25 K` | `≤ 12.5 K` | `12.5 < ΔT ≤ 21.25 K` | `> 21.25 K` |
| **Pressure (`ΔP`)** | `± 250 kPa` | `≤ 125.0 kPa` | `125.0 < ΔP ≤ 212.5 kPa` | `> 212.5 kPa` |

* **`LED_PREP` Ready Color (`IC_AF_LED`):** **Red (`4`)** in `EXPEL` (`0`), **White (`6`)** in `PURGE` (`1`), **Green (`2`)** when neither gauge is Red (`|ΔT| ≤ 21.25 K` and `|ΔP| ≤ 212.5 kPa`), **Yellow (`5`)** otherwise.
* **Stack Table Sync:** Any target edit here must match the 36-slot `push` lookup table in [AF_UI_Controller.ic10](./AF_UI_Controller.ic10) (indices `0..11` = `K`, `12..23` = `kPa`, `24..35` = `STR("...")` packed ASCII, max `6` chars for `Mode = 10`).
