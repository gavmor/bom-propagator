# bom-propagator

Parametric BOM & manufacturing cost/lead-time propagator, built on the
[cljn-cosmo](https://github.com/gavmor/cljn-cosmo) kit (v0.6.0). Second
demonstrative app for the kit: this repo is only `app.edn` + sources +
examples; the kit owns the toolchain and build.

A BOM is EDN data: components with vendor MOQ price tiers and
alternates, sub-assembly DAG, stations with yield/scrap and labor
rates, tariff rates, lead times. Every figure is derived from those
explicit layers -- no blended inputs. Scrap propagates demand, price
tiers break at order quantity, lead time is the critical path.

![BOM Studio](docs/bom-studio.png)

## Binaries

- `bom` (console): `validate`, `quote <bom.edn> <batch>`,
  `curve <bom.edn> [batches]`, `diff <baseline.edn> <current.edn> <batch>`
- `bom-studio` (GUI): node-canvas DAG, batch/yield/tariff sliders,
  vendor alternate switches, unit-cost-vs-volume plot, rollup table
  with deltas vs baseline. Light mode default (`BOM_STUDIO_DARK` to
  disable). Workspace dir via `BOM_WORKSPACE` (default `examples/`),
  scanned for sidecar `.edn` files.

## Examples

`examples/sensor-node.edn` -- multi-level sensor node (PCBA ->
enclosed unit -> tested unit), `examples/sensor-node-baseline.edn`
is the previous revision for diffing.

## Build

CI calls the kit reusable workflow; locally, from a cljn-cosmo checkout:
`bin/cosmo build <path-to-this-repo>` (the jank CLI bootstraps host jank;
no Java or Leiningen prerequisite).
