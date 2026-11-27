# OSABT — Architecture, Modules & Validation

**Version**: `2.0.0`  
**Repository**: `crvscience-osabt`

## Source Modules (`src/`)
- `src/bench_calc.rs`
- `src/bench_cli.rs`
- `src/bench_tui.rs`
- `src/brand.rs`
- `src/crispr_cli.rs`
- `src/crispr_core.rs`
- `src/crispr_offtarget.rs`
- `src/crispr_tui.rs`
- `src/dwc_cli.rs`
- `src/dwc_core.rs`
- `src/dwc_export.rs`
- `src/dwc_taxonomy.rs`
- `src/dwc_tui.rs`
- `src/ecosound_cli.rs`
- `src/ecosound_dsp.rs`
- `src/ecosound_gui.rs`
- `src/ecosound_slicer.rs`
- `src/edna_cli.rs`
- `src/edna_diversity.rs`
- `src/edna_fastq.rs`
- `src/edna_tui.rs`
- `src/epi_cli.rs`
- `src/epi_models.rs`
- `src/epi_power.rs`
- `src/epi_tui.rs`
- `src/flow_cli.rs`
- `src/flow_fcs.rs`
- `src/flow_gate.rs`
- `src/flow_gui.rs`
- `src/flux_cli.rs`
- `src/flux_gui.rs`
- `src/flux_leaf.rs`
- `src/flux_stream.rs`
- `src/forge3d_bio.rs`
- `src/forge3d_cli.rs`
- `src/forge3d_gui.rs`
- `src/forge3d_mesh.rs`
- `src/gibson.rs`
- `src/gui_io.rs`
- `src/infoevo_cli.rs`
- `src/infoevo_core.rs`
- `src/infoevo_svg.rs`
- `src/infoevo_tui.rs`
- `src/json_util.rs`
- `src/kinetics_cli.rs`
- `src/kinetics_core.rs`
- `src/kinetics_gui.rs`
- `src/kinetics_svg.rs`
- `src/lexi_cli.rs`
- `src/lexi_engine.rs`
- `src/lexi_roots.rs`
- `src/lexi_tui.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/morpho_cli.rs`
- `src/morpho_gpa.rs`
- `src/morpho_gui.rs`
- `src/morpho_vision.rs`
- `src/phylo_cli.rs`
- `src/phylo_core.rs`
- `src/phylo_render.rs`
- `src/phylo_tui.rs`
- `src/plasmid_cli.rs`
- `src/plasmid_digest.rs`
- `src/plasmid_gui.rs`
- `src/plasmid_io.rs`
- `src/plasmid_svg.rs`
- `src/plate_cli.rs`
- `src/plate_curve.rs`
- `src/plate_layout.rs`
- `src/plate_tui.rs`
- `src/popgen_cli.rs`
- `src/popgen_core.rs`
- `src/popgen_gui.rs`
- `src/popgen_network.rs`
- `src/primer_design.rs`
- `src/qpcr_cli.rs`
- `src/qpcr_core.rs`
- `src/qpcr_melt.rs`
- `src/qpcr_tui.rs`
- `src/structure.rs`
- `src/survival_cli.rs`
- `src/survival_core.rs`
- `src/survival_tox.rs`
- `src/survival_tui.rs`
- `src/svg_util.rs`
- `src/thermo.rs`
- `src/tui_util.rs`
- `src/wildlife_cli.rs`
- `src/wildlife_markrecap.rs`
- `src/wildlife_occupancy.rs`
- `src/wildlife_tui.rs`
- `src/workbench_gui.rs`
- `src/workbench_panels.rs`

## Test Suites (`tests/`)
- `tests/headless_gui.rs`
- `tests/headless_validation.rs`
- `tests/suite_integration.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Preprint PDF: `Preprints/osabt-modular-biostatistics-toolkit.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
