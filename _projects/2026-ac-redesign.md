---
layout: project
title: "Automobile Air Conditioning Redesign"
description: "Evaluating the performance of R-1234yf as a replacement for R-134a."
year: 2026
tags: [Thermodynamics, Automotive Engineering]
image: "/assets/images/ac-redesign/Overview.jpeg"
---

As part of my thermodynamics coursework at Cornell University, I was tasked with redesigning an automobile air conditioning system to operate with R-1234yf instead of R-134a. The goal was to determine how changing the refrigerant would affect the system's performance without compromising its cooling capacity.

The system operates on a conventional vapor-compression refrigeration cycle consisting of a compressor, condenser, expansion valve, and evaporator.

![Refrigeration cycle]({{ '/assets/images/ac-redesign/Cycle.jpeg' | relative_url }})

*Figure 1. Schematic of the R-1234yf vapor-compression refrigeration cycle.*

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

![Operating pressure calculations]({{ '/assets/images/ac-redesign/Operating%20Pressure%20Calculations.jpeg' | relative_url }})

*Figure 2. Hand calculations of the operating pressures and compressor pressure ratio.*

### Determining the Refrigerant Properties

After establishing the operating pressures, I used the R-1234yf saturation tables to determine the properties of the refrigerant throughout the cycle.

At the compressor inlet, the refrigerant is a saturated vapor at 5°C. From the temperature table, I obtained

$$
\begin{aligned}
h_1 &= 366.52\ \mathrm{kJ/kg}\\
s_1 &= 1.5987\ \mathrm{kJ/(kg\cdot K)}\\
v_1 &= 0.048235\ \mathrm{m^3/kg}
\end{aligned}
$$

The refrigerant leaves the condenser as a saturated liquid at 50°C. Since the expansion valve operates at constant enthalpy,

$$
h_3=h_4=269.85\ \mathrm{kJ/kg}
$$

The expansion process produces a mixture of liquid and vapor. I determined the quality at the evaporator inlet using the saturated liquid and vapor enthalpies at 5°C.

$$
x_4=\frac{h_4-h_f}{h_g-h_f}
=\frac{269.85-206.51}{366.52-206.51}
=0.39585
$$

Approximately 39.6% of the refrigerant mass is in the vapor phase after expansion.

Determining the compressor outlet required additional consideration. For an ideal isentropic compression process, the outlet entropy is equal to the inlet entropy.

$$
s_{2s}=s_1=1.5987\ \mathrm{kJ/(kg\cdot K)}
$$

At the condenser pressure, the saturated liquid and vapor entropies are 1.2312 and 1.6092 kJ/(kg·K), respectively. The isentropic outlet entropy lies between these values, placing the state inside the saturation dome.

I therefore used the mixture relations rather than the superheated vapor table to determine the ideal discharge enthalpy.

$$
x_{2s}=\frac{1.5987-1.2312}{1.6092-1.2312}
=0.97222
$$

$$
\begin{aligned}
h_{2s}&=h_f+x_{2s}(h_g-h_f)\\
&=269.85+0.97222(391.98-269.85)\\
&=388.5875\ \mathrm{kJ/kg}
\end{aligned}
$$

Accounting for the specified compressor isentropic efficiency of 75%, the actual discharge enthalpy becomes

$$
\begin{aligned}
\eta_c&=\frac{h_{2s}-h_1}{h_2-h_1}\\[6pt]
h_2&=h_1+\frac{h_{2s}-h_1}{\eta_c}\\[6pt]
&=366.52+\frac{388.5875-366.52}{0.75}\\[6pt]
&=395.9433\ \mathrm{kJ/kg}
\end{aligned}
$$

Unlike the ideal isentropic outlet, the actual compressor outlet is in the superheated vapor region because its enthalpy exceeds the saturated vapor enthalpy at the condenser pressure.

The resulting thermodynamic states are summarized below.

| State | Pressure (bar abs.) | Temperature (°C) / Phase | Enthalpy (kJ/kg) |
|---|---:|---|---:|
| 1 | 3.73075 | 5°C, saturated vapor | 366.52 |
| 2s | 13.023 | 50°C, two-phase mixture | 388.59 |
| 2 | 13.023 | Superheated vapor | 395.94 |
| 3 | 13.023 | 50°C, saturated liquid | 269.85 |
| 4 | 3.73075 | 5°C, two-phase mixture | 269.85 |

The compressor inlet specific volume is 0.048235 m³/kg, and its entropy is 1.5987 kJ/(kg·K). These state properties establish the basis for the subsequent system performance calculations.

![Thermodynamic state properties]({{ '/assets/images/ac-redesign/State%20Properties.jpeg' | relative_url }})

*Figure 3. Refrigerant state calculations and preliminary T-s diagram.*

## System Performance

With the thermodynamic properties established, I evaluated the performance of the redesigned refrigeration cycle. The first step was to determine the amount of heat absorbed by the refrigerant as it passes through the evaporator.

$$
\begin{aligned}
q_e &= h_1-h_4\\
&=366.52-269.85\\
&=96.67\ \mathrm{kJ/kg}
\end{aligned}
$$

Since the cooling capacity must remain at 6.50 kW, the required refrigerant mass flow rate depends directly on the refrigeration effect.

$$
\dot{m}=\frac{\dot{Q}_e}{q_e}
=\frac{6.50}{96.67}
=0.067239\ \mathrm{kg/s}
$$

I then used the enthalpy difference across the compressor to determine the power required to circulate and compress the refrigerant.

$$
\begin{aligned}
\dot{W}_c&=\dot{m}(h_2-h_1)\\
&=0.067239(395.9433-366.52)\\
&=1.9784\ \mathrm{kW}
\end{aligned}
$$

The cooling coefficient of performance can be determined from the ratio of the evaporator cooling capacity to the compressor power input.

$$
COP_R=\frac{\dot{Q}_e}{\dot{W}_c}
=\frac{6.50}{1.9784}
=3.2855
$$

For every kilowatt of power supplied to the compressor, the redesigned system provides approximately 3.29 kW of cooling.

Applying the first law of thermodynamics to the entire refrigeration cycle gives the heat-rejection requirement at the condenser.

$$
\begin{aligned}
\dot{Q}_c&=\dot{Q}_e+\dot{W}_c\\
&=6.50+1.9784\\
&=8.4784\ \mathrm{kW}
\end{aligned}
$$

Another important consideration is the volume of refrigerant entering the compressor. This quantity is particularly relevant when determining whether the original compressor can accommodate the replacement refrigerant.

$$
\begin{aligned}
\dot{V}_1&=\dot{m}v_1\\
&=(0.067239)(0.048235)\\
&=0.00324328\ \mathrm{m^3/s}\\
&=11.6758\ \mathrm{m^3/h}
\end{aligned}
$$

The calculated performance quantities are summarized below.

| Performance parameter | R-1234yf |
|---|---:|
| Cooling capacity (kW) | 6.50 |
| Refrigeration effect (kJ/kg) | 96.67 |
| Refrigerant mass flow rate (kg/s) | 0.067239 |
| Compressor power (kW) | 1.9784 |
| Cooling COP | 3.2855 |
| Condenser heat rejection (kW) | 8.4784 |
| Compressor inlet volume flow (m³/h) | 11.6758 |

These results provide the basis for evaluating whether the original air conditioning components can maintain the required cooling capacity after the refrigerant conversion.

![System performance calculations]({{ '/assets/images/ac-redesign/System%20Performance.jpeg' | relative_url }})

*Figure 4. System performance calculations and overall energy balance.*

## Evaluating the Refrigerant Conversion

After calculating the performance of the R-1234yf system, I compared the results with the original R-134a system to determine what changes would be necessary to maintain the same cooling capacity.

The percentage change in each performance parameter was calculated using

$$
\%\Delta X=\frac{X_{yf}-X_{134a}}{X_{134a}}\times100
$$

One of the most significant differences between the two refrigerants was the required mass flow rate.

$$
\%\Delta\dot{m}
=\frac{0.067239-0.05031}{0.05031}\times100
=33.65\%
$$

Since R-1234yf has a lower refrigeration effect under the specified operating conditions, a greater mass of refrigerant must circulate through the system to provide the same cooling capacity.

The compressor inlet volumetric flow rate also increased.

$$
\%\Delta\dot{V}_1
=\frac{11.6758-10.19}{10.19}\times100
=14.58\%
$$

This increase has direct implications for the compressor design. The relationship between volumetric flow rate, compressor displacement, rotational speed, and volumetric efficiency is

$$
\dot{V}_1=\eta_v V_d N
$$

Assuming the compressor speed and volumetric efficiency remain unchanged,

$$
\frac{V_{d,yf}}{V_{d,134a}}
=\frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}}
=\frac{11.6758}{10.19}
=1.1458
$$

The compressor would therefore require approximately 14.58% greater displacement.

I also compared the compressor power, cooling COP, and condenser heat-rejection requirements.

$$
\begin{aligned}
\%\Delta\dot{W}_c
&=\frac{1.9784-1.79}{1.79}\times100\\
&=10.53\%\\[8pt]
\%\Delta COP_R
&=\frac{3.2855-3.63}{3.63}\times100\\
&=-9.49\%\\[8pt]
\%\Delta\dot{Q}_c
&=\frac{8.4784-8.29}{8.29}\times100\\
&=2.27\%
\end{aligned}
$$

Although the cooling capacity remains constant, the redesigned system requires more compressor power and rejects more heat through the condenser.

The operating pressures also change despite maintaining the same evaporator and condenser temperatures.

$$
\begin{aligned}
\Delta P_e&=3.73075-3.626\\
&=0.10475\ \mathrm{bar}\\[6pt]
\%\Delta P_e&=2.89\%\\[10pt]
\Delta P_c&=13.023-13.189\\
&=-0.166\ \mathrm{bar}\\[6pt]
\%\Delta P_c&=-1.26\%
\end{aligned}
$$

![Refrigerant comparison]({{ '/assets/images/ac-redesign/refrigerant%20comparison.jpeg' | relative_url }})

*Figure 5. Comparison of the R-134a and R-1234yf refrigeration systems.*

## Results

| Performance parameter | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator pressure (bar abs.) | 3.626 | 3.731 | +2.89% |
| Condenser pressure (bar abs.) | 13.189 | 13.023 | -1.26% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | — |
| Compressor power (kW) | 1.79 | 1.9784 | +10.53% |
| Cooling COP | 3.63 | 3.2855 | -9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +2.27% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.6758 | +14.58% |
| Compressor pressure ratio | 3.64 | 3.491 | -4.10% |
| Relative compressor displacement | 1.000 | 1.146 | +14.58% |

## Design Implications

The results show that replacing the refrigerant is not necessarily as straightforward as removing R-134a and charging the system with R-1234yf.

The main challenge is the increase in refrigerant flow required to maintain the original cooling capacity. Under the assumptions used in this analysis, the compressor displacement would need to increase by approximately 14.58%. The expansion valve would also need to be evaluated and potentially resized or recalibrated to accommodate the greater refrigerant mass flow rate and different operating pressures.

The condenser would need to reject an additional 0.1884 kW of heat. While this is a relatively small increase, the existing condenser's capacity would need to be verified.

## Conclusion

Under the specified operating conditions, the redesigned R-1234yf system maintains the required cooling capacity of 6.50 kW. However, it requires greater refrigerant circulation and compressor power while operating at a lower coefficient of performance.

This project demonstrates how the thermodynamic properties of a working fluid influence the design and sizing of refrigeration system components, even when the required cooling capacity remains unchanged.

The analysis assumes idealized operating conditions. An actual refrigerant conversion would require further investigation of compressor characteristics, heat exchanger performance, expansion valve behavior, and refrigerant-specific component compatibility.

## References

- MAE 2210 Homework 11 — Automobile Air Conditioning, Cornell University.
- R-1234yf Property Tables, supplied course spreadsheet.
- R-134a thermodynamic property tables, course textbook.
