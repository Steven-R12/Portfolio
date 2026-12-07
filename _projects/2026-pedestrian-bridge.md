---
layout: project
title: "Lightweight Pedestrian Bridge Design"
description: "Structural design and weight optimization of a pedestrian truss bridge."
year: 2026
tags: [Structural Analysis, Statics, Mechanical Design]
---

For my ENGRD 2020 project at Cornell University, I was tasked with designing a lightweight pedestrian bridge capable of spanning a narrow gorge in Ithaca. The goal was to minimize the amount of structural material while ensuring that the bridge could safely support the specified pedestrian load.

## Design Requirements

| Parameter | Requirement |
|---|---:|
| Bridge span | 12 m |
| Truss height | 2 to 3 m |
| Bridge width | 2 m |
| Total pedestrian load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Support conditions | Pin and roller |

The pedestrian load is distributed equally between the two longitudinal trusses. The weight of the structural members must also be accounted for in the final design.

## Initial Design

I selected a Pratt truss as my initial configuration because its diagonal members primarily experience tension under vertical loading. This is advantageous when designing a lightweight structure since long compression members are more susceptible to buckling.

My initial design consists of six panels, each measuring 2 m in length, with a truss height of 2.5 m.

| Geometric parameter | Value |
|---|---:|
| Panel length | 2.0 m |
| Truss height | 2.5 m |
| Horizontal member length | 2.0 m |
| Vertical member length | 2.5 m |
| Diagonal member length | 3.2016 m |
| Joints per truss | 14 |
| Members per truss | 25 |

The diagonal member length and angle were determined from the geometry of each panel.

$$
L_d=\sqrt{2^2+2.5^2}=3.2016\ \mathrm{m}
$$

$$
\theta=\tan^{-1}\left(\frac{2.5}{2}\right)
=51.34^\circ
$$

Before proceeding with the force analysis, I checked the static determinacy of the proposed truss.

$$
m+r=2j
$$

$$
25+3=2(14)=28
$$

The triangulated geometry and support conditions allow the member forces to be determined using the equations of static equilibrium.
