# Neural Sound Synthesis · Part 6 — Differentiable DSP

Part six of the [Neural Sound Synthesis](https://github.com/BrendanJamesLynskey/Neural_Sound_Synthesis) series. Puts the synthesiser inside the network: DDSP (Engel et al., ICLR 2020) embeds a differentiable additive harmonic oscillator bank, a time-varying filtered-noise branch, and a learned reverb inside the autograd graph, trained by a multi-scale spectral loss. Tiny models, interpretable controls, data efficiency — the neural heir to the source-filter and sinusoidal-plus-noise (SMS) models.

### [Launch App](https://brendanjameslynskey.github.io/Neural_Sound_Synthesis_06_Differentiable_DSP/)

Part of the [DSP & Music](https://github.com/BrendanJamesLynskey/DSP_and_Music) collection.

---

## What's inside

| Section | Content |
|---------|---------|
| **The Idea** | Differentiable DSP: an encoder→decoder where the decoder is a literal synthesiser, so gradients flow through synthesis; the inductive bias behind tiny, interpretable, data-efficient models |
| **The Decoder** | Harmonic oscillator bank (phase-accumulated sinusoids, modified-sigmoid amplitudes, anti-aliasing) plus the filtered-noise branch — with a **live harmonic-plus-noise resynthesiser** |
| **Spectral Loss** | The multi-scale (multi-resolution) magnitude STFT L1 objective and why it is phase-invariant — with a **live loss visualiser** at FFT 256/1024/4096 |
| **Controls** | CREPE `f0`, A-weighted loudness, the latent `z`, the encoder→decoder, and the differentiable reverb |
| **Timbre Transfer** | Re-decoding one performance through a different learned spectral shape — with a **violin↔flute morph** |
| **Lineage** | DDSP as the neural heir to additive, source-filter, and SMS (Serra & Smith) synthesis |
| **Timeline** | SMS (1990) → NSynth → CREPE → DDSP (2020) → DDSP-VST → RAVE |

## Live demos (all synthesised in-browser, no audio files)

1. **Harmonic-plus-noise resynthesiser** — the DDSP decoder itself: a bank of sinusoids at integer multiples of `f0` with an editable spectral tilt, summed with filtered noise; f0, harmonic↔noise mix, brightness and noise-amount knobs, with a live spectrum and waveform.
2. **Multi-scale spectral loss** — magnitude STFTs of a target and a reconstruction at FFT 256/1024/4096, with the summed L1 loss; detune to watch the loss rise, shift phase to watch it stay flat.
3. **Timbre-transfer morph** — interpolate a violin-like and a flute-like harmonic distribution (and noise ratio) and re-decode the same f0/loudness through the blended timbre.

## Technology

Single-file HTML/CSS/JS · Web Audio API · HTML5 Canvas · radix-2 FFT · KaTeX · Palatino + Lucida Console · No external dependencies · No build step
