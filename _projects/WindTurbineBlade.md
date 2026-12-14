---
layout: project
title: Wind Turbine Blade Design (MAE4272)
description: Designing, 3D printing, and wind tunnel testing a small-scale turbine rotor
technologies: [Fusion 360, Excel, 3D Printing, LabVIEW]
image: /assets/images/rotor-assembled.jpg
---

## MAE 4272 Final Project

Our four-person team designed, 3D printed, and wind tunnel tested a three-blade rotor that more than tripled the efficiency of the lab's baseline design.

- **3.2×** power coefficient vs. baseline (22.4% vs. 7.0%)
- **2×** peak power at a comparable wind speed
- **1.99 W** highest measured output, at the brake's 2 W limit

## Project Overview

Our team was asked to design turbine blades that pull as much power as possible out of a wind tunnel airflow, and to beat the lab's existing blade, which used a NACA 4412 airfoil and converted only about 7% of the wind's energy into shaft power. We had to work within real limits: a 6 inch maximum blade length, a rotor less than 2 inches deep, a 2000 RPM speed cap, a printed resin material, and a test brake that could only absorb about 2 W before overheating.

## Design Process

We started by comparing airfoils at the low Reynolds numbers our small blades would see, and chose the HAM-STD HS1-708 because its peak lift-to-drag ratio is 28% higher than the baseline airfoil's. Using blade element momentum theory, we split the blade into 20 stations and sized the chord and twist at each one so every section runs near the airfoil's best angle of attack. This produced a tapered blade that twists from about 34° at the root to 0° at the tip. Our spreadsheet fed the geometry straight into a parametric Fusion 360 model, so every calculation change updated the CAD automatically. We also had to make tradeoffs. The ideal root chord would have broken the 2 inch depth limit, so we capped it and accepted slightly worse airflow near the root, where the blade contributes the least torque. When our first model predicted more power than the wind physically contains, we caught the error by checking it against the Betz limit and used that as our design bound instead.

<img src="{{ '/assets/images/blade-cad.jpg' | relative_url }}"
     alt="Fusion 360 CAD model of the twisted, tapered blade"
     style="width:80%; max-width:800px; display:block;">
Parametric Fusion 360 blade model. The twisted, tapered geometry measures 1.92 inches deep, just under the 2 inch limit.

## Testing Summary

We printed the blades in Accura 25 resin and tested the assembled rotor in a wind tunnel on a magnetic-particle brake. At each wind speed we raised the brake load step by step, waited for steady readings, and recorded rotor speed and torque to build power curves, then calculated tip speed ratio and power coefficient. The first set of blades broke at the hub joint during an unloaded spin-up. Our stress model had only covered the blade itself, and the sharp, unfilleted corner at the joint concentrated stress well beyond what it predicted. We reprinted the blades, changed the procedure to start higher wind speeds with load already on the brake, and finished a full, repeatable data set. The final rotor produced twice the baseline's power at a comparable wind speed and reached a 22.4% power coefficient, confirming our airfoil hypothesis. Next steps would be a filleted, stronger hub joint, smoother blade surfaces, and a larger brake so we could test at our full design wind speed.

<img src="{{ '/assets/images/power-curves.jpg' | relative_url }}"
     alt="Plot of shaft power versus rotation rate at four wind speeds compared with the baseline blade"
     style="width:80%; max-width:800px; display:block;">
Measured power curves. At a comparable wind speed (green), our rotor more than doubled the baseline blade's peak power (purple).

Team: Ana Badea, Qing Yi Chen, Jason Bak, Nicole Kim
