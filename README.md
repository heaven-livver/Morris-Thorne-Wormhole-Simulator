# Morris-Thorne Wormhole Simulator

An interactive, single-file 3D WebGL observatory for exploring traversable wormhole geometry, Null Energy Condition (NEC) violations, quantum foam stabilization, and gravitational lensing in the browser.

[![Launch Simulator](https://img.shields.io/badge/Launch%20Simulator-GitHub%20Pages-0284c7?style=for-the-badge)](https://heaven-livver.github.io/Morris-Thorne-Wormhole-Simulator)

## Overview

Built with **Three.js (r128)**, **OrbitControls**, and custom **GLSL shaders**, this self-contained HTML application transitions from a flat Minkowski background to an open Morris-Thorne bridge with zero build steps or external CSS frameworks.

## Key Features

- **Real-Time HUD & Telemetry:** Live readouts for throat radius ($b_0$), exotic matter density ($\rho$), NEC status ($\rho + p_r < 0$), flare-out condition ($b'(r_0) < 1$), deflection angle ($\alpha$), and uncertainty ratio ($\Delta E \cdot \Delta t / \hbar$).
- **Quantum Foam Spacetime Fabric:** Dual-layer dynamic manifold with resonance tuning ($f \approx 2.74$) and an exotic-matter contact lock (`Lock`) that preserves the local mesh state and shader time upon injection.
- **Flamm's Paraboloid Embedding:** Upper and lower wireframe sheets generated directly from the embedding profile.
- **GLSL Gravitational Lensing:** Fresnel and Gaussian ring-peak shader producing an Einstein-ring and photon-sphere glow around the throat.
- **Null Geodesic Light Rays:** 12 dynamically bending 3D rays coupled to throat opening and lensing strength.
- **Collapsible Controls Drawer:** Sliders for scan frequency, exotic matter density, target $b_0$, and lensing, plus **Inject Exotic Matter**, **Reset (Close)**, and layer toggles.

## Calculations & Mathematical Basis

The simulation combines exact/analytical surface equations, frame-rate-independent relaxation filters, and parameterized HUD approximations:

- **Metric & Flare-Out Reference:** Displays the Morris-Thorne line element $ds^2 = -c^2 dt^2 + dl^2 + (b_0^2 + l^2)(d\theta^2 + \sin^2\theta\,d\phi^2)$ and tracks NEC violation ($\rho \le -1.00$) alongside the flare-out condition $b'(r_0) < 1$.
- **Flamm's Paraboloid Embedding:** Computes radial embedding height via
  $$z = \pm b_0 \ln\!\left(\frac{r}{b_0} + \sqrt{\left(\frac{r}{b_0}\right)^2 - 1}\right)$$
  (scaled visually by `0.72 * openness` on the wireframe sheets and `-0.85 * openness` on the lower foam manifold).
- **Resonance Curve:** Evaluates scan-frequency alignment around $f_0 = 2.74$ using a Gaussian profile:
  $$R(f) = \exp\!\left(-\frac{(f - 2.74)^2}{0.42}\right)$$
- **Exponential Relaxation (Frame-Time Clamped):** Smoothly interpolates $\rho$, `openness`, and $b_0$ with $\Delta t \le 0.05\text{ s}$ using $x \leftarrow x + (x_{\text{target}} - x)\left(1 - e^{-k\,\Delta t}\right)$.
- **Quantum Foam & Contact Lock:** Combines multi-frequency trigonometric waves (`sampleQuantumNoise`) with radial/seed envelopes and applies smoothstep Hermite blending inside the locked exotic-matter radius.
- **Parameterized Readouts & Geodesics:** Deflection angle ($\alpha$), uncertainty readout ($\Delta E \cdot \Delta t / \hbar$), and 3D ray bending are scaled phenomenological approximations for interactive 60 FPS visualization rather than a full numerical Einstein-solver or ray-traced GR integrator.

## Usage

1. Open the live demo via the **Launch Simulator** button above, or download/clone `Morris-Thorne Wormhole Simulator.html`.
2. Open the HTML file directly in any modern WebGL-capable browser (or serve it via a local static server).
3. Drag to orbit and scroll to zoom; tune `f` toward `2.74` and click **Inject Exotic Matter** ($\rho < -1.00$) to open the throat.

## License

Add your preferred license file (for example, `LICENSE`) before publishing.
