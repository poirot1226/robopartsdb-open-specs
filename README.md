# RoboPartsDB Open Specs (CC BY 4.0)

Normalized, vendor-stated specification dataset (JSON & CSV) covering **69 humanoid robot hardware SKUs** across **27 primary component suppliers**.

Live interactive filters, engineering comparison charts, and the 7-subsystem BOM estimator are hosted at:
- https://robopartsdb.com
- https://robopartsdb.com/actuators/
- https://robopartsdb.com/harmonic-reducers/
- https://robopartsdb.com/sensors/force-torque-sensors/
- https://robopartsdb.com/sensors/3d-lidar/
- https://robopartsdb.com/humanoid-robot-bom/

## Dataset Coverage (`2026.12.29-poc-v3`)

| File | Records | Contents |
| :--- | :---: | :--- |
| `data/parts_specs.json` | 69 | Normalized specs, SI units, pricing status, lifecycle status, and primary datasheet/store URLs |
| `data/parts_specs.csv` | 69 (+1 disclaimer) | RFC 4180 flat CSV export of all 69 SKUs with formula-safe escaping and `vendor-stated` trailer row |
| `data/vendors.json` | 27 (+9 isolated OEMs) | Component supplier profiles with `public_cad_access` and `moq_lead_time` fields plus isolated system OEM list |
| `data/bom_baseline.json` | 4 tiers | Editable 7-subsystem humanoid BOM cost baseline (`Prototype` through `10,000-unit` assumptions) |

## Methodology & Data Integrity Rules

1. **Vendor-stated attribution**: Every numerical specification and price carries `attribution: "vendor-stated"` and links directly to its public manufacturer datasheet or authorized distributor listing (`source_url` / `price_source_url`). Figures are not independently bench-measured.
2. **Unit isolation**: Rotary actuators (`Nm/kg`) and linear roller-screw actuators (`N/kg`) are strictly separated; harmonic reducer backlash is normalized into `backlash_max_arcsec` alongside `backlash_raw`.
3. **Zero vendor images**: This repository distributes structured tabular parameters only (no vendor photos or proprietary PDFs).
4. **Corrections & updates**: Submit a GitHub PR with a primary manufacturer datasheet URL, or report changes via https://robopartsdb.com/contact/.

## License

Data schema and normalized compilation are released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See `LICENSE`. Underlying product specifications remain vendor-stated public facts attributed to their respective manufacturers.
