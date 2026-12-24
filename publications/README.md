# OpenTest publications

## Engineering capability roadmap

The first milestone is an offline comparison of two receiver sensitivity fits using the same measured power and BER samples. The proposed workflow has three steps.

1. **Discover** instruments and algorithms by their supported operations, input units and measurement conditions.
2. **Observe** which points entered the fit, which were rejected, and which parameters and method version produced the result.
3. **Reproduce** the fit without contacting a device. Compare the new estimate and residuals with the original. Changes to acquisition still require a bench experiment.

This work can proceed without a factory connection. Later research will explore composing procedures and evaluating optimization proposals under engineering review.

### Reading the heatmap

The six columns describe standardization, discovery, observation, reproduction, composition and autonomous optimization. Each cell describes one capability. Light gray indicates planned work, pale blue a partial implementation, medium blue an established foundation and dark blue a more mature implementation. Orange dots flag validation priorities independently of maturity.

These qualitative ratings describe engineering progress. Production readiness requires separate validation. We compare equivalent capabilities across editions and report additions, removals and changes in scope separately. V1 establishes the baseline.

### Instrument capabilities

![Instrument capability heatmap](../assets/materials/instrument-capabilities/en/v1/Instrument-Heatmap.png)

Our first study pairs an optical power meter with a simulated attenuator. We plan to describe units, channels and model limits, then trace resource waits and retries. Offline replay should reject a changed request without contacting a device. Only after those checks can we compare adjustment strategies in simulation.

This edition assesses software capabilities. A driver entry or a passing simulation cannot establish measurement accuracy or hardware qualification.

### Revision history

| Title | Language | Revision | Product version | Date | Source | Reading copy | Supersedes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Instrument capability heatmap | English | v1 | — | 2026-12-24 | [SVG](../assets/materials/instrument-capabilities/en/v1/Instrument-Heatmap.svg) | [PNG](../assets/materials/instrument-capabilities/en/v1/Instrument-Heatmap.png) | First instrument edition |
| Engineering capability heatmap | English | v1 | — | 2026-12-24 | [SVG](../assets/materials/capability-heatmap/en/v1/OpenTest-Heatmap.svg) | [PNG](../assets/materials/capability-heatmap/en/v1/OpenTest-Heatmap.png) | — |
