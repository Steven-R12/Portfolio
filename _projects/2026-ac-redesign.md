---
layout: project
title: "Automobile Air Conditioning Redesign"
description: "An investigation into the effects of replacing R-134a with R-1234yf in an automotive refrigeration system."
year: 2026
tags: [Thermodynamics, Automotive Engineering]
image: "/assets/images/ac-redesign/Overview.jpeg"
---

For my MAE 2210 thermo project at Cornell, I looked at what happens if you swap the refrigerant in a car's A/C system from R-134a to R-1234yf. The goal was to keep the original 6.50 kW of cooling and see if the existing system could still meet its performance requirements.

I was mostly curious how the new refrigerant would affect the compressor, and whether the original parts would still work.

The system has four main components: a compressor, condenser, expansion valve and evaporator. Before doing any math, I sketched the cycle to lay out the four states and their operating conditions.

<figure>
  <img src="{{ '/assets/images/ac-redesign/Cycle.jpeg' | relative_url }}" alt="Refrigeration cycle sketch" style="width:100%; border-radius:4px;">
  <figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 1. My initial sketch of the refrigeration cycle.</figcaption>
</figure>

## Operating Conditions

To isolate the effect of the refrigerant, I held the cooling capacity, evaporator temperature, condenser temperature and compressor efficiency constant.

| Parameter | Specified Value |
|---|---:|
| Cooling capacity | 6.50 kW |
| Evaporator temperature | 5°C |
| Condenser temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Suction superheat | 0 K |
| Liquid subcooling | 0 K |

I'm assuming steady state operation, negligible pressure losses, and negligible changes in kinetic and potential energy. The refrigerant enters the compressor as saturated vapor and leaves the condenser as saturated liquid, and the expansion valve runs at constant enthalpy.

## Refrigerant Properties and Cycle Analysis

I started with the R-1234yf property tables we were given. Both saturation temperatures were specified, so I could read the pressures straight off the table without interpolating.

$$
\begin{aligned}
P_1=P_4&=P_{\mathrm{sat}}(5^\circ C)\\
&=3.73075\ \mathrm{bar}\\[8pt]
P_2=P_3&=P_{\mathrm{sat}}(50^\circ C)\\
&=13.023\ \mathrm{bar}
\end{aligned}
$$

With those absolute pressures, here's the compressor pressure ratio and how much it changed from the original system.

$$
\begin{aligned}
r_p&=\frac{P_2}{P_1}
=\frac{13.023}{3.73075}
=3.491\\[10pt]
\%\Delta r_p&=\frac{3.491-3.64}{3.64}\times100\\
&=-4.10\%
\end{aligned}
$$

Both systems run at the same temperatures, but the pressures aren't quite the same. R-1234yf has a slightly higher evaporator pressure and a slightly lower condenser pressure, so its compression ratio is smaller.

<figure>
  <img src="{{ '/assets/images/ac-redesign/Operating%20Pressure%20Calculations.jpeg' | relative_url }}" alt="Operating pressure calculations" style="width:100%; border-radius:4px;">
  <figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 2. Working through the operating pressures and compressor pressure ratio.</figcaption>
</figure>

Next I needed the properties at each state. These are the values I pulled from the saturation temperature table.

| Property | At 5°C | At 50°C |
|---|---:|---:|
| Saturated liquid enthalpy (kJ/kg) | 206.51 | 269.85 |
| Saturated vapor enthalpy (kJ/kg) | 366.52 | 391.98 |
| Saturated liquid entropy (kJ/kg·K) | 1.0234 | 1.2312 |
| Saturated vapor entropy (kJ/kg·K) | 1.5987 | 1.6092 |

State 1 is saturated vapor going into the compressor, and state 3 is saturated liquid coming out of the condenser. State 4 has the same enthalpy as state 3, since throttling does no work and I'm neglecting heat transfer.

$$
\begin{aligned}
h_1&=366.52\ \mathrm{kJ/kg}\\
s_1&=1.5987\ \mathrm{kJ/(kg\cdot K)}\\
v_1&=0.048235\ \mathrm{m^3/kg}\\[8pt]
h_3&=h_4=269.85\ \mathrm{kJ/kg}
\end{aligned}
$$

What comes out of the expansion valve is a liquid-vapor mixture, so I found its quality from the saturated properties at the evaporator temperature.

$$
\begin{aligned}
x_4&=\frac{h_4-h_f}{h_g-h_f}\\[6pt]
&=\frac{269.85-206.51}{366.52-206.51}\\[6pt]
&=0.39585
\end{aligned}
$$

So about 39.6% of the refrigerant is vapor when it enters the evaporator.

The compressor outlet was the most interesting part. I started with ideal isentropic compression, then adjusted for the real efficiency.

$$
s_{2s}=s_1=1.5987\ \mathrm{kJ/(kg\cdot K)}
$$

At the condenser pressure, the saturated liquid entropy is 1.2312 kJ/(kg·K) and the saturated vapor entropy is 1.6092 kJ/(kg·K). The isentropic outlet entropy sits between those two, so state 2s is inside the saturation dome.

Since it's a mixture, I used the quality relations to get its enthalpy.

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

The real compressor is only 75% efficient, so the actual discharge enthalpy is higher than the ideal one.

$$
\begin{aligned}
\eta_c&=\frac{h_{2s}-h_1}{h_2-h_1}\\[10pt]
h_2&=h_1+\frac{h_{2s}-h_1}{\eta_c}\\[6pt]
&=366.52+\frac{388.5875-366.52}{0.75}\\[6pt]
&=395.9433\ \mathrm{kJ/kg}
\end{aligned}
$$

Unlike the ideal outlet, the actual outlet ends up in the superheated vapor region. I drew a temperature versus entropy diagram (T-s diagram) on my whiteboard to show the difference between the two compression processes.

<figure>
  <img src="{{ '/assets/images/ac-redesign/State%20Properties.jpeg' | relative_url }}" alt="Thermodynamic state calculations" style="width:100%; border-radius:4px;">
  <figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 3. State property calculations and a qualitative temperature versus entropy diagram.</figcaption>
</figure>

Here are all the states in one place, since I use them for the rest of the analysis.

| State | Pressure (bar abs.) | Temperature or Phase | Enthalpy (kJ/kg) | Entropy (kJ/kg·K) | Specific Volume (m³/kg) |
|---|---:|---|---:|---:|---:|
| 1 | 3.73075 | 5°C, saturated vapor | 366.52 | 1.5987 | 0.048235 |
| 2s | 13.023 | 50°C, liquid and vapor mixture | 388.59 | 1.5987 | N/A |
| 2 | 13.023 | Superheated vapor | 395.94 | N/A | N/A |
| 3 | 13.023 | 50°C, saturated liquid | 269.85 | N/A | N/A |
| 4 | 3.73075 | 5°C, liquid and vapor mixture | 269.85 | N/A | N/A |

The compressor inlet entropy is 1.5987 kJ/(kg·K) and its specific volume is 0.048235 m³/kg. The vapor qualities at states 2s and 4 come out to 0.97222 and 0.39585.

## System Performance

With the states done, I could find how much cooling each kilogram of refrigerant provides and how much refrigerant I need to keep 6.50 kW. Those two are tied together through the evaporator energy balance.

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

Compressor power comes from the mass flow rate and the enthalpy change across the compressor. Dividing the cooling capacity by that power gives the COP of the new system.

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

So every kilowatt going into the compressor gives 3.29 kW of cooling. The condenser has to reject both the heat picked up by the evaporator and the work put into the compressor.

$$
\begin{aligned}
\dot{Q}_c&=\dot{Q}_e+\dot{W}_c\\
&=6.50+1.9784\\
&=8.4784\ \mathrm{kW}
\end{aligned}
$$

I also wanted to know if the original compressor could handle the new refrigerant, so I found the volumetric flow rate at its inlet.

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

Now I could compare against the original R-134a system. Every percent change uses the original system as the reference.

$$
\%\Delta X=\frac{X_{yf}-X_{134a}}{X_{134a}}\times100
$$

The biggest changes were in the refrigeration effect and the amount of refrigerant that has to circulate.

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

The new refrigerant needs about 34% more mass flow, but the volumetric flow only goes up about 15%. The gap comes from the specific volume at the compressor inlet.

Volumetric flow rate relates to compressor displacement like this:

$$
\dot{V}_1=\eta_v V_d N
$$

If the compressor speed and volumetric efficiency stay the same, the displacement ratio is just the ratio of the volumetric flows.

$$
\begin{aligned}
\frac{V_{d,yf}}{V_{d,134a}}
&=\frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}}\\[6pt]
&=\frac{11.6758}{10.19}\\[6pt]
&=1.1458
\end{aligned}
$$

So the compressor would need about 14.58% more displacement.

I also compared power, COP and condenser heat rejection to see what the change means for overall energy use.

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

Last, the absolute and percent changes in the operating pressures.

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

## Engineering Discussion

Honestly, the most interesting part of this project, and a little confusing at first, was that keeping the same cooling capacity doesn't mean the system can keep the same components.

The pressure ratio went down with R-1234yf, but the compressor still needs more power. The refrigeration effect is lower, which means more refrigerant has to circulate to get the same amount of cooling.

If this were a real car, the compressor is the first thing I'd look at. With the same speed and volumetric efficiency, it would need about 14.58% more displacement. I'd also check whether the existing expansion valve can handle the higher mass flow, and whether it would need adjusting for the new operating pressures.

The condenser has to reject an extra 0.1884 kW. That's small next to the compressor changes, but its capacity should still get checked.

Overall, the new system does deliver the required 6.50 kW, but it costs more compressor power and a lower COP.

This only covers the specified operating conditions. A real vehicle also has ambient temperature, compressor speed, pressure losses, heat exchanger performance and refrigerant compatibility to deal with, and those would need a closer look before picking replacement parts.
