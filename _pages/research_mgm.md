---
layout: single
permalink: /research-mgm/
title: "Research"
excerpt: "Hybrid physics–machine learning for the modeling, simulation, prediction, and control of fluid and thermal systems."
---

<p class="eyebrow">Fluid mechanics · Scientific machine learning · High-performance computing</p>
<p class="lead">Hybrid physics–machine learning for the modeling, simulation, prediction, and control of fluid and thermal systems.</p>

At Argonne National Laboratory, I develop differentiable numerical methods for large-scale flow simulations. I use these methods to train neural networks to correct errors on coarse grids. A central question is how reliably these corrections work across a broad range of fluid and thermal systems.

My doctoral research at the University of Michigan focused on estimating and controlling airfoil wakes from sparse measurements. For my master’s thesis at RWTH Aachen, I developed a coupled RANS–LES method for simulating turbulent flow over a backward-facing step.

<p class="action-links"><a class="primary-link" href="#hybrid-physics-ml">Hybrid physics–ML simulation</a> · <a href="#flow-estimation-and-control">Flow estimation and control</a> · <a href="#multi-fidelity-simulation">Multi-fidelity turbulence simulation</a></p>

<section class="research-topic" markdown="1">

<h2 id="hybrid-physics-ml"><span class="research-index">01 / </span>Hybrid physics–ML simulation</h2>

My work combines physics-based flow simulation with machine learning to improve coarse-grid spectral-element computations. This research addresses the balance between predictive accuracy and computational cost in large-scale fluid simulation.

Diff-NekRS integrates learned corrections with a spectral-element flow solver through differentiable, multi-timestep solver-in-the-loop training [C1](/publications/#conference-1). The journal manuscript [J1](/publications/#in-preparation-2) describes the exact discrete adjoint and how the solver scales on Aurora.

<figure class="research-figure" id="diff-nekrs-workflow">
  <a href="/files/diff-nekrs-workflow.pdf" aria-label="Open the Diff-NekRS workflow as a full-resolution PDF"><img src="/images/diff-nekrs-workflow.png" width="2400" height="1018" loading="lazy" alt="Diff-NekRS workflow: high-order simulation data are projected to low order; neural corrections are trained through a multi-timestep solver rollout and backpropagation, followed by model validation and hybrid CFD–ML inference."></a>
  <figcaption>Diff-NekRS workflow: differentiable hybrid solver-in-the-loop training over multiple timesteps, followed by model validation and hybrid CFD–ML inference.</figcaption>
</figure>

For finite-element simulations, I study differentiable weak-form corrections and structure-preserving neural variational correction operators. This direction incorporates learned corrections into the variational formulation to accelerate simulations while retaining their numerical structure. The journal manuscript [M3](/publications/#in-preparation-3), in final preparation, extends the ASME FEDSM 2026 work [C4](/publications/#conference-4).

I also investigate agent-orchestrated multi-fidelity workflows for stable hybrid physics–machine-learning simulations. This direction coordinates numerical simulations and learned models across levels of fidelity. The AIAA SciTech 2027 paper [C2](/publications/#conference-2) applies this approach to periodic wake flows. The related journal manuscript [M2](/publications/#in-preparation-1) is in preparation.

One application of these methods is transient conjugate heat transfer, where a fluid and a solid exchange heat over time. I describe this work in a manuscript in preparation, [M1](/publications/#transient-conjugate-heat-transfer).

Within this broader hybrid physics–ML research program, physics-informed B-spline reconstruction (PI-BSR) combines flow data and physical information to reconstruct continuous flow fields. This work is useful for coarse-grid hybrid physics–ML simulation.

### Manuscripts in preparation

- [M1](/publications/#transient-conjugate-heat-transfer) · *Differentiable hybrid physics–machine learning modeling of transient conjugate heat transfer.* In preparation.
- [M2](/publications/#in-preparation-1) · *Agent-orchestrated multi-fidelity workflow for stable hybrid physics–machine learning simulations.* In preparation. [Related preprint](https://arxiv.org/abs/2612.00642).
- [M3](/publications/#in-preparation-3) · *Structure-preserving neural variational correction operators for hybrid finite-element machine-learning simulations.* In final preparation. [Related preprint](https://arxiv.org/abs/2601.20019).

### Journal papers and conference contributions

[J1](/publications/#in-preparation-2) · **Jung, J.**, Balin, R., Lusch, B., and Constantinescu, E. *Diff-NekRS: Scalable differentiable hybrid spectral-element–neural solvers with an exact discrete adjoint.* Submitted. [Related preprint](https://arxiv.org/abs/2609.23208).

[J2](/publications/#pibsr-2026) · **Jung, J.**, Lenz, D., Constantinescu, E., and Peterka, T. (2027). *A physics-informed B-spline reconstruction of flow data.* Computer Methods in Applied Mechanics and Engineering, 463 (Part B), 119436. [Published article](https://www.sciencedirect.com/science/article/pii/S0045782526007097?via%3Dihub).

[C1](/publications/#conference-1) · **Jung, J.**, Balin, R., Lusch, B., and Constantinescu, E. (2027). *Diff-NekRS: A scalable differentiable framework for multi-timestep solver-in-the-loop training.* Submitted. [Preprint](https://arxiv.org/abs/2609.23208).

[C2](/publications/#conference-2) · **Jung, J.**, Balin, R., and Constantinescu, E. (2027). *Agentic Orchestration of Hybrid Physics-Machine Learning Solvers for Periodic Wake Flows.* AIAA SciTech Forum. [Preprint](https://arxiv.org/abs/2612.00642).

[C3](/publications/#conference-3) · **Jung, J.**, Constantinescu, E., Balin, R., and Lusch, B. (2026). *A hybrid physics–machine-learning framework for enhancing coarse-grid spectral element simulations for large-scale computing.* AIAA Aviation Forum, AIAA 2026-4474. Nominated for the best paper award. [Paper](https://doi.org/10.2514/6.2026-4474).

[C4](/publications/#conference-4) · **Jung, J.**, and Constantinescu, E. (2026). *Learning differentiable weak-form corrections to accelerate finite element simulations.* ASME FEDSM 2026. [Paper (PDF)](https://arxiv.org/pdf/2601.20019).

</section>

<section class="research-topic" markdown="1">

<h2 id="flow-estimation-and-control"><span class="research-index">02 / </span>Flow estimation and control</h2>

My doctoral research uses the input–output dynamics of fluid flows to connect disturbances, measurements, and actuation. Resolvent-based models provide a physics-based foundation for estimating flow fields from limited measurements and designing feedback controllers.

### Estimation and control of an airfoil wake

My work on a laminar airfoil wake develops resolvent-based estimation and feedback control using surface sensors and actuators. It examines how a model of the flow dynamics can support the suppression of wake fluctuations and the modification of aerodynamic performance.

[J4](/publications/#laminar-airfoil-wake-2025) · **Jung, J.**, Bhagwat, R., and Towne, A. (2025). *Resolvent-based estimation and control of a laminar airfoil wake.* Journal of Fluid Mechanics, 1016, A41. Nominated for the JFM Emerging Scholar Best Paper Prize. [Published article](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/resolventbased-estimation-and-control-of-a-laminar-airfoil-wake/35280AB0E35213088248787DDA5D58BC).

<figure class="research-figure control-comparison">
  <iframe src="https://www.youtube-nocookie.com/embed/1M5e0QN-EZA?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0" width="1920" height="840" title="Resolvent-based estimation and control of a laminar airfoil wake — Jung et al., JFM (2025)" aria-describedby="airfoil-control-caption" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  <figcaption id="airfoil-control-caption">Flow fields (left: streamwise velocity above, vorticity below) and lift and drag coefficients (right). Arrows mark when Controllers A and B are turned on. <a href="https://doi.org/10.1017/jfm.2025.10423">Jung, Bhagwat &amp; Towne (2025), Journal of Fluid Mechanics, 1016, A41</a>.</figcaption>
</figure>

<p class="project-links"><a href="https://www.youtube.com/watch?v=1M5e0QN-EZA">Watch on YouTube</a></p>

### Estimation of a turbulent wake

My work on turbulent-wake estimation combines flow measurements with resolvent-based models to estimate unmeasured flow fluctuations. This study extends the estimation methodology to a turbulent aerodynamic flow.

[J3](/publications/#turbulent-wake-2026) · **Jung, J.**, and Towne, A. (2026). *Resolvent-based estimation of a turbulent wake.* Journal of Fluid Mechanics, 1033, A22. [Published article](https://doi.org/10.1017/jfm.2026.11444).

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

### Methods for estimation, control, and resolvent analysis

Collaborative methodological work develops optimal estimation and control through the Wiener–Hopf formalism and efficient harmonic resolvent analysis through time stepping.

- [J5](/publications/#harmonic-resolvent-2024) · Farghadan, A., **Jung, J.**, Bhagwat, R., and Towne, A. (2024). *Efficient harmonic resolvent analysis via time stepping.* Theoretical and Computational Fluid Dynamics, 38, 331–353. [Published article](https://link.springer.com/article/10.1007/s00162-024-00694-1).
- [J6](/publications/#wiener-hopf-2022) · Martini, E., **Jung, J.**, Cavalieri, A. V. G., Jordan, P., and Towne, A. (2022). *Resolvent-based tools for optimal estimation and control via the Wiener–Hopf formalism.* Journal of Fluid Mechanics, 937, A19. [Published article](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/resolventbased-tools-for-optimal-estimation-and-control-via-the-wienerhopf-formalism/D78165C27098FFB0FF6ADAB54276D5D6).

### Related conference papers

- [C5](/publications/#conference-5) · *Toward resolvent-based estimation and control of wavepackets in supersonic turbulent jets.* AIAA SciTech Forum (2026). [Paper](https://doi.org/10.2514/6.2026-1873).
- [C6](/publications/#conference-6) · *Resolvent-based estimation of wavepackets in turbulent jets.* AIAA/CEAS (2024). [Paper](https://doi.org/10.2514/6.2024-3413).
- [C7](/publications/#conference-7) · *Resolvent-based estimation and control of wakes and jets.* 13th International Symposium on Turbulence and Shear Flow Phenomena (2024). [Paper (PDF)](https://www.tsfp-conference.org/proceedings/2023/115.pdf).
- [C8](/publications/#conference-8) · *Toward turbulent wake estimation using a resolvent-based approach.* AIAA SciTech Forum (2024). [Paper](https://doi.org/10.2514/6.2024-0057).
- [C9](/publications/#conference-9) · *Resolvent-based estimation of laminar flow around an airfoil.* AIAA SciTech Forum (2023). [Paper (PDF)](https://atowne.com/wp-content/uploads/2024/01/6.2023-0077.pdf).

</section>

<section class="research-topic" markdown="1">

<h2 id="multi-fidelity-simulation"><span class="research-index">03 / </span>Multi-fidelity turbulence simulation</h2>

My master’s research developed a fully coupled zonal RANS–LES method for turbulent separated flows. I extended the coupling to overlapping meshes with different resolutions, implementing interpolation and parallel data exchange across zonal interfaces.

The method was studied using a turbulent flat-plate boundary layer and a launcher configuration with backward-facing-step separation. This work established my foundation in turbulence modeling, numerical coupling, and parallel simulation.

### Publicly available thesis

**Jung, J.** (2018). *Development of a fully coupled zonal RANS/LES method for the simulation of a turbulent backward-facing step flow.* Master’s thesis, RWTH Aachen University. Advisor: Wolfgang Schroeder. [Thesis record](https://doi.org/10.18154/RWTH-2020-07411)

<figure class="research-figure project-video">
  <iframe src="https://www.youtube-nocookie.com/embed/Ex097CDDPNU?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0" width="1596" height="1000" title="Zonal RANS/LES method for the simulation of a turbulent backward-facing step flow — Junoh Jung" aria-describedby="zonal-video-caption" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  <figcaption id="zonal-video-caption">Streamwise velocity <em>u</em> in the launcher-type backward-facing-step configuration. The animation shows an unsteady low-speed region downstream of the step. Simulation visualization from my master’s research. Junoh Jung, RWTH Aachen University (2018).</figcaption>
</figure>

<p class="project-links"><a href="https://www.youtube.com/watch?v=Ex097CDDPNU">Watch on YouTube</a></p>

</section>

<section class="research-topic" markdown="1">

<h2 id="scientific-computing">High-performance computing experience</h2>

Parallel flow simulation, distributed machine learning, and numerical-method development using C/C++, Python, Fortran, MPI, and GPUs.

<div class="hpc-table-wrap" role="region" aria-label="High-performance computing experience summary" tabindex="0" markdown="0">
<table class="hpc-table">
  <thead>
    <tr><th scope="col">Institution / program</th><th scope="col">HPC systems &amp; scale</th><th scope="col">Development &amp; experience</th></tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Argonne National Laboratory</th>
      <td><strong>Aurora · ALCF</strong><br>Up to <strong>85 nodes · 1,020 MPI ranks</strong><br><small>12 ranks/node, one per GPU tile.<br>Separate allocation: 45,000 node-hours per six-month period, as sole PI (2025–present).</small></td>
      <td>Diff-NekRS: distributed, multi-timestep solver-in-the-loop training; hybrid physics–ML simulation; differentiable weak-form corrections.<br><a href="https://arxiv.org/abs/2609.23208">Diff-NekRS paper</a></td>
    </tr>
    <tr>
      <th scope="row">University of Michigan</th>
      <td><strong>U.S. Department of Defense (DoD) supercomputing resources</strong><br>Also used: Great Lakes; ME-PASCAL and ME-EULER local machines.</td>
      <td>Resolvent-based estimation from sparse measurements and feedback control; laminar airfoil-wake simulation and turbulent-airfoil LES.<br><strong>Served as manager of ME-PASCAL.</strong><br><a href="https://doi.org/10.1017/jfm.2025.10423">Laminar airfoil wake · JFM (2025)</a><br><a href="https://doi.org/10.1017/jfm.2026.11444">Turbulent wake · JFM (2026)</a></td>
    </tr>
    <tr>
      <th scope="row">RWTH Aachen University</th>
      <td><strong>Cray XC40 · Stuttgart HPC Center</strong><br><strong>50 nodes · 1,200 CPU cores</strong><br><small>24 cores/node; launcher-flow simulation.</small></td>
      <td>Fully coupled RANS–LES in the Zonal Flow Solver; interpolation and parallel data exchange across overlapping meshes with different resolutions.<br><a href="https://publications.rwth-aachen.de/record/794112/files/794112.pdf">Master’s thesis, Section 6.2</a></td>
    </tr>
    <tr>
      <th scope="row"><a href="https://extremecomputingtraining.anl.gov/about">ATPESC</a> / <a href="https://www.alcf.anl.gov/events/2026-alcf-incite-gpu-hackathon">GPU Hackathon</a></th>
      <td><strong>Selected participant · August 2023</strong></td>
      <td>Argonne Training Program on Extreme-Scale Computing, funded by the U.S. Department of Energy.<br>Also participated in the <a href="https://www.alcf.anl.gov/events/2026-alcf-incite-gpu-hackathon">2026 ALCF INCITE GPU Hackathon</a>.</td>
    </tr>
  </tbody>
</table>
</div>

</section>
