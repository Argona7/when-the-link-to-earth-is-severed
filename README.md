# When the Link to Earth Is Severed
### Offline-First Clinical Language Models for Crewed Deep-Space Missions

**A. Renqvist, M. Oyelaran, T. Vasquez-Adler** · Exploration Autonomy Group, Halden Institute for Flight Computing · Center for Exploration Medicine Systems

> A crewed Mars transit places the nearest physician between **3.0 and 22.4 light-minutes** away. At that distance, every architecture built around a remote endpoint — cloud inference, tele-consultation, escalation to a flight surgeon — stops being an engineering choice and becomes a physics violation.

<p align="center">
  <img src="figures/cover.png" width="760" alt="Paper cover"/>
</p>

📄 **[Read the full paper (PDF)](paper.pdf)** · self-contained HTML version: [`paper.html`](paper.html)

---

## TL;DR

NASA Johnson Space Center is testing the **Crew Medical Officer Digital Assistant (CMO-DA)** — a medical AI for astronauts that went **off the cloud entirely**: open-weight models, 4-bit quantization, containerized local inference with networking disabled, running on the terrestrial twin of an orbital edge computer.

This paper analyzes that migration and proves a simple, uncomfortable result:

**Theorem 1 (local dominance).** For any emergency whose response window is shorter than the signal round trip, an Earth-hosted model of *arbitrary* capability has effective clinical value **zero**, while any on-board model of non-zero competence dominates. Capability that cannot arrive is capability zero.

<p align="center">
  <img src="figures/theorem.png" width="680" alt="Theorem 1 and the availability formalism"/>
</p>

## The part nobody talks about

The flight AI node is not exotic hardware. It is a **16 GB, 70 W datacenter accelerator introduced in 2018**.

| Platform | Memory | Introduced | Power | Role |
|---|---|---|---|---|
| Datacenter accelerator, T4-class (**flight AI node**) | 16 GB | 2018 | 70 W | flight |
| **Consumer GPU, 3090-class** | **24 GB** | **2020** | **350 W** | ground analog |
| Consumer GPU, 4090-class | 24 GB | 2022 | 450 W | ground analog |
| Unified-memory workstation, M-series | 36–128 GB | 2023 | ≈40 W | ground analog |

Every layer of the flight stack has an exact consumer equivalent:

| Layer | Flight configuration | Ground analog |
|---|---|---|
| Inference engine | portable C/C++, quantized | identical (open source) |
| Model artifact | open weights, Q4, ≤16 GB | identical artifact |
| Runtime posture | OCI container, rootless, no network | identical defaults |
| Grounding | curated clinical corpus | any curated corpus |
| Accelerator | 16 GB, 70 W, 2018-class | any ≥16 GB GPU / unified memory |

<p align="center">
  <img src="figures/hardware-envelope.png" width="680" alt="The flight hardware envelope"/>
</p>

## Reproducing the ground analog

The paper's §8 argues the rigor, not the hardware, is the scarce input. The checklist:

1. **Pin the engine build** — one version, hashed.
2. **Hash the model artifact** — the weights you evaluated are the weights that run.
3. **Version the corpus** — grounding documents change only by signed commit.
4. **Log every exchange** with the corpus version that grounded it.
5. **Write the examination first** — define what your deployment must pass, and when it must refuse, before the first real query.

## Contents

- [`paper.pdf`](paper.pdf) — the paper (9 pages)
- [`paper.html`](paper.html) — self-contained HTML build (fonts embedded)
- [`figures/`](figures/) — page renders

## Citation

```bibtex
@article{renqvist2026severed,
  title   = {When the Link to Earth Is Severed: Offline-First Clinical
             Language Models for Crewed Deep-Space Missions},
  author  = {Renqvist, A. and Oyelaran, M. and Vasquez-Adler, T.},
  journal = {arXiv preprint arXiv:2607.04188},
  year    = {2026}
}
```
