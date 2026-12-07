---
layout: project
title: "Automobile Air-Conditioning System Redesign"
description: "Thermodynamic performance analysis of an R-1234yf refrigeration system."
year: 2026
tags: [Thermodynamics, Refrigeration, Engineering Analysis]
---

## Project Overview

**Course:** MAE 2210 – Thermodynamics

**Institution:** Cornell University

**Semester:** Fall 2026

## 1. Project Objective

The objective of this project is to redesign an automobile air-conditioning system by replacing R-134a with R-1234yf while maintaining the same cooling capacity and operating temperatures.

The performance of both refrigerants is evaluated through thermodynamic property analysis, compressor power calculations, cooling coefficient of performance, and refrigerant flow requirements.

## 2. Design Requirements

| Parameter | Specified Value |
|---|---:|
| Cooling capacity | 6.50 kW |
| Evaporator temperature | 5°C |
| Condenser temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Expansion valve | Isenthalpic |

## 3. System Assumptions

- Steady-state operation.
- Negligible pressure losses.
- Saturated vapor enters the compressor.
- Saturated liquid leaves the condenser.
- Negligible kinetic and potential energy changes.
- Constant enthalpy across the expansion valve.

## 4. Part A — Operating Pressures

### A1. Evaporator Pressure

Using the supplied R-1234yf saturation temperature table at 5°C:

$$
P_1=P_4=P_{sat}(5^\circ C)
$$

$$
\boxed{P_1=P_4=3.73075\ \text{bar abs.}}
$$

### A2. Condenser Pressure

Using the saturation temperature table at 50°C:

$$
P_2=P_3=P_{sat}(50^\circ C)
$$

$$
\boxed{P_2=P_3=13.023\ \text{bar abs.}}
$$

Both temperatures are available directly in the supplied property table. Therefore, no additional temperature interpolation is required.

### A3. Compressor Pressure Ratio

The compressor pressure ratio is calculated using absolute pressures.

$$
r_p=\frac{P_2}{P_1}
$$

$$
r_p=\frac{13.023}{3.73075}
$$

$$
\boxed{r_p=3.491}
$$

### A4. Comparison with R-134a

$$
\%\Delta r_p=\frac{3.491-3.64}{3.64}\times100
$$

$$
\boxed{\%\Delta r_p=-4.10\%}
$$

| Parameter | R-134a | R-1234yf |
|---|---:|---:|
| Evaporator pressure (bar abs.) | 3.626 | 3.73075 |
| Condenser pressure (bar abs.) | 13.189 | 13.023 |
| Compressor pressure ratio | 3.64 | 3.491 |

The replacement refrigerant results in a 4.10% reduction in compressor pressure ratio while maintaining the specified evaporator and condenser temperatures.

