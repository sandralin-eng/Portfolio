---
layout: project
title: ENGRD 2020 Statics and Mechanics of Solids - Pratt Truss Bridge Design
description: Fall 2026 Statics Portfolio Assignment
technologies:
  - Statics
  - Structural Analysis
  - Mechanical Design
  - Mechanics of Materials
featured: true
---
# Project Overview 
The Ithaca community is planning to construct a lightweight pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction.

In this portfolio I will be: 
1. Proposing a suitable truss configuration.
2. Selecting appropriate material, cross-sectional geometry and dimensions of each
member.
3. Verifying that the structure meets the required factor of safety.
4. Minimizing the total weight of the structure while satisfying all design requirements

## Design Requirements 
1. Rigid bridge structure 
2. Constructed from straight members connected by idealized pin joints.
3. Symmetrical about the centerline of the bridge.

### Specifications 
![]({{ site.baseurl }}/assets/images/statics-specs.png)

### Loading Conditions 
1. The bridge must support a uniformly distributed pedestrian load equivalent to a 30 kN total vertical load.
2. The loading must be transferred symmetrically to the two longitudinal trusses.
3. Include the self-weight of the truss members in the final design verification. 


# Initial Design Concepts 
While researching bridge trusses, I kept in mind that the goal is to design a lightweight pedestrian bridge that minimizes the amount of material used while remaining structurally safe. I initially selected three simpler designs: the Warren, Pratt, and Howe trusses. Below, I will investigate each of these designs.

## Design A: Warren Truss 
The Warren truss has alternating tension and compression diagonal members that eliminate the need for vertical members in this bridge configuration. This could potentially reduce the amount of material needed and simplify construction.

## Design B: Pratt Truss 
The Pratt truss has interior diagonal members that experience tension, while its top chord and inclined end members experience compression. Its vertical members can experience either tension or compression depending on their location and loading conditions. 

## Design C: Howe Truss 
The Howe truss has interior diagonal members oriented in the opposite direction to those of the Pratt truss. Under typical downward loads, its interior diagonal members experience compression, while its vertical members experience tension.

### Truss Consideration 
Since the goal is to design a lightweight bridge that is also safe for pedestrian crossing, I will examine each truss based on how its members experience tension and compression.

An interesting thing to note is that the Pratt and Howe trusses have opposite interior diagonal orientations, meaning that their diagonal and vertical members generally experience reversed force conditions under typical downward loads.

After some more research, I found that Pratt trusses are often favored for steel and iron bridges because their longer interior diagonal members work efficiently in tension. On the other hand, Howe trusses were historically more popular in timber construction because wood performs well in compression parallel to its grain, allowing wooden diagonal members to be paired with iron vertical members in tension.

Since wood is not being considered as a structural material for this bridge, the Howe truss is less appealing. Its longer compression diagonals may require larger cross-sectional dimensions to prevent buckling, potentially increasing the overall weight of the bridge.

Based on these considerations, I decided to move forward with the Warren and Pratt trusses to determine which requires less material while still satisfying the safety and deflection requirements.

# Truss Comparison 

## Design Geometry and Assumptions 
To fairly compare the Warren and Pratt trusses, I decided to keep the initial dimensions and loading conditions the same for both designs. This would show how the truss configuration itself affects the  performance and amount of material needed.

Both designs would have a span of 12 m, a height of 2.5 m, and six bottom panels, each measuring 2 m in length. These overall dimensions were kept constant throughout the design process, while the cross-sectional dimensions of the members were adjusted to optimize the weight of the bridge.

Each bridge consists of two identical longitudinal trusses separated by a width of 2 m. The pedestrian load is assumed to be evenly distributed between the two trusses, allowing each truss to be analyzed independently. All connections are assumed to be idealized pin joints, so the truss members experience only axial tension or compression. A pin support and a roller support are placed at opposite ends of each truss.

For the scope of this project, buckling is neglected, and the structural analysis focuses on axial normal stress, factor of safety, and vertical deflection.

# Member Force Analysis 
## Loading Conditions 
Since the bridge consists of two of the longitudinal trusses, the pedestrian load acting on each of them is P = 15kN. The uniform distrubted load is w = 15kN / 12m = 1.25 kN/m. 

I will use a fairly straightforward way to split the distributed load onto each of the node. All of the middle nodes typically assume the (distributed load x length of the member) while the end nodes have half of that point/equivalent load.

**For Interior Joints (B, C, D, E, F): P = 1.25kN/m(2m) = 2.5 kN**
**For End Joints (A, G): P = 1.25kN/m(1m) = 1.25 kN**

## Support Reactions 
Because the bottom of both bridges are the same, the support reactions at A and G will also be the same. I will use the Warren bridge to perform the support reaction calculations. 


**A<sub>y</sub> = G<sub>y</sub> = 7.5kN**

**A<sub>x</sub> = 0kN**

![]({{ site.baseurl }}/assets/images/statics-reactionscalc.png)

## Design A: Warren Truss 

![]({{ site.baseurl }}/assets/images/statics-warren.png)

I calculated the length and angle of each diagonal member:

![]({{ site.baseurl }}/assets/images/statics-warrencalc.png)

**L = 2.693m**

**θ = 68.20°**

**Total member length = 54.31m** 

### Member force analysis 
Before performing the calculations, I will assume all of the unknown member forces are initially in tension. Since the Warren truss is symmetric, I will only solve half of the truss. 

![]({{ site.baseurl }}/assets/images/statics-warrenmfa.png)
![]({{ site.baseurl }}/assets/images/statics-warrentable.png)

The maximum tensile force was found to be 8.5 kN in members CD and DE, while the maximum compressive force was found to be 9.0 kN in member JK.

## Design B: Pratt Truss 
![]({{ site.baseurl }}/assets/images/statics-pratt.png)

I calculated the length and angle of each diagonal member: 

![]({{ site.baseurl }}/assets/images/statics-prattcalc.png)

**L = 3.202m**

**θ = 51.34°**

**Total member length = 51.71m**

### Member force analysis 
Before performing the calculations, I will assume all of the unknown member forces are initially in tension. Since the Pratt truss is symmetric, I will only solve half of the truss. 

![]({{ site.baseurl }}/assets/images/statics-prattmfa.png)
![]({{ site.baseurl }}/assets/images/statics-pratttable.png)

The maximum tensile force was found to be 8.0 kN in members CD and DE, while the maximum compressive force was found to be 9.0 kN in member IJ, JK.

## Truss Selection 
After completing the member force analysis for both trusses, I decided to move forward with the **Pratt truss**. Compared to the Warren truss, the Pratt truss has fewer members, less total member length, and fewer members experiencing compression.

Based on these results, the Pratt truss seems to be a promising design for minimizing material usage. I will continue with material selection, cross-sectional sizing, and more structural analysis with the Pratt truss. 

## Material Selection 
When selecting a material for the Pratt truss, I initially considered ASTM-A36 structural steel and ASTM-A709 Grade 345 high-strength low-alloy steel.

Even though both materials have the same density and modulus of elasticity, but ASTM-A709 Grade 345 has a higher yield strength. This could allow for smaller cross-sectional areas in members without compromising the required factor of safety.

Since the goal is to minimize the amount of material used while maintaining  safety, I decided to use ASTM-A709 Grade 345 steel. This material is also commly used in bridge construction. 

The following material properties are from the textbook:

![]({{ site.baseurl }}/assets/images/statics-textbook.png)

Using these values, I will then calculate the maximum allowable normal stress and minimum cross sectional area for each member. 

## Cross Sectional Design 
The normal stress experienced by each member can be calculated using:

$$
\sigma = \frac{F}{A}
$$

The required factor of safety is:

$$
FS = \frac{\sigma_y}{|\sigma|} \geq 2
$$

$$
\sigma_{\text{allow}} = \frac{\sigma_y}{FS}
$$

$$
\sigma_{\text{allow}} = \frac{345}{2} = 172.5 MPa
$$

Rearranging the normal stress equation, we can determine the minimum cross-sectional area required for each member:

$$
A_{\min} = \frac{|F|}{\sigma_{\text{allow}}}
$$

For the cross-sectional geometry, I decided to use solid square cross sections for all members of the Pratt truss. Since the members are assumed to experience only axial tension or compression and buckling is neglected I chose a solid square cross section to simplify the calculations and manufacturing of the members. 

The cross-sectional area can be calculated using:

$$
A = b^2
$$

where $b$ is the side length of the square cross section.

After calculating the minimum cross-sectional area required for each member, I noticed that choosing dimensions individually would make members of different sizes directly next to one another (looks odd). I decided to group the members based on their roles. The cross-sectional dimensions for each group were selected based on the member experiencing the greatest magnitude of force within that group.

![]({{ site.baseurl }}/assets/images/statics-area.png)

Selected dimensions (not final): 

Group Bottom *(AB, FG, BC, EF, CD, DE)*: 7 x 7 mm 

Group Top *(HI, KL, IJ JK)*: 8 x 8 mm 

Group End *(AH, GL)*: 7 x 7 mm 

Group Diagonal *(HC, LE, ID, KD)*: 6 x 6 mm 

Group Vertical *(BH, FL, CI, EK, DJ)*: 4 x 4 mm 

# Self Weight Analysis 
After choosing the dimensions of each member, I will now calculate their masses and weights. Using 

$$ 
ρ = 7860 kg/m^3
$$ 

the mass and weight of each member is 

$$ 
m = ρAL, W = mg 
$$ 

where g = 9.81 m/s<sup>2</sup>. 

![]({{ site.baseurl }}/assets/images/statics-weight.png)

Using the above table values, the mass of one truss is 

$$
m_{\text{truss}} = 16.308 \text{ kg}
$$

The total mass of the two longitudinal trusses is:

$$
m_{\text{total}} = 32.616 \text{ kg}
$$

Now that we have the weight of each member, it can be distributed to the joints: we will distribute half of each member's weight to each of its endpoints.

![]({{ site.baseurl }}/assets/images/statics-dist.png)

## Updated Member Force Analysis

After incorporating the self-weight of each member into the loading conditions, I used the [Johns Hopkins University Truss Simulator](https://ei.jhu.edu/truss-simulator/) to recalculate the member forces.The simulator automates the process by using the geometry, support conditions, and applied loads to solve the horizontal and vertical equilibrium equations at each joint.

The results obtained from the simulator agree with my sample calculation at joint A.

![]({{ site.baseurl }}/assets/images/statics-sample.jpg)
![]({{ site.baseurl }}/assets/images/statics-jhu.png)
![]({{ site.baseurl }}/assets/images/statics-jhu1.png)

Using the updated member forces, I recalculated the normal stress and factor of safety for each member.

![]({{ site.baseurl }}/assets/images/statics-fos.png)

The minimum factor of safety was found to be approximately 2.09 in members AH and GL. Since all members still satisfy the minimum required factor of safety of 2.0, no changes to the cross-sectional dimensions are necessary at this stage.

# Vertical Deflection 
Using the unit load method 

$$
\delta_D = \sum_{i=1}^{21} \frac{F_i f_i L_i}{A_i E}
$$

Using the Truss Simulator, I applied a load of -1N at joint D (node 3), and obtained the following table values: 

![]({{ site.baseurl }}/assets/images/statics-jhu2.png)
![]({{ site.baseurl }}/assets/images/statics-deflection.png)

Using the unit load coefficients obtained from the truss simulator, [\delta_D can be calculated.](https://www.desmos.com/calculator/upis7pwxqr)

The total downward displacement at joint D for one of the longitudinal truss is **17.806 mm** downwards, which is below the maximum allowable vertical deflection of 25 mm.

After checking the vertical displacement at the remaining joints, the maximum downward displacement was found to be **17.814 mm** at joint J. Both values are below the maximum allowable vertical deflection of 25 mm.

# Design Iteration 
Since the vertical deflection for our first iteration is less than the maximum allowable vertical deflection, we can try different dimensions for the cross section of the members. Still taking into account b<sub>min</sub> and for manufacturing purposes we will keep dimensions rounded to the nearest tenth of a millimeter, the next iteration tested will be the following: 

Group Bottom *(AB, FG, BC, EF, CD, DE)*: 7 x 7 mm 

Group Top *(HI, KL, IJ, JK)*: 7.3 x 7.3 mm 

Group End *(AH, GL)*: 7 x 7 mm 

Group Diagonal *(HC, LE, ID, KD)*: 5.4 x 5.4 mm 

Group Vertical *(BH, FL, CI, EK, DJ)*: 3.9 x 3.9 mm 

## Overall Design Comparison 
![]({{ site.baseurl }}/assets/images/statics-it.png)

Reducing the cross-sectional dimensions resulted in a decrease in both the total mass and the factor of safety, while increasing the vertical deflection of the bridge.

However, the second iteration still satisfies both the minimum required factor of safety of 2.0 and the maximum allowable vertical deflection of 25 mm. Compared to the first iteration, the second iteration uses approximately 8.83% less material. Based on these results, I decided to use the second iteration as my final design.

# Final Design & Conclusion 
![]({{ site.baseurl }}/assets/images/statics-finaldrawing.jpg)
![]({{ site.baseurl }}/assets/images/statics-final.png)

After comparing different truss configurations and testing different cross-sectional dimensions, I was able to develop a lightweight Pratt truss design that satisfies the given structural requirements.

The final design uses ASTM-A709 Grade 345 steel and has a total longitudinal truss mass of 29.736 kg, a minimum factor of safety of 2.022, and a maximum vertical deflection of 19.796 mm.

Although the final design satisfies the requirements of this project, there are additional factors that would need to be considered before constructing the bridge, including buckling, connection design, lateral stability, and different loading conditions.

