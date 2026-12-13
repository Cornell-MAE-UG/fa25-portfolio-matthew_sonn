---
layout: default
title: "Wind Turbine Blade Design"
image: /assets/images/wind_turbine.jpeg
---

# Wind Turbine Blade Design & Experimental Testing

*MAE 4272 — Fluids and Heat Transfer Laboratory | Cornell University | Fall 2026*

<img src="{{ page.image | relative_url }}" alt="Wind tunnel testing facility at Cornell University" class="project-image" />

## Project Overview

As part of a four-person engineering team, I worked to design and experimentally evaluate a small-scale, three-blade wind turbine. Our objective was to maximize mechanical power extraction at a design operating point of 2,000 RPM and a wind speed of 5 m/s. The blades were designed for SLA 3D printing while satisfying dimensional, structural, manufacturing, and testing equipment constraints.

## Design Process

Our team compared several airfoil geometries and selected the SG6043 airfoil, which offered an approximately 18% higher predicted peak lift-to-drag ratio than the baseline NACA 4412 airfoil at the Reynolds numbers considered. Using aerodynamic modeling and blade element momentum theory, we developed spanwise twist and chord distributions to balance power extraction, aerodynamic drag, and structural loading. Our final six-inch blade design had a predicted material factor of safety of 13.8.

<div style="display: flex; align-items: center; gap: 10px;">
  <img src="{{ '/assets/images/establishing_blade.png' | relative_url }}" alt="Final wind turbine blade CAD model" style="width: 49%;" />
  <img src="{{ '/assets/images/twist_blade.png' | relative_url }}" alt="End view illustrating blade twist" style="width: 49%;" />
</div>

*Figure 1: CAD views of the final blade geometry, illustrating spanwise taper and twist.*

<img src="{{ '/assets/images/Blade_Detail.png' | relative_url }}" alt="Dimensioned engineering drawing of the final turbine blade" style="width: 100%;" />

*Figure 2: Engineering drawing of the final blade and hub attachment geometry.*

## Experimental Testing & Results

We tested our manufactured blades in a wind tunnel at three wind speeds, incrementally increasing the load using a magnetic particle brake until the rotor stalled. Measurements of torque, rotational speed, and wind velocity were used to generate power curves and evaluate aerodynamic efficiency. The highest recorded shaft power was 1.59 W at 2,171 RPM, and the blades satisfied all structural and geometric constraints without damage. Although our maximum measured power coefficient of 0.111 fell below our target of 0.30, we identified differences between the design and experimental Reynolds numbers as a potential contributor, informing recommendations for future design iterations.
<img src="{{ '/assets/images/blade_power_curves.png' | relative_url }}" alt="Experimental power curves at three wind speeds" style="width: 100%;" />

<p><em>Figure 3: Experimental shaft power as a function of rotational speed at three wind speeds.</em></p>

## My Contribution

My primary contributions included developing the experimental testing procedure, conducting wind tunnel testing, collecting performance data, and providing input on aerodynamic and geometric design decisions. I also collaborated with my teammates to troubleshoot equipment malfunctions during our initial testing session and successfully complete a second round of testing. This project strengthened my experience in experimental design, aerodynamic engineering, technical decision-making, and collaborative problem-solving.

[View Full Technical Report]({{ '/assets/Small wind-turbine blades design project - Final Report.pdf' | relative_url }})
