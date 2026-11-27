# Digital-Vibe — Suite Audio Digitale, Chirurgica, Spaziale & Pitch f64
Copyright (c) 2026 Alberto Gregorio Ferraris. All rights reserved.
Dual Licensing: GNU GPLv3+ / Licenza Commerciale Proprietaria.

## Filosofia
Processori audio nativi (CLAP, VST3, LV2, AUv2) basati su `core-dsp` e `greg_gui_core`, dedicati all'elaborazione digitale pura in precisione `f64`, zero emulazione analogica non richiesta e massima trasparenza/qualità audio.

## Plugin della Suite (11 Plugin)
1. `greg_surgical_eq` — EQ parametrico ZDF trasparente
2. `greg_resonance_killer_eq` — EQ chirurgico anti-risonanze 1..15 bande con Band Solo
3. `greg_limiter` — Brickwall Limiter digitale trasparente con lookahead
4. `greg_gate` — Noise Gate & Expander digitale
5. `greg_phase` — Allineamento di fase continuo e Auto-Phase
6. `greg_remic` — Allineamento di Fase & Tempo Multi-Microfono automatico (`AutoPhaseAligner`)
7. `greg_ms_encoder` & `greg_ms_decoder` — Matrice Mid/Side pura f64
8. `greg_space` — Riverbero acustico 3D & FDN Studio Suite
9. `greg_bitcrusher` — Bit-depth reducer (`1..24 bit`), Sample-rate reducer (`100 Hz..48 kHz`), Jitter e TPDF/Noise-Shaped Dither
10. `greg_delay_studio` — Multi-Engine Delay Suite a 8 motori (Pure Digital, Dual/Ping-Pong, Multi-Tap 8-Tap, BBD, Multi-Head Tape Echo, Diffusion Cloud, Shimmer Pitch-Delay, Reverse/Freeze) con Ducking dinamico e filtri ZDF nel feedback
11. `greg_harmonizer` — Harmonizer Polifonico & Micro-Pitch Studio Suite a 4 voci indipendenti con Phase-Locking verticale COLA, Formant Preservation separata, protezione transienti anti-distorsione, scale `music_theory.rs` / MIDI e Ducking automatico
