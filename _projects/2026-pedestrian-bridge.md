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

## Loading and Support Reactions

Before calculating the internal forces in each member, I needed to determine how the pedestrian load would be distributed throughout the bridge.

Since the bridge consists of two identical longitudinal trusses, I assumed that each truss carries half of the total pedestrian load.

$$
W_{\mathrm{truss}}=\frac{30}{2}=15\ \mathrm{kN}
$$

This gives a uniformly distributed load of

$$
w=\frac{15}{12}=1.25\ \mathrm{kN/m}
$$

For the structural analysis, I assumed that the pedestrian deck transfers its load directly to the bottom chord joints. Each interior joint carries the load from a 2 m section of the deck, while the end joints each carry the load from a 1 m section.

$$
\begin{aligned}
F_{\mathrm{interior}}&=1.25(2)=2.50\ \mathrm{kN}\\[8pt]
F_{\mathrm{end}}&=1.25(1)=1.25\ \mathrm{kN}
\end{aligned}
$$

| Joint | Position (m) | Applied vertical load (kN) |
|---|---:|---:|
| A | 0 | 1.25 |
| B | 2 | 2.50 |
| C | 4 | 2.50 |
| D | 6 | 2.50 |
| E | 8 | 2.50 |
| F | 10 | 2.50 |
| G | 12 | 1.25 |
| Total | | 15.00 |

<!-- Insert free body diagram photograph here. -->

With the external loads established, I applied the equations of static equilibrium to determine the support reactions.

Since there are no external horizontal forces,

$$
\sum F_x=0
\qquad
A_x=0
$$

Taking moments about the pin support at A,

$$
\begin{aligned}
\sum M_A={}&12G_y-2.5(2)-2.5(4)\\
&-2.5(6)-2.5(8)-2.5(10)\\
&-1.25(12)=0\\[8pt]
12G_y&=90\\
G_y&=7.50\ \mathrm{kN}
\end{aligned}
$$

Using vertical equilibrium,

$$
\begin{aligned}
\sum F_y&=0\\
A_y+G_y-15&=0\\
A_y&=7.50\ \mathrm{kN}
\end{aligned}
$$

Both supports carry equal vertical reactions due to the symmetry of the bridge geometry and pedestrian loading.

At this stage, I have not included the weight of the structural members. Once the material and member dimensions are selected, their weight will be incorporated into the joint loads and the structural analysis will be repeated.

## Internal Member Forces

After determining the support reactions, I used the method of joints to calculate the axial forces throughout the truss. I initially assumed that each unknown member was in tension, with positive results indicating tension and negative results indicating compression.

From the geometry of the diagonal members,

$$
\begin{aligned}
\cos\theta&=\frac{2}{3.2016}=0.6247\\
\sin\theta&=\frac{2.5}{3.2016}=0.7809
\end{aligned}
$$

I started at joint A since it only had two unknown member forces. Applying horizontal and vertical equilibrium gives

$$
\begin{aligned}
\sum F_x&=F_{AB}=0\\
\sum F_y&=7.50-1.25+F_{AH}=0\\
F_{AH}&=-6.25\ \mathrm{kN}
\end{aligned}
$$

Using the known force in member AH, I moved to joint H and determined the forces in the first diagonal and top chord member.

$$
\begin{aligned}
\sum F_y&=6.25-F_{HB}\sin\theta=0\\
F_{HB}&=\frac{6.25}{0.7809}\\
&=8.004\ \mathrm{kN}\\[8pt]
\sum F_x&=F_{HI}+F_{HB}\cos\theta=0\\
F_{HI}&=-5.00\ \mathrm{kN}
\end{aligned}
$$

At joint B,

$$
\begin{aligned}
\sum F_x&=F_{BC}-F_{HB}\cos\theta=0\\
F_{BC}&=5.00\ \mathrm{kN}\\[8pt]
\sum F_y&=F_{BI}+6.25-2.50=0\\
F_{BI}&=-3.75\ \mathrm{kN}
\end{aligned}
$$

Continuing to joint I,

$$
\begin{aligned}
\sum F_y&=3.75-F_{IC}\sin\theta=0\\
F_{IC}&=4.802\ \mathrm{kN}\\[8pt]
\sum F_x&=5+F_{IJ}+F_{IC}\cos\theta=0\\
F_{IJ}&=-8.00\ \mathrm{kN}
\end{aligned}
$$

At joint C,

$$
\begin{aligned}
\sum F_x&=-5+F_{CD}-F_{IC}\cos\theta=0\\
F_{CD}&=8.00\ \mathrm{kN}\\[8pt]
\sum F_y&=F_{CJ}+3.75-2.50=0\\
F_{CJ}&=-1.25\ \mathrm{kN}
\end{aligned}
$$

At joint J,

$$
\begin{aligned}
\sum F_y&=1.25-F_{JD}\sin\theta=0\\
F_{JD}&=1.601\ \mathrm{kN}\\[8pt]
\sum F_x&=8+F_{JK}+F_{JD}\cos\theta=0\\
F_{JK}&=-9.00\ \mathrm{kN}
\end{aligned}
$$

Finally, at joint D, the vertical components of the two diagonal forces balance the applied pedestrian load.

$$
\begin{aligned}
\sum F_y&=F_{DK}+2(1.25)-2.50=0\\
F_{DK}&=0
\end{aligned}
$$

Since the geometry and pedestrian loading are symmetrical, I used the corresponding member forces from the left half of the truss to determine those on the right half.

<!-- Insert whiteboard member force calculations here. -->

| Members | Axial force (kN) | Behavior |
|---|---:|---|
| AB, FG | 0 | Zero force |
| BC, EF | 5.000 | Tension |
| CD, DE | 8.000 | Tension |
| HI, MN | −5.000 | Compression |
| IJ, LM | −8.000 | Compression |
| JK, KL | −9.000 | Compression |
| AH, GN | −6.250 | Compression |
| BI, FM | −3.750 | Compression |
| CJ, EL | −1.250 | Compression |
| DK | 0 | Zero force |
| HB, NF | 8.004 | Tension |
| IC, ME | 4.802 | Tension |
| JD, LD | 1.601 | Tension |

<!-- Insert complete member force diagram here. -->

The force distribution was consistent with my reasoning for selecting the Pratt truss. All of the diagonal members experience tension, while the top chord and most vertical members experience compression.

The largest compressive force occurs in the two central top chord members at 9 kN. These members will require particular consideration during the buckling analysis. The largest tensile force occurs in the outer diagonal members at approximately 8.004 kN.

Three members experience zero axial force under the specified pedestrian loading. However, I retained these members to preserve the geometry and stability of the truss and to account for the additional forces that may arise when structural self weight is included.

These results represent the initial analysis without the weight of the structural members.


## Material and Cross Section Selection

When selecting a material for the bridge, I considered both structural steel and aluminum. Although aluminum has a significantly lower density, steel has a higher elastic modulus, which is beneficial when trying to limit deflection and prevent compression members from buckling.

| Material property | ASTM A500 Grade C steel | 6061-T6 aluminum |
|---|---:|---:|
| Elastic modulus (GPa) | 200 | 69 |
| Yield strength (MPa) | 345 | 276 (typical) |
| Density (kg/m³) | 7850 | 2700 |

I selected structural steel for my initial design. Instead of using solid bars, I decided to use square hollow sections because they distribute material away from the central axis of the member, providing greater resistance to buckling for a given amount of material.

For my first design iteration, I used the same cross section for every member. The outer dimensions are 50 mm by 50 mm with a wall thickness of 3 mm.

<!-- Insert cross section drawing here. -->

Using an idealized square tube with sharp corners, the cross sectional area and second moment of area are

$$
\begin{aligned}
A&=b^2-(b-2t)^2\\
&=50^2-44^2\\
&=564\ \mathrm{mm^2}\\[12pt]
I&=\frac{b^4-(b-2t)^4}{12}\\
&=\frac{50^4-44^4}{12}\\
&=208492\ \mathrm{mm^4}
\end{aligned}
$$

## Stress and Buckling Analysis

From the member force analysis, the largest axial force occurs in the central top chord members JK and KL. Both members experience a compressive force of 9 kN.

I used this force to determine the maximum normal stress in the initial design.

$$
\begin{aligned}
|\sigma_{\max}|&=\frac{|F_{\max}|}{A}\\
&=\frac{9000}{564}\\
&=15.96\ \mathrm{MPa}
\end{aligned}
$$

Comparing this stress with the yield strength of the selected material gives

$$
FS_y=\frac{\sigma_y}{|\sigma_{\max}|}
=\frac{345}{15.96}
=21.62
$$

Although the stress is considerably below the yield strength of the material, compression members can fail through buckling before reaching their yield stress.

I used Euler's buckling equation to evaluate the idealized compression members. Since the joints are assumed to behave as pins, the effective length factor is taken as 1.

$$
P_{cr}=\frac{\pi^2EI}{(KL)^2}
$$

For the top chord members, the unsupported length is 2 m.

$$
\begin{aligned}
P_{cr,h}
&=\frac{\pi^2(200000)(208492)}{2000^2}\\
&=102.89\ \mathrm{kN}\\[8pt]
FS_{b,h}&=\frac{102.89}{9.00}\\
&=11.43
\end{aligned}
$$

The vertical members are 2.5 m long. Their greater length reduces the critical buckling load.

$$
\begin{aligned}
P_{cr,v}
&=\frac{\pi^2(200000)(208492)}{2500^2}\\
&=65.85\ \mathrm{kN}\\[8pt]
FS_{b,v}&=\frac{65.85}{6.25}\\
&=10.54
\end{aligned}
$$

<!-- Insert stress and buckling calculations here. -->

| Member group | Maximum force (kN) | Stress (MPa) | Yield safety factor | Euler buckling safety factor |
|---|---:|---:|---:|---:|
| Top chord | 9.000 C | 15.96 | 21.62 | 11.43 |
| Bottom chord | 8.000 T | 14.18 | 24.32 | N/A |
| Verticals | 6.250 C | 11.08 | 31.13 | 10.54 |
| Diagonals | 8.004 T | 14.19 | 24.31 | N/A |

The initial calculations showed that the selected cross section provides a much larger safety factor than required under pedestrian loading. This gives me room to reduce the member dimensions and potentially save a substantial amount of material.

Rather than using the same cross section throughout the bridge, I will investigate whether smaller sections can be used in members that experience lower forces or primarily experience tension.

Before selecting the final dimensions, I still need to evaluate vertical deflection and account for the weight of the structural members.

These calculations use idealized member geometry and Euler buckling for the planar truss model. Actual structural design would also require consideration of local buckling, connections, lateral bracing and applicable structural design standards.

Material property references:

[Steel Tube Institute, ASTM A500 Structural Tubing](https://steeltubeinstitute.org/resources/astm-a500/)

[ASM Material Data Sheet, Aluminum 6061-T6](https://asm.matweb.com/search/SpecificMaterial.asp?bassnum=MA6061T6)

## Vertical Deflection

Apart from ensuring that the members do not yield or buckle, I also needed to determine whether the bridge would deflect excessively under the applied load. The maximum allowable vertical deflection for this project is 25 mm.

I used the unit load method to calculate the vertical displacement at the center of the bridge. This involves removing the actual loads and applying a virtual unit load in the direction of the displacement being investigated.

I applied a downward virtual load of 1 kN at joint D. Since this joint is located at the center of the span, the virtual support reactions are equal.

$$
\begin{aligned}
\sum M_A&=12G_y'-1(6)=0\\
G_y'&=0.5\ \mathrm{kN}\\
A_y'&=0.5\ \mathrm{kN}
\end{aligned}
$$

I repeated the method of joints using these virtual reactions. For example, at joint A,

$$
\begin{aligned}
n_{AB}&=0\\
0.5+n_{AH}&=0\\
n_{AH}&=-0.5
\end{aligned}
$$

Moving to joint H,

$$
\begin{aligned}
0.5-n_{HB}\sin\theta&=0\\
n_{HB}&=\frac{0.5}{0.7809}=0.6403\\
n_{HI}&=-0.6403(0.6247)=-0.4
\end{aligned}
$$

The virtual member forces are normalized by the applied unit load. I then used the actual and normalized virtual member forces to calculate the displacement.

$$
\delta_D=\sum_{i=1}^{25}
\frac{N_i n_i L_i}{E_i A_i}
$$

Here, N represents the actual axial member force, n represents the normalized virtual member force, L is the member length, E is the elastic modulus and A is the cross sectional area.

Since all members in my initial design have the same material and cross sectional area, the expression can be simplified to

$$
\delta_D=\frac{1}{EA}\sum N_i n_i L_i
$$

<!-- Insert virtual load diagram and whiteboard calculations here. -->

| Members | N (kN) | n | Length (m) | Total NnL (kN·m) |
|---|---:|---:|---:|---:|
| AB, FG | 0 | 0 | 2.0 | 0 |
| BC, EF | 5.000 | 0.4 | 2.0 | 8.000 |
| CD, DE | 8.000 | 0.8 | 2.0 | 25.600 |
| HI, MN | −5.000 | −0.4 | 2.0 | 8.000 |
| IJ, LM | −8.000 | −0.8 | 2.0 | 25.600 |
| JK, KL | −9.000 | −1.2 | 2.0 | 43.200 |
| AH, GN | −6.250 | −0.5 | 2.5 | 15.625 |
| BI, FM | −3.750 | −0.5 | 2.5 | 9.375 |
| CJ, EL | −1.250 | −0.5 | 2.5 | 3.125 |
| DK | 0 | 0 | 2.5 | 0 |
| HB, NF | 8.004 | 0.6403 | 3.2016 | 32.816 |
| IC, ME | 4.802 | 0.6403 | 3.2016 | 19.690 |
| JD, LD | 1.601 | 0.6403 | 3.2016 | 6.563 |
| Total | | | | 197.594 |

The last column accounts for the number of members in each symmetrical pair.

For example, the contribution from members JK and KL is

$$
2(-9)(-1.2)(2)=43.2\ \mathrm{kN\cdot m}
$$

Substituting the elastic modulus and cross sectional area of the selected steel members gives

$$
\begin{aligned}
\delta_D&=\frac{197.594\times10^3}
{(200\times10^9)(564\times10^{-6})}\\[8pt]
&=0.00175172\ \mathrm{m}\\[8pt]
&=1.752\ \mathrm{mm}
\end{aligned}
$$

The resulting displacement is downward and is approximately 7% of the maximum allowable deflection.

| Parameter | Value |
|---|---:|
| Calculated vertical deflection | 1.752 mm |
| Maximum allowable deflection | 25 mm |
| Percentage of allowable deflection | 7.01% |

The initial bridge design is considerably stiffer than required under the pedestrian load. Combined with the large factors of safety obtained in the stress and buckling analysis, this suggests that the structure could be made lighter by reducing the cross sectional dimensions of selected members.

These results do not yet account for the weight of the structural members. The deflection will be recalculated after including self weight and selecting the final member dimensions.
