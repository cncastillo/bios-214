<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="figures/stanford-medicine-white.svg">
    <img align="left" src="figures/stanford-medicine.svg" alt="Stanford School of Medicine" width="180">
  </picture>
</p>

<h1 align="right">BIOS 214</h1>

<p align="right">
  <strong>Open-Source MRI Sequence Development</strong><br>
  Simulation to Scanner<br>
  Stanford University · Autumn 2026
</p>

<br clear="all">

<p align="center">
  <img src="lecture/0/figures/course-banner.jpg" alt="Designing an MRI experiment, from simulation to the scanner" width="400">
</p>

<p align="center">
  <a href="https://www.youtube.com/playlist?list=PLF_yz5Cri1V4">
    <img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fcncastillo%2Fbios-214%2Fbadges%2Fyoutube-views.json&amp;logo=youtube&amp;logoColor=white&amp;label=BIOS%20214&amp;labelColor=FF0000&amp;color=lightgrey" alt="Lifetime lecture views" title="Lifetime lecture views">
  </a>
</p>

<p align="center">
  <a href="https://cncastillo.github.io/teaching/bios-214/">Course website &amp; syllabus</a> ·
  <a href="https://cncastillo.github.io/bios-214/lecture/">Lecture slides</a> ·
  <a href="https://www.youtube.com/playlist?list=PLF_yz5Cri1V4">Lecture videos</a> ·
  <a href="https://cncastillo.github.io/bios-214/lab/">Laboratory activities</a>
</p>

<p align="center">
  Instructors: Carlos Castillo-Passi &amp; Daniel Ennis
</p>

Design, simulate, and test MRI sequences with Julia, Pluto notebooks, and coding agents.

## Get started

1. Follow the [setup instructions](https://cncastillo.github.io/teaching/bios-214/#setup) to install Julia 1.10 and Pluto 1.0.4 or later, and clone this repository.
2. **Open the cloned folder as a project in your desktop coding agent** so it can read `AGENTS.md` and the course skill.
3. Ask your coding agent to open [Activity 0](lab/0/activity0.jl), and complete it before the first class.

The HTML activities show saved results. To edit code and run Julia-backed controls, open the `.jl` notebook in Pluto.

## Resources

- [KomaMRI.jl](https://github.com/JuliaHealth/KomaMRI.jl): MRI simulation in Julia.
- [Pulseq](https://github.com/pulseq/pulseq): Open-source MRI pulse sequence development.
- [BartIO.jl](https://github.com/MagneticResonanceImaging/BartIO.jl): BART commands and data I/O from Julia.
- [BART](https://mrirecon.codeberg.page/): Berkeley Advanced Reconstruction Toolbox.
- [MRIReco.jl](https://github.com/MagneticResonanceImaging/MRIReco.jl): MRI reconstruction in Julia.
- [OpenReconContainers](https://github.com/mcgrathcm/OpenReconContainers): Docker containers for the course’s OpenRecon reconstructions.
