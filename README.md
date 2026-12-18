# Residential Breaker Panel & Generator Load Reference Dataset

Structured electrical planning specs covering **39 residential load centers**, **40 portable generators & battery stations**, and **44 household appliance running/locked-rotor amp (LRA) profiles**.

> **Interactive Simulator:** Open **[PanelReady](https://panel.cleartoolhub.com)** to drill L1/L2 split-phase balance, AC soft-start LRA drops, UL interlock slot compatibility, and outage runtime curves. *(Planning reference only — always verify electrical work with a licensed electrician and local AHJ.)*

## Files

| File | Records | Description |
| --- | ---: | --- |
| `data/panels.{json,csv}` | 39 | Load center spaces, max circuits, busbar ratings, pole pitch, and OEM interlock kits |
| `data/generators-and-stations.{json,csv}` | 40 | Running/surge watts, output mode, THD %, neutral bond state, tank & weight |
| `data/appliances-lra.{json,csv}` | 44 | Voltage, breaker amps, running watts, RLA/LRA, and soft-start reduction factors |

## Sample Preview (Load Centers)

| Brand | Series | Model | Spaces | Main (A) |
| --- | --- | --- | --- | --- |
| Square D | QO | QO120M100P | 20 | 100 |
| Square D | QO | QO124M100P | 24 | 100 |
| Square D | QO | QO124M125P | 24 | 125 |
| Square D | QO | QO130M150P | 30 | 150 |
| Square D | QO | QO130M200P | 30 | 200 |
| Square D | QO | QO140M200P | 40 | 200 |
| Square D | QO | QO142M200P | 42 | 200 |
| Square D | QO | QO142M225P | 42 | 225 |

## Validation

```bash
npm test
```

## Links & License

- **Live Simulator:** [https://panel.cleartoolhub.com](https://panel.cleartoolhub.com)
- **Studio Hub:** [https://cleartoolhub.com](https://cleartoolhub.com)
- **License:** `CC-BY-4.0` (data) / `MIT` (validation script)
