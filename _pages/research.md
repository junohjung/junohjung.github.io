---
layout: single
permalink: /research/
title: "Research"
excerpt: "Physics-based modeling, scientific machine learning, and high-performance computing for fluid-flow simulation, reconstruction, estimation, and control."
---

<p class="eyebrow">Fluid mechanics &amp; scientific machine learning</p>
<p class="lead">Integrating physics and machine learning to model, predict, and control fluid flows.</p>

I develop computational methods for accurate and efficient fluid-flow simulation, prediction, and control. My research combines physics-based modeling, scientific machine learning, and high-performance computing, with a focus on scalable, differentiable hybrid physics–machine-learning simulations.

My work spans three complementary directions: scalable and multi-fidelity flow simulation; physics-informed flow reconstruction; and flow estimation and control. Together, these directions address how to simulate flows efficiently, reconstruct flow fields from data, and use flow dynamics and measurements for estimation and control. Applications include separated flows, airfoil wakes, and turbulent jets.

<section class="research-topic" markdown="1">

<span id="differentiable-simulation" aria-hidden="true"></span>
<span id="scalable-multi-fidelity-flow-simulation" aria-hidden="true"></span>
<h2 id="differentiable-hybrid-physics-ML-simulation"><span class="research-index">01 / </span>Scalable and multi-fidelity flow simulation</h2>

<p class="research-question">How can physical models, learned corrections, and different levels of simulation fidelity be combined to predict fluid flows accurately at affordable computational cost?</p>

This research direction brings together hybrid turbulence simulation, differentiable physics–machine-learning models, and adaptive multi-fidelity workflows. The common goal is to improve the balance between computational cost and predictive accuracy while retaining governing-equation-based solvers.

### Differentiable hybrid physics–ML simulation

I develop hybrid physics–machine-learning methods that incorporate trainable corrections into spectral-element and finite-element flow simulations. The goal is to improve the accuracy of computationally affordable simulations while keeping the numerical solver at the center of the model.

**Differentiable spectral-element simulation.** My work on **Diff-NekRS** develops a scalable differentiable framework for multi-timestep solver-in-the-loop training. This direction connects learned corrections with the evolution of the numerical solution over multiple timesteps, with an emphasis on high-performance computing and large-scale flow simulation.

<figure class="research-figure" id="diff-nekrs-workflow">
  <a href="/files/diff-nekrs-workflow.pdf" aria-label="Open the Diff-NekRS workflow as a full-resolution PDF"><img src="/images/diff-nekrs-workflow.png" width="2400" height="1018" loading="lazy" alt="Diff-NekRS workflow: high-order simulation data are projected to low order; neural corrections are trained through a multi-timestep solver rollout and backpropagation, followed by model validation and hybrid CFD–ML inference."></a>
  <figcaption>Diff-NekRS workflow: differentiable hybrid solver-in-the-loop training over multiple timesteps, followed by model validation and hybrid CFD–ML inference.</figcaption>
</figure>

**Weak-form learning.** For finite-element simulations, I study differentiable weak-form corrections and structure-preserving neural variational correction operators. This work investigates how learned corrections can be incorporated into the variational formulation to accelerate simulations while retaining their numerical structure.

**Agent-orchestrated simulation workflows.** I investigate adaptive, multi-fidelity workflows for stable hybrid physics–machine-learning simulations. This workflow-level direction complements differentiable solver development and weak-form learning by coordinating numerical simulations and learned models, connecting hybrid-model development with practical use.

<div class="method-flow" role="img" aria-label="Conceptual workflow: PDE solver, then Solver-in-the-loop learning, then Corrected simulation">
  <span>PDE solver</span><b aria-hidden="true">→</b><span>Solver-in-the-loop learning</span><b aria-hidden="true">→</b><span>Corrected simulation</span>
</div>

<p class="diagram-note">Conceptual workflow: learned corrections remain coupled to the numerical solver.</p>

<div class="method-flow" role="img" aria-label="Conceptual simulation workflow: Multi-fidelity simulations, then Agent-orchestrated workflow, then Adaptive hybrid simulation">
  <span>Multi-fidelity simulations</span><b aria-hidden="true">→</b><span>Agent-orchestrated workflow</span><b aria-hidden="true">→</b><span>Adaptive hybrid simulation</span>
</div>

<p class="diagram-note">Workflow-level orchestration for stable, adaptive hybrid simulations.</p>

#### Representative work

[J1](/publications/#in-preparation-2) · *Diff-NekRS: Scalable differentiable hybrid spectral-element–neural solvers with an exact discrete adjoint.* Submitted. [Related preprint](https://arxiv.org/abs/2609.23208).

- [C1](/publications/#conference-1) · *Diff-NekRS: A scalable differentiable framework for multi-timestep solver-in-the-loop training.* 2027. Submitted. [Preprint](https://arxiv.org/abs/2609.23208).
- [C2](/publications/#conference-2) · *Agentic Orchestration of Hybrid Physics-Machine Learning Solvers for Periodic Wake Flows.* AIAA SciTech Forum (2027). [Preprint](https://arxiv.org/abs/2612.00642).
- [C3](/publications/#conference-3) · *A hybrid physics–machine-learning framework for enhancing coarse-grid spectral element simulations for large-scale computing.* AIAA Aviation Forum (2026). Nominated for the best paper award. [Paper](https://doi.org/10.2514/6.2026-4474).
- [C4](/publications/#conference-4) · *Learning differentiable weak-form corrections to accelerate finite element simulations.* ASME FEDSM (2026). [Paper (PDF)](https://arxiv.org/pdf/2601.20019).

#### Manuscripts in preparation

- [M1](/publications/#transient-conjugate-heat-transfer) · *Differentiable hybrid physics–machine learning modeling of transient conjugate heat transfer.* In preparation.
- [M2](/publications/#in-preparation-1) · *Agent-orchestrated multi-fidelity workflow for stable hybrid physics–machine learning simulations.* In preparation. [Related preprint](https://arxiv.org/abs/2612.00642).
- [M3](/publications/#in-preparation-3) · *Structure-preserving neural variational correction operators for hybrid finite-element machine-learning simulations.* In final preparation. [Related preprint](https://arxiv.org/abs/2601.20019).

#### Research support

**ALCF Director’s Discretionary Allocation Program.** Sole principal investigator—45,000 node-hours per six-month period (2025–present), for *Differentiable Hybrid Physics Machine Learning Simulations*.

**Argonne Laboratory Directed Research and Development (LDRD).** Sole principal investigator—\$25,000, April–September 2026, for *Agent-Orchestrated Multi-Fidelity Workflow for Stable Hybrid Physics–Machine Learning Simulations*.


<section class="completed-project" aria-labelledby="zonal-rans-les" markdown="1">

<h3 id="zonal-rans-les">Fully coupled zonal RANS–LES for separated turbulent flows</h3>

<p class="project-meta"><span class="status">Foundational work · Completed · 2018</span> Master’s thesis · RWTH Aachen University · Research: 2017–2018</p>

This completed project provides an earlier example of combining different physical models and numerical resolutions for efficient flow simulation. It uses RANS–LES coupling rather than machine learning or differentiable training; its connection to my current work is the broader challenge of balancing simulation fidelity and computational cost.

<p class="research-question">How can we combine the efficiency of RANS with turbulence-resolving LES across different computational regions?</p>

#### Contribution

For my master’s thesis, I extended the Zonal Flow Solver’s fully coupled Reynolds-averaged Navier–Stokes (RANS) and large-eddy simulation (LES) approach to overlapping meshes with different resolutions. I developed interpolation and parallel data exchange across multiple zonal interfaces, enabling the two modeling approaches to work together within one simulation.

#### Results and significance

In a turbulent flat-plate boundary layer, the method agreed with reference data after an adjustment distance of approximately two incoming boundary-layer thicknesses. I then applied the implementation to a launcher configuration with backward-facing-step separation. The contribution addresses a practical challenge in turbulent-flow simulation: coupling regions with different mesh resolutions and turbulence treatments.

<figure class="research-figure project-video">
  <iframe src="https://www.youtube-nocookie.com/embed/Ex097CDDPNU?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0" width="1596" height="1000" title="Zonal RANS/LES method for the simulation of a turbulent backward-facing step flow — Junoh Jung" aria-describedby="zonal-video-caption" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  <figcaption id="zonal-video-caption">Streamwise velocity <em>u</em> in the launcher-type backward-facing-step configuration. The animation shows an unsteady low-speed region downstream of the step. Simulation visualization from my master’s research. Junoh Jung, RWTH Aachen University (2018).</figcaption>
</figure>

<p class="project-links">
  <a href="https://publications.rwth-aachen.de/record/794112/files/794112.pdf">Read the master’s thesis (PDF)</a>
  <a href="https://www.youtube.com/watch?v=Ex097CDDPNU">Watch on YouTube</a>
</p>

<p class="thesis-citation">Junoh Jung (2018). <em>Development of a fully coupled zonal RANS/LES method for the simulation of a turbulent backward-facing step flow.</em> Master’s thesis, RWTH Aachen University. Advisor: Wolfgang Schroeder. <a href="https://doi.org/10.18154/RWTH-2020-07411">Thesis record / DOI</a>.</p>

</section>
</section>

<section class="research-topic" markdown="1">

<span id="physics-informed-flow-reconstruction" aria-hidden="true"></span>
<h2 id="physics-integrated-learning"><span class="research-index">02 / </span>Physics-informed flow reconstruction</h2>

<p class="research-question">How can flow data and physical models be combined to reconstruct fluid fields?</p>

### Approach

**Physics-informed reconstruction.** I develop physics-informed B-spline methods that combine flow data with physical information to reconstruct fluid fields. This direction uses physical models to inform data reconstruction, complementing the solver-level corrections described above. Physics-informed B-spline reconstruction (PI-BSR) is useful for coarse-grid hybrid physics–ML simulation.

<div class="method-flow" role="img" aria-label="Conceptual reconstruction workflow: Flow data and physics, then Physics-informed B-splines, then Reconstructed flow fields">
  <span>Flow data &amp; physics</span><b aria-hidden="true">→</b><span>Physics-informed B-splines</span><b aria-hidden="true">→</b><span>Reconstructed flow fields</span>
</div>

<p class="diagram-note">Physics-informed flow-data reconstruction.</p>

### Representative work

[J2](/publications/#pibsr-2026) · *A physics-informed B-spline reconstruction of flow data.* *Computer Methods in Applied Mechanics and Engineering*, 463 (Part B), 119436 (2027). [Published article](https://www.sciencedirect.com/science/article/pii/S0045782526007097?via%3Dihub).

</section>

<section class="research-topic" markdown="1">

<h2 id="flow-estimation-and-control"><span class="research-index">03 / </span>Flow estimation and control</h2>

<p class="research-question">How can we estimate and control aerodynamic flows using models of their input–output dynamics?</p>

### Approach

I develop resolvent-based methods that use the input–output dynamics of fluid flows to connect measurements, disturbances, and actuation. My research spans Wiener–Hopf formulations for optimal estimation and control, efficient harmonic resolvent analysis via time stepping, and applications to laminar airfoil wakes and turbulent wakes.

Collaborative work extends these methods to the estimation and control of wavepackets in turbulent and supersonic jets. Across these applications, the aim is to connect flow measurements with physics-based models for estimation and control.

<div class="method-flow" role="img" aria-label="Conceptual workflow: Flow measurements, then Resolvent-based estimator, then Estimation and control">
  <span>Flow measurements</span><b aria-hidden="true">→</b><span>Resolvent-based estimator</span><b aria-hidden="true">→</b><span>Estimation &amp; control</span>
</div>

<p class="diagram-note">Conceptual workflow.</p>

### Representative work

[J3](/publications/#turbulent-wake-2026) · *Resolvent-based estimation of a turbulent wake.* *Journal of Fluid Mechanics*, 1033, A22 (2026). [Published article](https://doi.org/10.1017/jfm.2026.11444).

[J4](/publications/#laminar-airfoil-wake-2025) · *Resolvent-based estimation and control of a laminar airfoil wake.* *Journal of Fluid Mechanics*, 1016, A41 (2025). Nominated for the JFM Emerging Scholar Best Paper Prize. [Published article](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/resolventbased-estimation-and-control-of-a-laminar-airfoil-wake/35280AB0E35213088248787DDA5D58BC).

[J5](/publications/#harmonic-resolvent-2024) · *Efficient harmonic resolvent analysis via time stepping.* *Theoretical and Computational Fluid Dynamics*, 38, 331–353 (2024). [Published article](https://link.springer.com/article/10.1007/s00162-024-00694-1).

[J6](/publications/#wiener-hopf-2022) · *Resolvent-based tools for optimal estimation and control via the Wiener–Hopf formalism.* *Journal of Fluid Mechanics*, 937, A19 (2022). [Published article](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/resolventbased-tools-for-optimal-estimation-and-control-via-the-wienerhopf-formalism/D78165C27098FFB0FF6ADAB54276D5D6).

#### Related conference papers

- [C5](/publications/#conference-5) · *Toward resolvent-based estimation and control of wavepackets in supersonic turbulent jets.* AIAA SciTech Forum (2026). [Paper](https://doi.org/10.2514/6.2026-1873).
- [C6](/publications/#conference-6) · *Resolvent-based estimation of wavepackets in turbulent jets.* AIAA/CEAS (2024). [Paper](https://doi.org/10.2514/6.2024-3413).
- [C7](/publications/#conference-7) · *Resolvent-based estimation and control of wakes and jets.* 13th International Symposium on Turbulence and Shear Flow Phenomena (2024). [Paper (PDF)](https://www.tsfp-conference.org/proceedings/2023/115.pdf).
- [C8](/publications/#conference-8) · *Toward turbulent wake estimation using a resolvent-based approach.* AIAA SciTech Forum (2024). [Paper](https://doi.org/10.2514/6.2024-0057).
- [C9](/publications/#conference-9) · *Resolvent-based estimation of laminar flow around an airfoil.* AIAA SciTech Forum (2023). [Paper (PDF)](https://atowne.com/wp-content/uploads/2024/01/6.2023-0077.pdf).

<h3 id="laminar-airfoil-control">Laminar airfoil control · JFM 2025</h3>

Four surface sensors and four actuators suppress unsteady wake fluctuations using nested resolvent-based controllers. Controller A is designed around the original mean flow; Controller B accounts for the mean flow modified by Controller A.

<figure class="research-figure control-comparison">
  <iframe src="https://www.youtube-nocookie.com/embed/1M5e0QN-EZA?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0" width="1920" height="840" title="Resolvent-based estimation and control of a laminar airfoil wake — Jung et al., JFM (2025)" aria-describedby="airfoil-control-caption" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  <figcaption id="airfoil-control-caption">Flow fields (left: streamwise velocity above, vorticity below) and lift and drag coefficients (right). Arrows mark when Controllers A and B are turned on. <a href="https://doi.org/10.1017/jfm.2025.10423">Jung, Bhagwat &amp; Towne (2025), Journal of Fluid Mechanics, 1016, A41</a>.</figcaption>
</figure>

<p class="project-links"><a href="https://www.youtube.com/watch?v=1M5e0QN-EZA">Watch on YouTube</a></p>

With both controllers active, the mean lift coefficient increases by approximately 143%, while the velocity-fluctuation energy at the control target decreases by approximately 98% relative to the uncontrolled flow. The mean drag coefficient remains largely unchanged.

<h3 id="turbulent-wake-estimation">Turbulent wake estimation · JFM 2026</h3>

<figure class="research-figure turbulent-wake-3d">
  <iframe src="https://www.youtube-nocookie.com/embed/XYpTzq4BICA?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0" width="1920" height="660" title="Turbulent airfoil flow at Re = 23,000 — Jung and Towne, JFM (2026)" aria-describedby="turbulent-wake-3d-caption" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  <figcaption id="turbulent-wake-3d-caption">Three-dimensional large-eddy simulation (LES) of turbulent airfoil flow at Re = 23,000, showing roll-up, laminar–turbulent transition, and the turbulent wake. The simulation was performed using a U.S. Department of Defense (DoD) supercomputer. <a href="https://doi.org/10.1017/jfm.2026.11444">Jung &amp; Towne (2026), Journal of Fluid Mechanics, 1033, A22</a>.</figcaption>
</figure>

<p class="project-links"><a href="https://www.youtube.com/watch?v=XYpTzq4BICA">Watch on YouTube</a></p>

<figure class="research-figure turbulent-wake-video">
  <iframe src="https://www.youtube-nocookie.com/embed/dGAZGiX42DE?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0" width="1920" height="760" title="Resolvent-based estimation of a turbulent wake — Jung and Towne, JFM (2026)" aria-describedby="turbulent-wake-caption" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  <figcaption id="turbulent-wake-caption">Streamwise velocity fluctuations: LES and resolvent-based estimation using four sensors. Left: spanwise-averaged flow. Right: mid-span-plane flow. Red circles indicate sensor locations. <a href="https://doi.org/10.1017/jfm.2026.11444">Jung &amp; Towne (2026), Journal of Fluid Mechanics, 1033, A22</a>.</figcaption>
</figure>

<p class="project-links"><a href="https://www.youtube.com/watch?v=dGAZGiX42DE">Watch on YouTube</a></p>



</section>

[Full publication list](/publications/) · [Talks and presentations](/teaching-talks/)
