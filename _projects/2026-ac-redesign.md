---
layout: project
title: "Automobile Air Conditioning Redesign"
description: "An investigation into the effects of replacing R-134a with R-1234yf in an automotive refrigeration system."
year: 2026
tags: [Thermodynamics, Automotive Engineering]
image: "/assets/images/ac-redesign/Overview.jpeg"
---

For my MAE 2210 thermodynamics project at Cornell University, I investigated what would happen if the refrigerant in an automobile's air conditioning system was changed from R-134a to R-1234yf. The objective was to maintain the original cooling capacity of 6.50 kW and determine whether the existing system could still meet its performance requirements.

I was particularly interested in how the change in refrigerant would affect the compressor and whether the original components would still be suitable.

The system consists of four main components: a compressor, condenser, expansion valve, and evaporator. Before beginning the calculations, I sketched the refrigeration cycle to establish the four thermodynamic states and their respective operating conditions.

<figure>
  <img src="{{ '/assets/images/ac-redesign/Cycle.jpeg' | relative_url }}" alt="Refrigeration cycle sketch" style="width:100%; border-radius:4px;">
  <figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 1. My initial sketch of the refrigeration cycle.</figcaption>
</figure>

## Operating Conditions

To isolate the effects of changing the refrigerant, the cooling capacity, evaporator temperature, condenser temperature, and compressor efficiency were held constant.

| Parameter | Specified Value |
|---|---:|
| Cooling capacity | 6.50 kW |
| Evaporator temperature | 5°C |
| Condenser temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Suction superheat | 0 K |
| Liquid subcooling | 0 K |

The analysis assumes steady state operation with negligible pressure losses and negligible changes in kinetic and potential energy. The refrigerant enters the compressor as saturated vapor and leaves the condenser as saturated liquid. The expansion valve operates at constant enthalpy.

## Refrigerant Properties and Cycle Analysis

I started with the supplied R-1234yf property tables. Since both saturation temperatures were given, I was able to determine the operating pressures directly without having to interpolate between temperatures.

$$
\begin{aligned}
P_1=P_4&=P_{\mathrm{sat}}(5^\circ C)\\
&=3.73075\ \mathrm{bar}\\[8pt]
P_2=P_3&=P_{\mathrm{sat}}(50^\circ C)\\
&=13.023\ \mathrm{bar}
\end{aligned}
$$

Using these absolute pressures, the compressor pressure ratio and its percentage change relative to the original system are

$$
\begin{aligned}
r_p&=\frac{P_2}{P_1}
=\frac{13.023}{3.73075}
=3.491\\[10pt]
\%\Delta r_p&=\frac{3.491-3.64}{3.64}\times100\\
&=-4.10\%
\end{aligned}
$$

Even though both systems operate at the same temperatures, their pressures are slightly different. R-1234yf operates at a higher evaporator pressure and a lower condenser pressure, giving it a smaller compression ratio.

<figure>
  <img src="{{ '/assets/images/ac-redesign/Operating%20Pressure%20Calculations.jpeg' | relative_url }}" alt="Operating pressure calculations" style="width:100%; border-radius:4px;">
  <figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 2. Working through the operating pressures and compressor pressure ratio.</figcaption>
</figure>

With the pressures established, I moved on to finding the properties at each point in the cycle. The values needed from the saturation temperature table are shown below.

| Property | At 5°C | At 50°C |
|---|---:|---:|
| Saturated liquid enthalpy (kJ/kg) | 206.51 | 269.85 |
| Saturated vapor enthalpy (kJ/kg) | 366.52 | 391.98 |
| Saturated liquid entropy (kJ/kg·K) | 1.0234 | 1.2312 |
| Saturated vapor entropy (kJ/kg·K) | 1.5987 | 1.6092 |

At state 1, the refrigerant is a saturated vapor entering the compressor. At state 3, it is a saturated liquid leaving the condenser. The enthalpy at state 4 is equal to that at state 3 because no work is produced during the throttling process and heat transfer is neglected.

$$
\begin{aligned}
h_1&=366.52\ \mathrm{kJ/kg}\\
s_1&=1.5987\ \mathrm{kJ/(kg\cdot K)}\\
v_1&=0.048235\ \mathrm{m^3/kg}\\[8pt]
h_3&=h_4=269.85\ \mathrm{kJ/kg}
\end{aligned}
$$

The refrigerant leaving the expansion valve is a mixture of liquid and vapor. Its quality can be calculated using the saturated properties at the evaporator temperature.

$$
\begin{aligned}
x_4&=\frac{h_4-h_f}{h_g-h_f}\\[6pt]
&=\frac{269.85-206.51}{366.52-206.51}\\[6pt]
&=0.39585
\end{aligned}
$$

This means that approximately 39.6% of the refrigerant mass is vapor when it enters the evaporator.

The compressor outlet was the more interesting part of the analysis. I first considered an ideal isentropic compression process before accounting for the actual compressor efficiency.

$$
s_{2s}=s_1=1.5987\ \mathrm{kJ/(kg\cdot K)}
$$

At the condenser pressure, the saturated liquid entropy is 1.2312 kJ/(kg·K), while the saturated vapor entropy is 1.6092 kJ/(kg·K). Since the isentropic outlet entropy falls between these two values, state 2s lies within the saturation dome.

Rather than using the superheated vapor table, I used the mixture relations to interpolate between the saturated liquid and vapor properties.

$$
\begin{aligned}
x_{2s}&=\frac{s_{2s}-s_f}{s_g-s_f}\\[6pt]
&=\frac{1.5987-1.2312}{1.6092-1.2312}\\[6pt]
&=0.97222\\[12pt]
h_{2s}&=h_f+x_{2s}(h_g-h_f)\\
&=269.85+0.97222(391.98-269.85)\\
&=388.5875\ \mathrm{kJ/kg}
\end{aligned}
$$

The actual compressor is only 75% efficient, so its discharge enthalpy is higher than the ideal value.

$$
\begin{aligned}
\eta_c&=\frac{h_{2s}-h_1}{h_2-h_1}\\[10pt]
h_2&=h_1+\frac{h_{2s}-h_1}{\eta_c}\\[6pt]
&=366.52+\frac{388.5875-366.52}{0.75}\\[6pt]
&=395.9433\ \mathrm{kJ/kg}
\end{aligned}
$$

Unlike the ideal outlet, the actual compressor outlet falls in the superheated vapor region. I included a temperature versus entropy diagram in my whiteboard calculations to visualize the difference between the two compression processes.

<figure>
  <img src="{{ '/assets/images/ac-redesign/State%20Properties.jpeg' | relative_url }}" alt="Thermodynamic state calculations" style="width:100%; border-radius:4px;">
  <figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 3. State property calculations and a qualitative temperature versus entropy diagram.</figcaption>
</figure>

The following table summarizes the states used for the remainder of the analysis.

| State | Pressure (bar abs.) | Temperature or Phase | Enthalpy (kJ/kg) |
|---|---:|---|---:|
| 1 | 3.73075 | 5°C, saturated vapor | 366.52 |
| 2s | 13.023 | 50°C, liquid and vapor mixture | 388.59 |
| 2 | 13.023 | Superheated vapor | 395.94 |
| 3 | 13.023 | 50°C, saturated liquid | 269.85 |
| 4 | 3.73075 | 5°C, liquid and vapor mixture | 269.85 |

The compressor inlet entropy is 1.5987 kJ/(kg·K), and its specific volume is 0.048235 m³/kg. The calculated vapor qualities at states 2s and 4 are 0.97222 and 0.39585, respectively.

## System Performance

Once the state properties were determined, I could calculate the cooling provided by each kilogram of refrigerant and the amount of refrigerant needed to maintain the original cooling capacity. These two quantities are directly related through the evaporator energy balance.

$$
\begin{aligned}
q_e&=h_1-h_4\\
&=366.52-269.85\\
&=96.67\ \mathrm{kJ/kg}\\[12pt]
\dot{m}&=\frac{\dot{Q}_e}{q_e}\\[6pt]
&=\frac{6.50}{96.67}\\[6pt]
&=0.067239\ \mathrm{kg/s}
\end{aligned}
$$

The compressor power can then be found using the mass flow rate and the change in enthalpy during compression. Together with the specified cooling capacity, this gives the coefficient of performance of the new system.

$$
\begin{aligned}
\dot{W}_c&=\dot{m}(h_2-h_1)\\
&=0.067239(395.9433-366.52)\\
&=1.9784\ \mathrm{kW}\\[12pt]
COP_R&=\frac{\dot{Q}_e}{\dot{W}_c}\\[6pt]
&=\frac{6.50}{1.9784}\\[6pt]
&=3.2855
\end{aligned}
$$

For every kilowatt supplied to the compressor, the system provides approximately 3.29 kW of cooling. The condenser must reject both the energy absorbed by the evaporator and the work supplied to the compressor.

$$
\begin{aligned}
\dot{Q}_c&=\dot{Q}_e+\dot{W}_c\\
&=6.50+1.9784\\
&=8.4784\ \mathrm{kW}
\end{aligned}
$$

Since I also wanted to determine whether the original compressor could handle the replacement refrigerant, I calculated the volumetric flow rate at its inlet.

$$
\begin{aligned}
\dot{V}_1&=\dot{m}v_1\\
&=(0.067239)(0.048235)\\
&=0.00324328\ \mathrm{m^3/s}\\
&=11.6758\ \mathrm{m^3/h}
\end{aligned}
$$

<figure>
  <img src="{{ '/assets/images/ac-redesign/System%20Performance.jpeg' | relative_url }}" alt="System performance and energy balance calculations" style="width:100%; border-radius:4px;">
  <figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 4. My performance calculations and energy balance for the refrigeration cycle.</figcaption>
</figure>

## Comparing the Two Refrigerants

At this point, I had enough information to compare the redesigned system with the original R-134a system. I calculated the percentage change in each quantity using the original system as the reference.

$$
\%\Delta X=\frac{X_{yf}-X_{134a}}{X_{134a}}\times100
$$

The largest changes were in the refrigeration effect and the amount of refrigerant that needed to circulate through the system.

$$
\begin{aligned}
\%\Delta q_e
&=\frac{96.67-129.20}{129.20}\times100\\
&=-25.18\%\\[12pt]
\%\Delta\dot{m}
&=\frac{0.067239-0.05031}{0.05031}\times100\\
&=33.65\%\\[12pt]
\%\Delta\dot{V}_1
&=\frac{11.6758-10.19}{10.19}\times100\\
&=14.58\%
\end{aligned}
$$

Although the replacement refrigerant requires approximately 34% more mass flow, the volumetric flow rate only increases by about 15%. This difference comes from the specific volume of the refrigerant at the compressor inlet.

The volumetric flow rate is related to the compressor displacement through

$$
\dot{V}_1=\eta_v V_d N
$$

If the rotational speed and volumetric efficiency of the compressor remain the same, the required displacement ratio becomes

$$
\begin{aligned}
\frac{V_{d,yf}}{V_{d,134a}}
&=\frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}}\\[6pt]
&=\frac{11.6758}{10.19}\\[6pt]
&=1.1458
\end{aligned}
$$

This corresponds to a 14.58% increase in compressor displacement.

I also compared the power consumption, coefficient of performance, and heat rejected by the condenser to see how the change in refrigerant would affect the overall energy requirements.

$$
\begin{aligned}
\%\Delta\dot{W}_c
&=\frac{1.9784-1.79}{1.79}\times100\\
&=10.53\%\\[12pt]
\%\Delta COP_R
&=\frac{3.2855-3.63}{3.63}\times100\\
&=-9.49\%\\[12pt]
\%\Delta\dot{Q}_c
&=\frac{8.4784-8.29}{8.29}\times100\\
&=2.27\%
\end{aligned}
$$

Finally, I calculated the absolute and percentage changes in the operating pressures.

$$
\begin{aligned}
\Delta P_e&=3.73075-3.626\\
&=0.10475\ \mathrm{bar}\\[6pt]
\%\Delta P_e&=2.89\%\\[12pt]
\Delta P_c&=13.023-13.189\\
&=-0.166\ \mathrm{bar}\\[6pt]
\%\Delta P_c&=-1.26\%
\end{aligned}
$$

<figure>
  <img src="{{ '/assets/images/ac-redesign/refrigerant%20comparison.jpeg' | relative_url }}" alt="Refrigerant comparison calculations" style="width:100%; border-radius:4px;">
  <figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 5. Calculating the differences between the original and redesigned systems.</figcaption>
</figure>

## Final Results

| Parameter | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator pressure (bar abs.) | 3.626 | 3.731 | +2.89% |
| Condenser pressure (bar abs.) | 13.189 | 13.023 | −1.26% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.18% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Discharge enthalpy (kJ/kg) | 286.22 | 395.94 | N/A |
| Compressor power (kW) | 1.79 | 1.9784 | +10.53% |
| Cooling COP | 3.63 | 3.2855 | −9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +2.27% |
| Inlet volume flow (m³/h) | 10.19 | 11.6758 | +14.58% |
| Compressor pressure ratio | 3.64 | 3.491 | −4.10% |
| Relative compressor displacement | 1.000 | 1.146 | +14.58% |

The absolute enthalpy values are included for completeness, but their percentage change is not reported because the two refrigerant property tables may use different reference states.

## Engineering Discussion

What I found most interesting about this project was that maintaining the same cooling capacity did not necessarily mean that the system could operate with the same components.

The pressure ratio actually decreased with R-1234yf, but the compressor still required more power. The refrigeration effect was lower, meaning that more refrigerant had to circulate to achieve the same amount of cooling.

If I were to implement this conversion in an actual automobile, the compressor would be the first component I would evaluate. Assuming its speed and volumetric efficiency remain constant, it would need approximately 14.58% more displacement. I would also look at whether the existing expansion valve could accommodate the increased mass flow rate and whether its opening characteristics would need to be adjusted for the different operating pressures.

The condenser would need to reject an additional 0.1884 kW of heat. Although this is a relatively small increase compared with the change in compressor requirements, its capacity would still need to be checked.

Overall, the redesigned system provides the required 6.50 kW of cooling, but it does so at the expense of higher compressor power and a lower coefficient of performance.

This analysis was limited to the specified operating conditions. In an actual vehicle, factors such as ambient temperature, compressor speed, pressure losses, heat exchanger performance, and refrigerant compatibility would also influence the design. These would be worth investigating further before selecting replacement components.
