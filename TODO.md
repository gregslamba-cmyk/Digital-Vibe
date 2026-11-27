# TODO — Digital-Vibe (Alberto Gregorio Ferraris)

- [ ] **Estrazione Plugin Digitali da `Analog-Vibe`:** Spostare/collegare `greg_surgical_eq`, `greg_limiter`, `greg_gate`, `greg_phase`, `greg_ms_encoder`, `greg_ms_decoder` (e i futuri `greg_space`, `greg_resonance_killer_eq`, `greg_remic`) nella suite `Digital-Vibe` condividendo i 3 subtree (`core-dsp`, `greg_gui_core`, `clap-validator-host`).
- [ ] **Nuovo Plugin `greg_bitcrusher`:** Implementare riduzione bit-depth (`1..24 bit`), sample-rate reducer (`100 Hz..48 kHz`), clock jitter, filtri pre/post anti-aliasing ZDF e dithering TPDF / Noise-Shaping (`resampler_bitdepth.rs`).
