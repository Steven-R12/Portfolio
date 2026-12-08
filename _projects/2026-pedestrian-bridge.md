---
layout: project
title: "Lightweight Pedestrian Bridge Design"
description: "Structural analysis and mass optimization of a 12 m pedestrian truss bridge."
year: 2026
tags: [Statics, Structural Analysis, Mechanical Design]
image: "/assets/images/pedestrian-bridge/IMG_1225.jpeg"
---

<style>
table { display: block; max-width: 100%; overflow-x: auto; border-collapse: collapse; font-size: 0.9rem; margin: 1.2rem 0 0.4rem; }
th, td { padding: 0.3rem 0.7rem; border-bottom: 1px solid rgba(128,128,128,0.35); white-space: nowrap; }
th { text-align: left; font-weight: 500; border-bottom-color: currentColor; }
.cap { text-align: center; font-size: 0.85rem; color: #777; margin: 0 0 1.8rem; }
</style>

For ENGRD 2020 I designed a 12 m pedestrian truss bridge for a narrow gorge in Ithaca. It had to carry a 30 kN pedestrian load with a factor of safety of at least 2 and less than 25 mm of deflection, using as little material as possible.

I started with a Pratt truss and the same steel tube on every member, then kept shrinking the tube until buckling failed and backed up one step. The two trusses dropped from 537.57 kg to 251.63 kg, a 53.19% reduction. The final model has a minimum factor of safety of 2.227 and a maximum deflection of 4.054 mm, both including the weight of the members.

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

## Concept

I compared Pratt, Howe and Warren trusses. The diagonals were my main concern since they're the longest members, and long members in compression buckle first because the critical load drops with the square of the length.

$$
P_{cr}=\frac{\pi^2 EI}{(KL)^2}
$$

Under gravity loading a Pratt truss puts the diagonals in tension, a Howe truss puts them in compression, and a Warren truss uses fewer members but mixes the two. I went with the Pratt. I haven't shown it's the lightest layout.

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1213.jpeg' | relative_url }}" alt="Initial Pratt, Howe and Warren truss sketches" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 1. Pratt, Howe and Warren sketches. I chose the Pratt.</figcaption></figure>

<!-- SKETCH IDEA: a labeled Pratt truss (joints A to N, members, supports) here would help the reader follow the joint letters in the calculations below, unless Figure 7 already does this. -->

The truss has six equal panels and is 2.5 m tall, the middle of the allowed range. Two identical trusses sit 2 m apart.

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1214.jpeg' | relative_url }}" alt="Dimensioned initial bridge side and top views" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 2. Side and top views with dimensions and supports.</figcaption></figure>

$$
\begin{aligned}
L_h&=\frac{12}{6}=2\ \mathrm{m}\\
L_v&=2.5\ \mathrm{m}\\
L_d&=\sqrt{2^2+2.5^2}=3.2016\ \mathrm{m}\\
\theta&=\tan^{-1}\left(\frac{2.5}{2}\right)=51.34^\circ
\end{aligned}
$$

Each truss has 6 top chord members, 6 bottom chord members, 7 verticals and 6 diagonals. The count shows it's statically determinate, and with the pin and roller it's stable in its plane. The design is also rigid and symmetric about the centerline, with straight members and ideal pin joints, as the assignment requires.

$$
\begin{aligned}
m&=25,\quad j=14,\quad r=3\\
m+r&=2j\\
25+3&=2(14)
\end{aligned}
$$

These are the assumptions I made. Everything else on this page is calculated.

- The deck passes the pedestrian load to the bottom chord joints, split evenly between the two trusses.
- Joints are ideal pins, and tubes have sharp corners.
- For buckling I used an effective length factor of 1 and assumed every panel joint keeps the member from moving sideways.
- Half of each member's weight goes to each of its end joints.
- The deck, transverse framing, bracing and connections are conceptual only. I didn't size them or include them in the mass.

## Loads and member forces

Each truss carries half the load. The end joints pick up half a panel and each interior joint picks up a full panel, which adds back up to 15 kN. I did the pedestrian load first and added self weight once I'd picked member sizes.

$$
\begin{aligned}
W_{\mathrm{truss}}&=\frac{30}{2}=15\ \mathrm{kN}\\
w&=\frac{15}{12}=1.25\ \mathrm{kN/m}\\
F_{\mathrm{end}}&=w\frac{L_{\mathrm{panel}}}{2}=1.25\ \mathrm{kN}\\
F_{\mathrm{interior}}&=wL_{\mathrm{panel}}=2.50\ \mathrm{kN}
\end{aligned}
$$

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1219.jpeg' | relative_url }}" alt="Pedestrian load distribution calculations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 3. Splitting the 30 kN between the two trusses and their joints.</figcaption></figure>

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1220.jpeg' | relative_url }}" alt="Truss free body diagram" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 4. Free body diagram with joint loads and reactions.</figcaption></figure>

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

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1223.jpeg' | relative_url }}" alt="Handwritten equilibrium equations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 5. Support reactions, pedestrian load only.</figcaption></figure>

I used the method of joints, starting at joint A (only two unknowns) and working toward the middle. I assumed every unknown was in tension, so a negative answer means compression.

$$
\cos\theta=0.6247,\qquad \sin\theta=0.7809
$$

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

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1224.jpeg' | relative_url }}" alt="Method of joints handwritten calculations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 6. Method of joints from the left support toward the center.</figcaption></figure>

<!-- SKETCH IDEA: a free body diagram of one joint (H, for example) with the sign convention would make the joint equations easier to read. -->

Symmetry gives the other half.

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1225.jpeg' | relative_url }}" alt="Complete axial member force diagram" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 7. Member forces. Red is tension, purple is compression, dashed is zero force.</figcaption></figure>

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

<p class="cap">Table 2. Member forces, pedestrian load only</p>

All six diagonals ended up in tension, which is why I picked the Pratt. The largest compression is 9 kN in the two center top chord members. Some members carry no load here, but I kept them for the triangulation and to leave room for extra loading.

## Sizing and deflection

I used ASTM A500 Grade C steel with E = 200 GPa, yield strength 345 MPa and density 7850 kg/m³. Aluminum is lighter, but steel is a lot stiffer, which helps with both buckling and deflection. I used square hollow tubes because the material sits farther from the center of the section, which gives a much better second moment of area for the same material.

The first iteration used a 50 mm by 50 mm tube with a 3 mm wall.

$$
\begin{aligned}
A&=b^2-(b-2t)^2\\
&=50^2-44^2=564\ \mathrm{mm^2}\\[6pt]
I&=\frac{b^4-(b-2t)^4}{12}\\
&=\frac{50^4-44^4}{12}=208492\ \mathrm{mm^4}
\end{aligned}
$$

$$
\begin{aligned}
|\sigma_{\max}|&=\frac{9000}{564}=15.96\ \mathrm{MPa}\\
FS_y&=\frac{345}{15.96}=21.62
\end{aligned}
$$

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1226.jpeg' | relative_url }}" alt="Material properties and stress calculations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 8. 50 × 50 × 3 mm section, material properties and stress.</figcaption></figure>

Yielding isn't the only way to fail, and the top chord and most verticals are in compression, so I checked Euler buckling too.

$$
\begin{aligned}
P_{cr,h}&=\frac{\pi^2(200000)(208492)}{2000^2}=102.89\ \mathrm{kN}\\
FS_{b,h}&=\frac{102.89}{9}=11.43\\[6pt]
P_{cr,v}&=\frac{\pi^2(200000)(208492)}{2500^2}=65.85\ \mathrm{kN}\\
FS_{b,v}&=\frac{65.85}{6.25}=10.54
\end{aligned}
$$

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1227.jpeg' | relative_url }}" alt="Euler buckling calculations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 9. Buckling checks for the chords and verticals.</figcaption></figure>

The top chord carries more force, but the verticals have the lower buckling factor because they're longer. Either way, the starting sections were far bigger than this load needs.

For the midspan deflection I used the unit-load method. I removed the real loads and put a 1 kN virtual load down at joint D, which puts 0.5 kN on each support.

$$
\begin{aligned}
12G_y'-1(6)&=0\\
G_y'&=0.5\ \mathrm{kN}\\
A_y'+G_y'-1&=0\\
A_y'&=0.5\ \mathrm{kN}
\end{aligned}
$$

Rerunning the method of joints with that load gives the virtual coefficients n (virtual force divided by 1 kN).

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

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1228.jpeg' | relative_url }}" alt="Virtual load and deflection analysis" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 10. Virtual member forces and the midspan deflection calculation.</figcaption></figure>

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

<p class="cap">Table 3. Unit-load sum for the first design</p>

As an example, the two center top chord members together contribute

$$
2(-9)(-1.2)(2)=43.2\ \mathrm{kN\cdot m}
$$

E and A are the same for every member, so they come out of the sum.

$$
\begin{aligned}
\delta_D&=\frac{197.594\times10^3}{(200\times10^9)(564\times10^{-6})}\\
&=1.752\ \mathrm{mm}\quad\text{downward}
\end{aligned}
$$

This 1.752 mm is for the pedestrian load only. The 2.063 mm in the iteration table below includes member self weight. Both are far below 25 mm, and with the safety factors above it was clear the first bridge was much stronger and stiffer than it needed to be.

## Design iterations

That left the real question: how much material could I take out? I kept the same layout and used one tube size on every member in each iteration. With one size, the member with the largest force and longest length (AH) is the one most likely to buckle, so it's the one I checked each time. I started from the mass of the original design.

$$
\begin{aligned}
L_{\mathrm{total}}&=12(2)+7(2.5)+6(3.2016)\\
&\approx60.7096\ \mathrm{m}\\
m_{\mathrm{initial}}&=2\rho AL_{\mathrm{total}}\\
&=2(7850)(564\times10^{-6})(60.7096)\\
&\approx537.57\ \mathrm{kg}
\end{aligned}
$$

Every iteration includes member self weight, with half of each member's weight on each end joint.

$$
W_i=\rho A_i L_i g
$$

Iteration 2 was a 40 mm by 40 mm tube with a 2 mm wall.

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

The weight that lands on joint A from its neighboring members is

$$
W_A=\frac{7850(304\times10^{-6})(9.81)(2+2.5)}{2\times1000}=0.05267\ \mathrm{kN}
$$

and vertical equilibrium at that joint gives

$$
\begin{aligned}
F_{AH}&=-(8.2106-1.25-0.05267)\\
&=-6.908\ \mathrm{kN}\\
P_{cr}&=\frac{\pi^2(200000)(73365.33)}{2500^2}\\
&=23.17\ \mathrm{kN}\\
FS_b&=\frac{23.17}{6.908}=3.354
\end{aligned}
$$

The maximum displacement for this design is 3.561 mm, and the midspan deck displacement is 3.558 mm.

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1232.jpeg' | relative_url }}" alt="Initial mass and representative design iteration calculations" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 11. Initial mass and the 40 × 40 × 2 mm iteration.</figcaption></figure>

I repeated the same steps for 35 × 35 × 2 and 30 × 30 × 2.

| Iteration | Square tube dimensions (mm) | Mass (kg) | Minimum FS | Maximum deflection (mm) |
|---|---|---:|---:|---:|
| 1 | 50 × 50 × 3 | 537.57 | 8.814 | 2.063 |
| 2 | 40 × 40 × 2 | 289.75 | 3.354 | 3.561 |
| 3 | 35 × 35 × 2 | 251.63 | 2.227 | 4.054 |
| 4 | 30 × 30 × 2 | 213.50 | 1.380 | 4.722 |

<p class="cap">Table 4. Mass, minimum factor of safety and deflection for each iteration, self weight included</p>

| Iteration | Section (mm) | Area (mm²) | I (mm⁴) | Reaction A_y (kN) | F_AH (kN) | P_cr (kN) | Buckling FS |
|---|---|---:|---:|---:|---:|---:|---:|
| 2 | 40 × 40 × 2 | 304 | 73365.33 | 8.2106 | -6.908 | 23.17 | 3.354 |
| 3 | 35 × 35 × 2 | 264 | 48092 | 8.1171 | -6.821 | 15.189 | 2.227 |
| 4 | 30 × 30 × 2 | 224 | 29418.67 | 8.0236 | -6.735 | 9.291 | 1.380 |

<p class="cap">Table 5. Buckling check on member AH for iterations 2 to 4</p>

Iteration 4 was the one that didn't work. Its deflection is still fine at 4.722 mm, but the buckling factor of safety in AH drops to 1.380, below the required 2. So 30 × 30 × 2 is too small for the compression members, and 35 × 35 × 2 is the smallest uniform size I tried that clears the limit. That's the one I went with.

## Final design

The final design is iteration 3, a 35 × 35 × 2 mm tube on every member. Span, height, width and panel spacing are the same as in Figure 2.

<figure><img src="{{ '/assets/images/pedestrian-bridge/IMG_1238.jpg' | relative_url }}" alt="Final design side and top views with dimensions" style="width:100%; border-radius:4px;"><figcaption style="text-align:center; font-size:0.85rem; color:#777;">Figure 12. Final design: 35 × 35 × 2 mm tube on every member, same dimensions as Figure 2.</figcaption></figure>

$$
\begin{aligned}
A&=35^2-31^2=264\ \mathrm{mm^2}\\
I&=\frac{35^4-31^4}{12}=48092\ \mathrm{mm^4}
\end{aligned}
$$

$$
\begin{aligned}
m_{\mathrm{final}}&=2\rho AL_{\mathrm{total}}\\
&=2(7850)(264\times10^{-6})(60.7096)\\
&=251.63\ \mathrm{kg}\\[8pt]
\%\ \mathrm{reduction}&=\frac{537.57-251.63}{537.57}(100)\\
&=53.19\%
\end{aligned}
$$

Adding the member weight to the pedestrian load updates the reactions.

$$
\begin{aligned}
W_{\mathrm{truss}}&=15+\frac{251.63(9.81)}{2(1000)}=16.2342\ \mathrm{kN}\\
A_y=G_y&=8.1171\ \mathrm{kN}
\end{aligned}
$$

With the same tube everywhere, I checked every compression member to see which one governs. The 2 m chord members have P_cr = 23.73 kN and the 2.5 m verticals have 15.189 kN. AH and GN have the lowest factor of safety. JK and KL carry the most force but are shorter, so they come second. For AH with self weight:

$$
\begin{aligned}
W_A&=\frac{7850(264\times10^{-6})(9.81)(2+2.5)}{2\times1000}=0.04575\ \mathrm{kN}\\
F_{AH}&=-(8.1171-1.25-0.04575)\\
&=-6.821\ \mathrm{kN}
\end{aligned}
$$

$$
\begin{aligned}
P_{cr}&=\frac{\pi^2(200000)(48092)}{2500^2}\\
&=15.189\ \mathrm{kN}\\
FS_{\min}&=\frac{15.189}{6.821}=2.227>2
\end{aligned}
$$

That clears the required factor of safety, and the largest vertical displacement is 4.054 mm, far below the 25 mm limit.

The assignment asks for self weight in the final verification, so I did the other members too. It's the same process as the pedestrian case: split each member's weight onto its end joints and rerun the method of joints. Joints A and H are shown below, and the rest follow the same steps toward the center.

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

| Members | Length (m) | Pedestrian (kN) | Self weight (kN) | Total (kN) | P_cr (kN) | FS, pedestrian only | FS, with self weight |
|---|---:|---:|---:|---:|---:|---:|---:|
| AH, GN | 2.5 | -6.250 | -0.571 | -6.821 | 15.189 | 2.43 | 2.227 |
| BI, FM | 2.5 | -3.750 | -0.394 | -4.145 | 15.189 | 4.05 | 3.665 |
| CJ, EL | 2.5 | -1.250 | -0.197 | -1.447 | 15.189 | 12.15 | 10.50 |
| HI, MN | 2 | -5.000 | -0.394 | -5.394 | 23.732 | 4.75 | 4.399 |
| IJ, LM | 2 | -8.000 | -0.631 | -8.631 | 23.732 | 2.97 | 2.750 |
| JK, KL | 2 | -9.000 | -0.710 | -9.710 | 23.732 | 2.64 | 2.444 |

<p class="cap">Table 6. Buckling check on the compression members, final design</p>

Self weight adds roughly 8% to the chord forces and 9% to AH, and a larger percentage in the lightly loaded verticals. AH and GN still govern at 2.227 and every other compression member clears 2.0. Yielding is nowhere close: the largest compression is 9.710 kN in JK, which is 36.8 MPa, so the yield factor of safety is 345/36.8 = 9.38.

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

<p class="cap">Table 7. Initial and final design, both including self weight</p>

<!-- SKETCH IDEA: a small plot of mass vs. minimum factor of safety for the four iterations (data from Table 4) would show how quickly the margin runs out. Another option is the four tube cross sections drawn to scale, labeled with their factor of safety. -->

## What I'd change

I was surprised by how much material came off before any limit showed up. With safety factors that high the first bridge looked great, but for a weight problem it was just overbuilt, and buckling turned out to be the limit, not yielding or deflection. Going from 50 × 50 × 3 to 35 × 35 × 2 took about 286 kg off the two trusses.

It's the lightest uniform design I tried, but I haven't proven it's the true minimum. Every member is sized for AH, the worst compression member, while the tension members and low-force members carry a small fraction of that load. Using different member sizes through the truss would probably reduce the mass by a lot.

If I kept going, I'd:

- Size tension members and compression members separately, keeping 35 × 35 × 2 for AH and GN.
- Design the joints, deck and bracing, and add their mass.
- Build a 3D model to see how the two trusses work together and check out-of-plane stability.
- Look at local buckling, bending in the members and vibration, none of which I checked here.

<!-- SKETCH IDEA: a rough sketch of how the deck and transverse bracing would tie the two trusses together, labeled conceptual, would show the part of the bridge this analysis leaves out. -->

Material reference: [Steel Tube Institute, ASTM A500 structural tubing](https://steeltubeinstitute.org/resources/astm-a500/).
