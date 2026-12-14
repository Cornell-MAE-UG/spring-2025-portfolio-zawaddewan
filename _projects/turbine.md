---
layout: project
title: MAE 4272 Blade Design
description: MAE 4272 Project
technologies: AI, Python, Fusion 360
image: /assets/images/4272CAD.png
---

## Project overview

For MAE 4272, we were asked to design a wind turbine blade to a set of design specifications. Namely, we were tasked with designing a wind turbine, about 6 in diameter, that would maximize power under a Weibull distribution centered about 5 m/s. This was done in groups of four formed from our lab sections, and this served as our final project for the semester.

## Design Process and Testing Summary
Our blades were designed via Schmitz theory, a design theory that seeks to optimize the chord and pitch along the blade given the angle of attack, tip speed ratio, and airfoil cross-section. We picked an angle of attack of 10 degrees and developed a Python script to predict the power and power coefficient of our design at different RPM, wind speed, and TSR. We then took three power curves by testing a 3-D-printed replica of our model in a wind tunnel. We then compared the power and power coefficients between our predictions and experimental data.

## Individual Contribution
I was responsible for idea generation, developing our experimental procedure, leading the physical experiments, and collating all of our information for the final report.


![Plots]({{ "/assets/images/4272plots.png" | relative_url }}){: .inline-image-r style="width: 200px"}
