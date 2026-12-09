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
## Project Overview 
The Ithaca community is planning to construct a lightweight pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction.

In this portfolio I will be: 
1. Proposing a suitable truss configuration.
2. Selecting appropriate material, cross-sectional geometry and dimensions of each
member.
3. Verifying that the structure meets the required factor of safety.
4. Minimizing the total weight of the structure while satisfying all design requirements

## Design Requirements 
1. Rigid Bridge 
2. Constructed from straight members connected by idealized pin joints.
3. Symmetrical about the centerline of the bridge.
### Specifications 
*insert photo* 
### Loading Conditions 
1. The bridge must support a uniformly distributed pedestrian load equivalent to a 30 kN total vertical load.
2. The loading must be transferred symmetrically to the two longitudinal trusses.
3. Include the self-weight of the truss members in the final design verification. 

## Initial Design Concepts 
While researching bridge trusses, I kept in mind that the goal is to design a lightweight pedestrian bridge that minimizes the amount of material used while remaining structurally safe. I initially selected three simpler designs: the Warren, Pratt, and Howe trusses. Below, I will investigate each of these designs.
### Design A: Warren Truss 
The Warren truss has alternating tension and compression diagonal members that eliminate the need for vertical members in this bridge configuration. This could potentially reduce the amount of material needed and simplify construction.
### Design B: Pratt Truss 
The Pratt truss has interior diagonal members that experience tension, while its vertical members, top chord, and inclined end members primarily experience compression. Having the longer interior diagonal members in tension helps reduce concerns about buckling. 
### Design C: Howe Truss 
The Howe truss has interior diagonal members oriented in the opposite direction to those of the Pratt truss. Under typical downward loads, its interior diagonal members experience compression, while its vertical members experience tension.

### Truss Consideration 
Since the goal is to design a lightweight bridge that is also safe for pedestrian crossing, I will examine each truss based on how its members experience tension and compression.

An interesting thing to note is that the Pratt and Howe trusses have opposite interior diagonal orientations, meaning that their diagonal and vertical members generally experience reversed force conditions under typical downward loads.

After some more research, I found that Pratt trusses are often favored for steel and iron bridges because their longer interior diagonal members work efficiently in tension. On the other hand, Howe trusses were historically more popular in timber construction because wood performs well in compression parallel to its grain, allowing wooden diagonal members to be paired with iron vertical members in tension.

Since wood is not being considered as a structural material for this bridge, the Howe truss is less appealing. Its longer compression diagonals may require larger cross-sectional dimensions to prevent buckling, potentially increasing the overall weight of the bridge.

Based on these considerations, I decided to move forward with the Warren and Pratt trusses to determine which requires less material while still satisfying the safety and deflection requirements.

## Truss Comparison 

### Design Geometry and Assumptions 
To fairly compare the Warren and Pratt trusses, I decided to keep the initial dimensions and loading conditions the same for both designs. This would show how the truss configuration itself affects the  performance and amount of material needed.

Both designs would have a span of 12 m, a height of 2.5 m, and six bottom panels, each measuring 2 m in length. These dimensions would be adjusted later to further optimize the weight of the bridge.

Each bridge consists of two identical longitudinal trusses separated by a width of 2 m. The pedestrian load is assumed to be evenly distributed between the two trusses, allowing each truss to be analyzed independently. All connections are assumed to be idealized pin joints, so the truss members experience only axial tension or compression. A pin support and a roller support are placed at opposite ends of each truss.

# Member Force Analysis 
## Loading Conditions 
Since the bridge consists of two of the longitudinal trusses, the pedestrian load acting on each of them is P = 15kN. The uniform distrubted load is w = 15kN / 12m = 1.25 kN/m. 

I will use a fairly straightforward way to split the distributed load onto each of the node. All of the middle nodes typically assume the (distributed load x length of the member) while the end nodes have half of that point/equivalent load.

For *Interior Joints* (B, C, D, E, F): P = 1.25kN/m(2m) = 2.5 kN 
For *End Joints* (A, G): P = 1.25kN/m(1m) = 1.25 kN 

## Support Reactions 
Because the bottom of both bridges are the same, the support reactions at A and G will also be the same. I will use the Warren bridge to perform the support reaction calculations. 
*insert image of the FBD* 
*insert image of support reaction calculations* 

A<sub>y</sub> = G<sub>y</sub> = 7.5kN 

A<sub>x</sub> = 0kN 
## Design A: Warren Truss 

** insert photo of the truss **

Next I calculated the length and angle of each diagonal member: 
**L = 2.693m**

**θ = 68.20°**

### Member force analysis 
Before performing the calculations, I will assume all of the unknown member forces are initially in tension. Since the Warren truss is symmetric, I will only solve half of the truss. 

### Joint A 
*image*

**F<sub>AH</sub> = 6.731 kN (C) = F<sub>GM</sub>** 

**F<sub>AB</sub> = 2.500 kN (T) = F<sub>FG</sub>** 

### Joint H 
*image*

**F<sub>HB</sub> = 6.731 kN (T) = F<sub>MF</sub>**
**F<sub>HI</sub> = 5.000 kN (C) = F<sub>LM</sub>**

### Joint B
*image*

**F<sub>BI</sub> = 4.039 kN (C) = F<sub>FL</sub>**
**F<sub>BC</sub> = 6.500 kN (T) = F<sub>EF</sub>**

### Joint I
*image*

**F<sub>IC</sub> = 4.039 kN (T) = F<sub>LE</sub>**
**F<sub>IJ</sub> = 8.000 kN (C) = F<sub>KL</sub>**

### Joint C
*image*

**F<sub>CJ</sub> = 1.346 kN (C) = F<sub>EK</sub>**
**F<sub>CD</sub> = 8.500 kN (T) = F<sub>DE</sub>**

### Joint J
*image*

**F<sub>JD</sub> = 1.346 kN (T) = F<sub>KD</sub>**
**F<sub>JK</sub> = 9.000 kN (C)**

### Conclusion 
The maximum tensile force was found to be 8.5 kN in members CD and DE, while the maximum compressive force was found to be 9.0 kN in member JK.

