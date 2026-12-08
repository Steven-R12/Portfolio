---
layout: project
title: "Lightweight Pedestrian Bridge Design"
description: "Structural analysis and mass optimization of a 12 m pedestrian truss bridge."
year: 2026
tags: [Statics, Structural Analysis, Mechanical Design]
image: "/assets/images/pedestrian-bridge/IMG_1225.jpeg"
---

<style>
@import url('https://fonts.googleapis.com/css2?family=Barlow:wght@400;500&display=swap');
.bridge { font-family: "Barlow", "Helvetica Neue", Arial, sans-serif; color: #555; }
.bridge p { text-align: justify; hyphens: auto; line-height: 1.55; }
.bridge h2 { font-weight: 400; font-size: 1.6rem; color: #555; margin: 3rem 0 1rem; }
.bridge h2::before { content: "/"; color: #e00000; margin-right: 0.45rem; }
.bridge table { border-collapse: collapse; width: 100%; font-size: 0.88rem; color: #555; margin: 1.4rem 0 0.3rem; }
.bridge th { font-weight: 400; color: #888; text-align: left; border-bottom: 1px solid #555; padding: 0.3rem 0.6rem; }
.bridge td { border-bottom: 1px solid #e2e2e2; padding: 0.3rem 0.6rem; }
.bridge figcaption { text-align: right !important; font-size: 0.8rem !important; color: #777 !important; }
.bridge .cap { text-align: right; font-size: 0.8rem; color: #777; margin: 0 0 2rem; }
.bridge .feat p { text-align: left; margin: 0 0 1.1rem; }
.bridge .feat .tag { color: #e00000; }
.bridge .feat .t { color: #444; }
</style>

<div class="bridge" markdown="1">

## Executive Summary

For my ENGRD 2020 project at Cornell, I had to design a lightweight pedestrian bridge to cross a narrow gorge in Ithaca. The goal was to use as little material as possible while still carrying a 30 kN pedestrian load.

I started with a Pratt truss made of the same steel square tube everywhere, then kept shrinking the cross sections to see what it did to strength, stiffness and mass. After four iterations, the mass of the two longitudinal trusses dropped from 537.57 kg to 251.63 kg, which is a 53.19% reduction. The final planar model has a minimum factor of safety of 2.227 and a max vertical displacement of 4.054 mm, and that includes the weight of the members themselves.

## Design Objectives and Initial Concepts

| Parameter | Requirement |
|---|---:|
| Bridge span | 12 m |
| Truss height | 2 to 3 m |
| Bridge width | 2 m |
| Total pedestrian load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Supports | Pin and roller |

<p class="cap">Table 1. Design requirements from the assignment</p>

Before picking a geometry, I compared three options: Pratt, Howe and Warren. What I cared about most was how the diagonals would behave. They're the longest members in the truss, so I wanted to keep them out of compression if I could.

$$
P_{cr}=\frac{\pi^2 EI}{(KL)^2}
$$

Euler's buckling equation shows why. The critical load drops with the square of the unsupported length, so long members in compression are the first to go. In a Pratt truss the diagonals mostly see tension under gravity loading. A Howe truss flips that and puts them in compression, and a Warren truss uses fewer members but has a mix of tension and compression diagonals. I went with the Pratt as a starting point, and I'm not claiming it's the lightest possible layout.

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1213.jpeg' | relative_url }}" alt="Initial Pratt, Howe and Warren truss sketches" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 1. Initial truss concepts and reasoning behind selecting the Pratt configuration.</figcaption></figure>

I split the bridge into six equal panels and set the height at 2.5 m, right in the middle of the allowed range. There are two identical longitudinal trusses spaced 2 m apart, and I assumed the deck passes the pedestrian load down to the bottom chord joints.

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1214.jpeg' | relative_url }}" alt="Dimensioned initial bridge side and top views" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 2. Side and top views showing the overall dimensions and support conditions.</figcaption></figure>

From that geometry I worked out the member lengths and the diagonal angle.

$$
\begin{aligned}
L_h&=\frac{12}{6}=2\ \mathrm{m}\\
L_v&=2.5\ \mathrm{m}\\
L_d&=\sqrt{2^2+2.5^2}=3.2016\ \mathrm{m}\\
\theta&=\tan^{-1}\left(\frac{2.5}{2}\right)=51.34^\circ
\end{aligned}
$$

Each truss has 6 top chord members, 6 bottom chord members, 7 verticals and 6 diagonals. Before getting into forces, I made sure the truss was statically determinate by comparing members, joints and reactions.

$$
\begin{aligned}
m&=25,\quad j=14,\quad r=3\\
m+r&=2j\\
25+3&=2(14)
\end{aligned}
$$

It checks out. The triangulated layout with a pin and a roller makes the truss stable in its plane and statically determinate. The design is also rigid, symmetric about the centerline of the bridge, and built from straight members joined by idealized pin joints, which is what the assignment asks for.

## Loading and Support Reactions

The load is spread evenly across the bridge, so each longitudinal truss takes half of it. I did the pedestrian load first and added self weight later, once I'd picked member sizes.

$$
\begin{aligned}
W_{\mathrm{truss}}&=\frac{30}{2}=15\ \mathrm{kN}\\
w&=\frac{15}{12}=1.25\ \mathrm{kN/m}\\
F_{\mathrm{end}}&=w\frac{L_{\mathrm{panel}}}{2}=1.25\ \mathrm{kN}\\
F_{\mathrm{interior}}&=wL_{\mathrm{panel}}=2.50\ \mathrm{kN}
\end{aligned}
$$

The end joints only pick up half a panel of load. Each interior joint gets half from the panel on either side, so it carries a full panel's worth. Everything adds back up to 15 kN per truss.

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1219.jpeg' | relative_url }}" alt="Pedestrian load distribution calculations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 3. Distribution of the pedestrian load between the two longitudinal trusses and their joints.</figcaption></figure>

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1220.jpeg' | relative_url }}" alt="Truss free body diagram" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 4. Free body diagram with equivalent joint loads and support reactions.</figcaption></figure>

Then I used equilibrium to get the support reactions.

$$
\begin{aligned}
\sum F_x&=0 \quad\Rightarrow\quad A_x=0\\
\sum M_A&=12G_y-2.5(2)-2.5(4)-2.5(6)\\
&\quad-2.5(8)-2.5(10)-1.25(12)=0\\
12G_y&=90\\
G_y&=7.50\ \mathrm{kN}\\
\sum F_y&=A_y+G_y-15=0\\
A_y&=7.50\ \mathrm{kN}
\end{aligned}
$$

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1223.jpeg' | relative_url }}" alt="Handwritten equilibrium equations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 5. Support reaction calculations for pedestrian loading alone.</figcaption></figure>

## Internal Member Forces

With the reactions done, I used the method of joints to get the axial force in every member. I assumed every unknown member was in tension, so a negative answer means compression.

$$
\cos\theta=0.6247,\qquad \sin\theta=0.7809
$$

I started at joint A since it only has two unknowns, then worked my way toward the middle of the truss.

$$
\begin{aligned}
\text{Joint A:}\qquad F_{AB}&=0\\
7.5-1.25+F_{AH}&=0\\
F_{AH}&=-6.25\ \mathrm{kN}\\[6pt]
\text{Joint H:}\qquad 6.25-F_{HB}\sin\theta&=0\\
F_{HB}&=8.004\ \mathrm{kN}\\
F_{HI}+F_{HB}\cos\theta&=0\\
F_{HI}&=-5.00\ \mathrm{kN}
\end{aligned}
$$

$$
\begin{aligned}
\text{Joint B:}\qquad F_{BC}-F_{HB}\cos\theta&=0\\
F_{BC}&=5.00\ \mathrm{kN}\\
F_{BI}+6.25-2.50&=0\\
F_{BI}&=-3.75\ \mathrm{kN}\\[6pt]
\text{Joint I:}\qquad 3.75-F_{IC}\sin\theta&=0\\
F_{IC}&=4.802\ \mathrm{kN}\\
5+F_{IJ}+F_{IC}\cos\theta&=0\\
F_{IJ}&=-8.00\ \mathrm{kN}
\end{aligned}
$$

$$
\begin{aligned}
\text{Joint C:}\qquad -5+F_{CD}-F_{IC}\cos\theta&=0\\
F_{CD}&=8.00\ \mathrm{kN}\\
F_{CJ}+3.75-2.50&=0\\
F_{CJ}&=-1.25\ \mathrm{kN}\\[6pt]
\text{Joint J:}\qquad 1.25-F_{JD}\sin\theta&=0\\
F_{JD}&=1.601\ \mathrm{kN}\\
8+F_{JK}+F_{JD}\cos\theta&=0\\
F_{JK}&=-9.00\ \mathrm{kN}\\[6pt]
\text{Joint D:}\qquad F_{DK}+2(1.25)-2.50&=0\\
F_{DK}&=0
\end{aligned}
$$

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1224.jpeg' | relative_url }}" alt="Method of joints handwritten calculations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 6. Method of joints calculations from the left support toward the center.</figcaption></figure>

The truss and the loading are symmetric, so the other half just mirrors these results.

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1225.jpeg' | relative_url }}" alt="Complete axial member force diagram" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 7. Complete preliminary member force diagram. Red indicates tension, purple indicates compression and dashed members have zero axial force.</figcaption></figure>

| Members | Axial force (kN) | Behavior |
|---|---:|---|
| AB, FG | 0 | Zero force |
| BC, EF | 5.000 | Tension |
| CD, DE | 8.000 | Tension |
| HI, MN | -5.000 | Compression |
| IJ, LM | -8.000 | Compression |
| JK, KL | -9.000 | Compression |
| AH, GN | -6.250 | Compression |
| BI, FM | -3.750 | Compression |
| CJ, EL | -1.250 | Compression |
| DK | 0 | Zero force |
| HB, FN | 8.004 | Tension |
| IC, EM | 4.802 | Tension |
| JD, DL | 1.601 | Tension |

<p class="cap">Table 2. Member forces under the pedestrian load only</p>

I liked seeing that all six diagonals ended up in tension, since that was the whole reason I picked the Pratt. The biggest compressive force was 9 kN, in the two center top chord members. A few members carry no load at all, but I kept them in to hold the triangulation and leave room for extra loading.

## Material Selection and Structural Analysis

I went with ASTM A500 Grade C structural steel to start. Aluminum is lighter, but steel is a lot stiffer, which helps with both buckling and deflection. I used square hollow tubes instead of solid bars because the material sits farther from the center of the cross section. That gives a much better second moment of area for the same amount of material.

| Steel property | Value used |
|---|---:|
| Elastic modulus | 200 GPa |
| Yield strength | 345 MPa |
| Density | 7850 kg/m³ |

<p class="cap">Table 3. Steel properties used in the analysis</p>

For the first iteration, every member was a 50 mm by 50 mm tube with a 3 mm wall. Treating the corners as sharp, the section properties are

$$
\begin{aligned}
A&=b^2-(b-2t)^2\\
&=50^2-44^2=564\ \mathrm{mm^2}\\[6pt]
I&=\frac{b^4-(b-2t)^4}{12}\\
&=\frac{50^4-44^4}{12}=208492\ \mathrm{mm^4}
\end{aligned}
$$

Using the largest axial force from the member analysis, I got the max normal stress and the factor of safety against yielding.

$$
\begin{aligned}
|\sigma_{\max}|&=\frac{9000}{564}=15.96\ \mathrm{MPa}\\
FS_y&=\frac{345}{15.96}=21.62
\end{aligned}
$$

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1226.jpeg' | relative_url }}" alt="Material properties and stress calculations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 8. Initial square hollow section, material properties and normal stress calculations.</figcaption></figure>

Yielding isn't the only way a member can fail, though. The top chord and most of the verticals are in compression, so I also checked Euler buckling. I used an effective length factor of 1 and assumed each joint keeps the member from moving sideways.

$$
\begin{aligned}
P_{cr,h}&=\frac{\pi^2(200000)(208492)}{2000^2}=102.89\ \mathrm{kN}\\
FS_{b,h}&=\frac{102.89}{9}=11.43\\[6pt]
P_{cr,v}&=\frac{\pi^2(200000)(208492)}{2500^2}=65.85\ \mathrm{kN}\\
FS_{b,v}&=\frac{65.85}{6.25}=10.54
\end{aligned}
$$

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1227.jpeg' | relative_url }}" alt="Euler buckling calculations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 9. Buckling checks for the horizontal and vertical compression members.</figcaption></figure>

The top chord has the highest compressive force, but the verticals actually set the lowest safety factor because they're longer. Either way, it was pretty obvious the starting sections were way bigger than this load needed.

## Vertical Deflection

To find the deflection at the center of the bridge, I used the unit load method. I took off the real loads and put a 1 kN virtual load pointing down at joint D. By symmetry, each support picks up 0.5 kN.

$$
\begin{aligned}
12G_y'-1(6)&=0\\
G_y'&=0.5\ \mathrm{kN}\\
A_y'+G_y'-1&=0\\
A_y'&=0.5\ \mathrm{kN}
\end{aligned}
$$

Then I ran the method of joints again with the virtual load. Dividing each virtual member force by the 1 kN load gives the dimensionless coefficients for the virtual work sum.

$$
\begin{aligned}
n_{AB}&=0,\qquad n_{AH}=-0.5\\
n_{HB}&=\frac{0.5}{\sin\theta}=0.6403\\
n_{HI}&=-n_{HB}\cos\theta=-0.4
\end{aligned}
$$

$$
\delta_D=\sum_{i=1}^{25}\frac{N_i n_i L_i}{E_i A_i}
$$

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1228.jpeg' | relative_url }}" alt="Virtual load and deflection analysis" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 10. Virtual member forces and midspan deflection calculations.</figcaption></figure>

| Members | Actual force N (kN) | Virtual coefficient n | Length (m) | Combined NnL (kN·m) |
|---|---:|---:|---:|---:|
| AB, FG | 0 | 0 | 2 | 0 |
| BC, EF | 5 | 0.4 | 2 | 8.000 |
| CD, DE | 8 | 0.8 | 2 | 25.600 |
| HI, MN | -5 | -0.4 | 2 | 8.000 |
| IJ, LM | -8 | -0.8 | 2 | 25.600 |
| JK, KL | -9 | -1.2 | 2 | 43.200 |
| AH, GN | -6.25 | -0.5 | 2.5 | 15.625 |
| BI, FM | -3.75 | -0.5 | 2.5 | 9.375 |
| CJ, EL | -1.25 | -0.5 | 2.5 | 3.125 |
| DK | 0 | 0 | 2.5 | 0 |
| HB, FN | 8.004 | 0.6403 | 3.2016 | 32.816 |
| IC, EM | 4.802 | 0.6403 | 3.2016 | 19.690 |
| JD, DL | 1.601 | 0.6403 | 3.2016 | 6.563 |
| Total | | | | 197.594 |

<p class="cap">Table 4. Unit-load sums for the first design</p>

As an example, the two center top chord members together contribute

$$
2(-9)(-1.2)(2)=43.2\ \mathrm{kN\cdot m}
$$

Every member has the same modulus and area in the first design, so E and A come out of the sum.

$$
\begin{aligned}
\delta_D&=\frac{197.594\times10^3}{(200\times10^9)(564\times10^{-6})}\\
&=1.752\ \mathrm{mm}\quad\text{downward}
\end{aligned}
$$

This 1.752 mm is the midspan deflection under the pedestrian load only, which is what the unit-load sum above gives. The 2.063 mm in the iteration tables later is for the same bridge with member self weight added, so it's a little larger. Either way it's far below the 25 mm limit. Between the safety factors and this deflection, the first bridge was clearly stronger and stiffer than it needed to be for pedestrian loading. So the next question was how much material I could take out and still meet both requirements.

## Design Iterations and Mass Optimization

First I added up the length of every member in one truss and used it to get the mass of the original design.

$$
\begin{aligned}
L_{\mathrm{total}}&=12(2)+7(2.5)+6(3.2016)\\
&\approx60.7096\ \mathrm{m}\\
m_{\mathrm{initial}}&=2\rho AL_{\mathrm{total}}\\
&=2(7850)(564\times10^{-6})(60.7096)\\
&\approx537.57\ \mathrm{kg}
\end{aligned}
$$

I kept the same truss layout and just tried smaller square tubes. For every iteration I included the weight of the truss members by putting half of each member's weight on each of its end joints.

$$
W_i=\rho A_i L_i g
$$

For example, in the second iteration I dropped every member to a 40 mm by 40 mm tube with a 2 mm wall.

$$
\begin{aligned}
A&=40^2-36^2=304\ \mathrm{mm^2}\\
I&=\frac{40^4-36^4}{12}=73365.33\ \mathrm{mm^4}\\
m&=2(7850)(304\times10^{-6})(60.7096)\\
&=289.75\ \mathrm{kg}\\
A_y=G_y&=\frac{15+289.75(9.81)/(2\times1000)}{2}\\
&=8.211\ \mathrm{kN}
\end{aligned}
$$

The weight that lands on joint A from the members next to it is

$$
W_A=\frac{7850(304\times10^{-6})(9.81)(2+2.5)}{2\times1000}=0.05267\ \mathrm{kN}
$$

Vertical equilibrium at that joint then gives

$$
\begin{aligned}
F_{AH}&=-(8.2106-1.25-0.05267)\\
&=-6.908\ \mathrm{kN}\\
P_{cr}&=\frac{\pi^2(200000)(73365.33)}{2500^2}\\
&=23.17\ \mathrm{kN}\\
FS_b&=\frac{23.17}{6.908}=3.354
\end{aligned}
$$

The max displacement for this design is 3.561 mm, and the midspan deck displacement is 3.558 mm.

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1232.jpeg' | relative_url }}" alt="Initial mass and representative design iteration calculations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 11. Initial mass calculation and representative 40 × 40 × 2 mm design iteration. The support reaction equation is written with its full unit conversion above.</figcaption></figure>

I repeated the same steps for 35 × 35 × 2 and then 30 × 30 × 2, adding the member self weight each time. The critical member in every case is AH, which carries the biggest compressive force among the buckling-sensitive members. Here's that check for all three reduced designs.

| Iteration | Section (mm) | Area (mm²) | I (mm⁴) | Reaction A_y (kN) | F_AH (kN) | P_cr (kN) | Buckling FS |
|---|---|---:|---:|---:|---:|---:|---:|
| 2 | 40 × 40 × 2 | 304 | 73365.33 | 8.2106 | -6.908 | 23.17 | 3.354 |
| 3 | 35 × 35 × 2 | 264 | 48092 | 8.1171 | -6.821 | 15.189 | 2.227 |
| 4 | 30 × 30 × 2 | 224 | 29418.67 | 8.0236 | -6.735 | 9.291 | 1.380 |

<p class="cap">Table 5. Buckling check on member AH, iterations 2 to 4</p>

| Iteration | Square tube dimensions (mm) | Mass (kg) | Minimum FS | Maximum deflection (mm) |
|---|---|---:|---:|---:|
| 1 | 50 × 50 × 3 | 537.57 | 8.814 | 2.063 |
| 2 | 40 × 40 × 2 | 289.75 | 3.354 | 3.561 |
| 3 | 35 × 35 × 2 | 251.63 | 2.227 | 4.054 |
| 4 | 30 × 30 × 2 | 213.50 | 1.380 | 4.722 |

<p class="cap">Table 6. Mass, safety factor and deflection for each iteration</p>

All four include the self weight of the longitudinal trusses. Iteration 4 is the one that taught me the most. Its deflection is still well under the limit at 4.722 mm, but the buckling safety factor falls to 1.380, which is below the required 2. That means 30 × 30 × 2 is too small for the compression members. Iteration 3 is the smallest of the uniform sections I tried that still clears the limit, so that's the one I went with.

## Final Bridge Design and Verification

My final design is iteration 3, a 35 × 35 × 2 mm square tube for every member. The span, height, width and panel spacing are the same as the initial design, so the dimensioned drawings in Figure 2 still apply. The deck and transverse framing are only conceptual and aren't sized in this analysis.

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1238.jpg' | relative_url }}" alt="Final design side and top views with dimensions" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 12. Final design. The dimensions are the same as Figure 2, and every member is a 35 × 35 × 2 mm square tube.</figcaption></figure>

The section properties are

$$
\begin{aligned}
A&=35^2-31^2=264\ \mathrm{mm^2}\\
I&=\frac{35^4-31^4}{12}=48092\ \mathrm{mm^4}
\end{aligned}
$$

Same as before, I got the mass from the total member length, then compared it to the original.

$$
\begin{aligned}
m_{\mathrm{final}}&=2\rho AL_{\mathrm{total}}\\
&=2(7850)(264\times10^{-6})(60.7096)\\
&=251.63\ \mathrm{kg}\\[8pt]
\%\ \mathrm{reduction}&=\frac{537.57-251.63}{537.57}(100)\\
&=53.19\%
\end{aligned}
$$

Adding the member weight to the pedestrian load gives the updated reactions.

$$
\begin{aligned}
W_{\mathrm{truss}}&=15+\frac{251.63(9.81)}{2(1000)}=16.2342\ \mathrm{kN}\\
A_y=G_y&=8.1171\ \mathrm{kN}
\end{aligned}
$$

Every member is the same size, so the compression members with the biggest force and the longest length are the ones most likely to buckle. To see which one governs, I used the pedestrian-only forces from the member force table and checked each compression member. The 2 m chord members have a critical load of 23.73 kN, and the 2.5 m verticals have 15.189 kN.

| Members | Length (m) | Force (kN) | P_cr (kN) | Buckling FS |
|---|---:|---:|---:|---:|
| AH, GN | 2.5 | -6.25 | 15.189 | 2.43 |
| BI, FM | 2.5 | -3.75 | 15.189 | 4.05 |
| CJ, EL | 2.5 | -1.25 | 15.189 | 12.15 |
| HI, MN | 2 | -5.00 | 23.73 | 4.75 |
| IJ, LM | 2 | -8.00 | 23.73 | 2.97 |
| JK, KL | 2 | -9.00 | 23.73 | 2.64 |

<p class="cap">Table 7. Buckling check on each compression member, pedestrian load only</p>

AH and GN have the lowest safety factor. The center top chord members (JK and KL) carry the biggest force, but they're shorter, so they come in second. Self weight adds roughly 8% to the chord forces and 9% to AH, with a larger percentage increase in the lightly loaded verticals, so the safety factors of the heavily loaded members drop by a similar amount. That's why AH ends up at 2.227 below. Yielding is never close. Even the 9 kN in JK is only about 34 MPa on a 264 mm² section, compared to the 345 MPa yield strength.

The weight that lands on joint A and the resulting force in AH, now including self weight, are

$$
\begin{aligned}
W_A&=\frac{7850(264\times10^{-6})(9.81)(2+2.5)}{2\times1000}=0.04575\ \mathrm{kN}\\
F_{AH}&=-(8.1171-1.25-0.04575)\\
&=-6.821\ \mathrm{kN}
\end{aligned}
$$

Using the effective length of one panel, the Euler buckling check is

$$
\begin{aligned}
P_{cr}&=\frac{\pi^2(200000)(48092)}{2500^2}\\
&=15.189\ \mathrm{kN}\\
FS_{\min}&=\frac{15.189}{6.821}=2.227>2
\end{aligned}
$$

That clears the required factor of safety of 2. The largest vertical displacement of the truss is 4.054 mm, far below the 25 mm limit.

The assignment asks for self weight in the final verification, so I checked every compression member, not just AH. The process is the same as the pedestrian case: each member's weight is split half and half onto its two end joints, and the method of joints is rerun with those small joint loads. I show joints A and H below as a representative, and the remaining joints follow the same steps working toward the center.

$$
\begin{aligned}
w'&=\rho A g=7850(264\times10^{-6})(9.81)=0.02033\ \mathrm{kN/m}\\
W_A&=0.0457\ \mathrm{kN}\\
W_H&=\frac{0.02033(2.5+2+3.2016)}{2}=0.0783\ \mathrm{kN}\\
R_{sw}&=\frac{1}{2}\left(\frac{251.63(9.81)}{2(1000)}\right)=0.6171\ \mathrm{kN}
\end{aligned}
$$

$$
\begin{aligned}
\text{Joint A:}\qquad F_{AH,sw}&=-(0.6171-0.0457)=-0.5714\ \mathrm{kN}\\[6pt]
\text{Joint H:}\qquad F_{HB,sw}&=\frac{0.5714-0.0783}{\sin\theta}=0.6315\ \mathrm{kN}\\
F_{HI,sw}&=-F_{HB,sw}\cos\theta=-0.3945\ \mathrm{kN}
\end{aligned}
$$

Adding these self-weight forces to the pedestrian forces gives the final compression forces and buckling factors of safety for every member.

| Members | Length (m) | Pedestrian (kN) | Self weight (kN) | Total (kN) | P_cr (kN) | Buckling FS |
|---|---:|---:|---:|---:|---:|---:|
| AH, GN | 2.5 | -6.250 | -0.571 | -6.821 | 15.189 | 2.227 |
| BI, FM | 2.5 | -3.750 | -0.394 | -4.145 | 15.189 | 3.665 |
| CJ, EL | 2.5 | -1.250 | -0.197 | -1.447 | 15.189 | 10.50 |
| HI, MN | 2 | -5.000 | -0.394 | -5.394 | 23.732 | 4.399 |
| IJ, LM | 2 | -8.000 | -0.631 | -8.631 | 23.732 | 2.750 |
| JK, KL | 2 | -9.000 | -0.710 | -9.710 | 23.732 | 2.444 |

<p class="cap">Table 8. Compression forces and buckling factors of safety with self weight</p>

With self weight included, AH and GN still govern at 2.227, and every other compression member clears 2.0. Yielding is nowhere near governing: the largest compression is 9.710 kN in JK, which is 36.8 MPa, so the yield factor of safety is 345/36.8 = 9.38.

| Parameter | Initial design | Final design |
|---|---:|---:|
| Span (m) | 12 | 12 |
| Height (m) | 2.5 | 2.5 |
| Width (m) | 2 | 2 |
| Total pedestrian load (kN) | 30 | 30 |
| Longitudinal truss mass (kg) | 537.57 | 251.63 |
| Minimum safety factor | 8.814 | 2.227 |
| Maximum vertical deflection (mm) | 2.063 | 4.054 |
| Mass reduction | 0% | 53.19% |

<p class="cap">Table 9. Initial and final design compared</p>

Both designs include the self weight of the longitudinal trusses. The final design meets the minimum safety factor of 2 and stays well under the 25 mm displacement limit.

## Engineering Recommendations

<div class="feat">
<p><span class="tag">/a</span> <span class="t">Baseline section</span><br>[ 35 × 35 × 2 mm square tube throughout. It's the lightest uniform section I tried that meets the factor of safety and deflection requirements. ]</p>
<p><span class="tag">/b</span> <span class="t">Different sections for different members</span><br>[ The tension members don't have a buckling problem, so they could probably be smaller, while the compression members like AH and GN could stay at 35 × 35 × 2. That would likely save more weight. ]</p>
<p><span class="tag">/c</span> <span class="t">Joints, deck and bracing</span><br>[ This analysis treats the joints as ideal pins and leaves out the deck, connections and transverse bracing, so their mass and strength would need to be added. ]</p>
<p><span class="tag">/d</span> <span class="t">3D model</span><br>[ It would show how the two trusses work together through the deck and bracing, and it would let me check out-of-plane stability. ]</p>
</div>

## Reflection

What stuck with me most was how much material came off the original design before it hit any of the limits. With safety factors that high, the first bridge looked great, but for a weight-optimization problem it was really just overbuilt. As I shrank the members, buckling ended up being the limit, not yielding or deflection.

Dropping from 50 × 50 × 3 to 35 × 35 × 2 took about 286 kg off the combined weight of the longitudinal trusses while still meeting the safety factor and deflection limits in the planar model. It's the lightest of the uniform designs I tried, but I haven't proven it's the true minimum. In the future, using different member sizes throughout the truss would probably reduce the mass by a lot. Right now every member is sized for the worst-case compression member (AH), even though most of the tension members and low-force members are carrying a small fraction of that load.

This analysis assumes ideal pin joints, sharp-cornered tubes and sideways restraint at every panel joint. It also leaves out the mass of the deck, connections and transverse bracing. Local buckling, bending in the members, vibration and out-of-plane stability would all need a closer look before anyone built this.

Material reference: [Steel Tube Institute — ASTM A500 structural tubing](https://steeltubeinstitute.org/resources/astm-a500/).

</div>
