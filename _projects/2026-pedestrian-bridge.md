---
layout: project
title: "Lightweight Pedestrian Bridge Design"
description: "Design, structural analysis and weight optimization of a pedestrian truss bridge."
year: 2026
tags: [Statics, Structural Analysis, Mechanical Design]
---

For my ENGRD 2020 project at Cornell University, I was tasked with designing a pedestrian bridge capable of spanning a narrow gorge in Ithaca. The main objective was to minimize the weight of the structure while ensuring that it could safely support the required pedestrian load.

Unlike a problem where the geometry and material are already given, this project allowed me to make my own design decisions regarding the truss configuration, dimensions, material and member cross sections.

## Design Requirements

| Parameter | Requirement |
|---|---:|
| Bridge span | 12 m |
| Truss height | 2 to 3 m |
| Bridge width | 2 m |
| Maximum pedestrian load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar truss with pin joints |

The pedestrian load is distributed equally between two identical longitudinal trusses. The weight of the structural members must also be included when evaluating the final design.

## Selecting a Truss Configuration

Before deciding on the geometry of the bridge, I considered three different configurations: the Pratt, Howe and Warren trusses.

One of my main considerations was how the members would behave under tension and compression. While a tension member primarily needs sufficient cross sectional area to resist yielding, a slender compression member may also experience buckling.

The critical buckling load of an ideal compression member is given by Euler's equation.

$$
P_{cr}=\frac{\pi^2EI}{(KL)^2}
$$

Since the critical load decreases with the square of the member length, longer compression members can require larger cross sections.

I chose the Pratt truss as my initial design because its diagonal members primarily experience tension under typical vertical loading. Since the diagonals are the longest members in my proposed geometry, this configuration offers a potential advantage when trying to minimize the weight of the bridge.

The Howe truss generally places its diagonals in compression, while the Warren truss offers a simpler triangular arrangement with potentially fewer members. Although both are viable configurations, I decided to begin my analysis with the Pratt truss.

<!-- Insert preliminary truss configuration sketches here. -->

## Initial Bridge Geometry

I divided the 12 m span into six equally sized panels and selected an initial truss height of 2.5 m. I chose this height because it falls in the middle of the allowable range and provides a reasonable starting point for further optimization.

| Geometric parameter | Initial design |
|---|---:|
| Overall span | 12 m |
| Bridge width | 2 m |
| Truss height | 2.5 m |
| Number of panels | 6 |
| Panel length | 2 m |
| Number of longitudinal trusses | 2 |

<!-- Insert dimensioned bridge drawing here. -->

Using the selected geometry, I calculated the lengths of the horizontal, vertical and diagonal members.

$$
\begin{aligned}
L_h&=\frac{12}{6}=2.0\ \mathrm{m}\\[8pt]
L_v&=2.5\ \mathrm{m}\\[8pt]
L_d&=\sqrt{L_h^2+L_v^2}\\
&=\sqrt{2^2+2.5^2}\\
&=3.2016\ \mathrm{m}
\end{aligned}
$$

The angle between each diagonal member and the horizontal chord is

$$
\theta=\tan^{-1}\left(\frac{2.5}{2}\right)
=51.34^\circ
$$

Each longitudinal truss consists of 14 joints and 25 members.

| Member type | Quantity per truss |
|---|---:|
| Top chord | 6 |
| Bottom chord | 6 |
| Vertical members | 7 |
| Diagonal members | 6 |
| Total | 25 |

Before beginning the force analysis, I checked whether the structure was statically determinate. For a planar truss, the relationship between the number of members, support reactions and joints is

$$
m+r=2j
$$

Substituting the values from my initial design,

$$
25+3=2(14)
$$

$$
28=28
$$

Together with the triangulated geometry and the pin and roller supports, this confirms that the proposed truss is stable in its plane and statically determinate. The member forces can therefore be calculated using the equations of static equilibrium.

This geometry serves as the baseline for my structural analysis. The final member dimensions and truss height will depend on the strength, buckling, deflection and weight calculations.
