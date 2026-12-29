# Gravitational-wave observatory simulator

A single-page simulator of a binary black hole merger and its detection by two LIGO-style detectors.

**Live:** https://srijadasgupta.github.io/gw-observatory/

Or open `index.html` in a browser — no build step, no dependencies.

![Two black holes spiralling together](screenshot.png)

## What it does

- **Waveform** — inspiral from post-Newtonian energy balance to 3.5PN order (TaylorT4, RK4 from 20 Hz to Mω = 0.18), joined to the Backwards-One-Body merger model (McWilliams 2019), matched in frequency and its rate of change and ending on the remnant's ℓ = m = 2 quasi-normal mode. Peak amplitude from the numerical-relativity value |rh₂₂/M| ≈ 1.5η.
- **Remnant** — final spin and radiated energy from non-spinning numerical-relativity fits; ringdown frequency and damping time from the Berti–Cardoso–Will fits.
- **Cosmology** — luminosity distance converted to redshift with flat ΛCDM (H₀ = 67.7, Ωm = 0.31); the detectors see redshifted masses.
- **Detector noise** — Gaussian noise coloured by an O1-shaped spectrum (Advanced LIGO design fit with a steeper seismic wall), scaled to each detector's binary-neutron-star range, plus power-line, violin-mode and calibration lines. An optional sine-Gaussian glitch can be added to Hanford.
- **Search** — the noise spectrum is estimated with Welch's method from 128 s of separate data; about 300 templates (chirp mass 8–80 M⊙, mass ratio 1–3) plus a finer grid around the best match are filtered against both detectors via FFT. Candidates must be coincident within 12 ms, are re-weighted by an 8-bin χ² test, and combined in quadrature into a network SNR.
- **Play with it** — hear the chirp (shifted two octaves up) and the noisy detector data, try to spot the merger by eye before the search does (your record is kept in the browser), hit *Surprise me* for a random event that may be loud, quiet or hidden behind a glitch, and read live "ridiculous but true" numbers: how far the mirrors moved, the energy in Suns, peak power, orbital speed and how long ago the wave set off.
- **Views** — orbit animation with outgoing ripples, the strain and its chirp, noise spectra against the signal, a wavelet time–frequency map, whitened data with the best-fit template, SNR time series, and SNR across the template bank.

## Validation against GW150914

Inputs taken from the event: source masses 36 + 29 M⊙, distance 410 Mpc, and the published peak strain 1.0 × 10⁻²¹ (which sets the orientation factor). Everything else is computed. Default noise seed 150914 (the seed also sets when the merger happens in the 8 s segment).

| Quantity | Simulator | Published |
| --- | --- | --- |
| Detector-frame chirp mass | 30.7 M⊙ | ≈ 30 M⊙ |
| Network matched-filter SNR | 26.9 | 24 |
| SNR in Hanford | 20.8 | ≈ 20 |
| SNR in Livingston | 17.4 | ≈ 13 |
| L1 − H1 arrival time | −6.8 ms | −6.9 ms |
| Final mass (source frame) | 62.1 M⊙ | 62 ± 4 M⊙ |
| Final spin | 0.68 | 0.67 |
| Energy radiated | 2.9 M⊙c² | 3.0 ± 0.5 M⊙c² |
| Ringdown frequency / damping | 252 Hz / 4.0 ms | ≈ 250 Hz / 4 ms |

## Limitations

Waveforms are non-spinning and quadrupole-only, and the merger is a fitted analytic model rather than a numerical-relativity waveform. One orientation factor is shared by both detectors, so Livingston's SNR comes out higher than the real event's (its antenna pattern caught less of GW150914), which also lifts the network SNR above 24. The detector ranges (75 and 65 Mpc) are approximate O1 values. Noise is stationary apart from the optional glitch, and masses come from the best-matching template rather than a Bayesian posterior. All data on the page is simulated.

## License

MIT. See [LICENSE](LICENSE).
