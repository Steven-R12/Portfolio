---
layout: project
title: "Automobile Air Conditioning Redesign"
description: "Evaluating the performance of R-1234yf as a replacement for R-134a."
year: 2026
tags: [Thermodynamics, Automotive Engineering]
---

As part of my thermodynamics coursework at Cornell University, I was tasked with redesigning an automobile air conditioning system to operate with R-1234yf instead of R-134a. The goal was to determine how changing the refrigerant would affect the system's performance without compromising its cooling capacity.

The system operates on a conventional vapor-compression refrigeration cycle consisting of a compressor, condenser, expansion valve, and evaporator.

## Design Constraints

The original and redesigned systems operate under the same conditions, allowing for a direct comparison of the two refrigerants.

| Parameter | Value |
|---|---:|
| Cooling capacity | 6.50 kW |
| Evaporator temperature | 5°C |
| Condenser temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Suction superheat | 0 K |
| Liquid subcooling | 0 K |

For this analysis, I assumed steady-state operation, negligible pressure losses, and negligible changes in kinetic and potential energy. The refrigerant enters the compressor as saturated vapor and leaves the condenser as saturated liquid. The expansion process is assumed to occur at constant enthalpy.

## Thermodynamic Analysis

I began by determining the operating pressures of R-1234yf using the supplied saturation temperature table. Since the evaporator and condenser temperatures are fixed, their corresponding saturation pressures establish the low- and high-pressure sides of the cycle.

$$
\begin{aligned}
P_1=P_4&=P_{\mathrm{sat}}(5^\circ C)\\
&=3.73075\ \mathrm{bar}
\end{aligned}
$$

$$
\begin{aligned}
P_2=P_3&=P_{\mathrm{sat}}(50^\circ C)\\
&=13.023\ \mathrm{bar}
\end{aligned}
$$

Using these absolute pressures, I calculated the pressure ratio across the compressor.

$$
r_p=\frac{P_2}{P_1}
=\frac{13.023}{3.73075}
=3.491
$$

Compared to the original R-134a system, the change in pressure ratio is

$$
\frac{3.491-3.64}{3.64}\times100
=-4.10\%
$$

Although the operating temperatures remain unchanged, the replacement refrigerant produces a slightly higher evaporator pressure and a lower condenser pressure. This results in a reduction in the pressure ratio across the compressor.

| Operating condition | R-134a | R-1234yf |
|---|---:|---:|
| Evaporator pressure (bar abs.) | 3.626 | 3.73075 |
| Condenser pressure (bar abs.) | 13.189 | 13.023 |
| Pressure ratio | 3.64 | 3.491 |
