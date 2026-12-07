---
layout: project
title: MAE 2210 Thermodynamics Portfolio
description: Fall 2026 Thermodynamics Portfolio Assignment
technologies:
  - Thermodynamics
  - Engineering Analysis
featured: true
---
## Project Overview 
This project is an analysis of an automobile air conditioning system that was originally designed for R-134a and evaluates the conversion to R-1234yf. The redesigned system has the same evaporator cooling capacity while operating at the same evaporator and condensor saturation temperatures. The goal is to determine how changing the refrigerant affects the system pressures, thermodynamic states, refrigerant mass flow rate, compressor power, COP, condensor heat rejection and compressor inlet volumetric flow rate. 

## Given Data and Assumptions 

### Fixed design requirements 

### Assumptions
- Steady-state operation
- Negligible pressure losses in the evaporator, condenser, and connecting lines
- Saturated vapor enters the compressor
- Saturated liquid leaves the condenser
- Expansion valve is isenthalpic, so h4 = h3
- Changes in kinetic and potential energy are negligible

## R-134a Baseline Summary 
(image from the pdf)
## Part A: Determine the R-1234yf Operating Pressures 

Using the provided R-1234yf temperature tables

1. P<sub>sat</sub>(5°C) = 3.73075 bar
2. P<sub>sat</sub>(50°C) = 13.023 bar
3. P<sub>2</sub>/P<sub>1</sub> = 3.491, approximately 4.09% lower than the R-134a system.

  Since there are negligible pressure losses across the evaporator, P1=P4. 
  Since there are negligible pressure losses across the condense, P2=P3. 

## Part B: Determine the Four Thermodynamic States 
1. **State 1: Compressor Inlet**

  State 1 is a saturated vapor at 5 C, from the R-1234yf temperature table: 

    h1 = 366.52 kJ/kg 
    s1 = 1.5987 kJ/(kg·K)
    v1 = 0.048235 m³/kg

2. **State 3: Condensor Outlet**

  State 3 is saturated liquid at 50°C, from the R-1234yf temperature table: 

    h3 = 269.85 kJ/kg 

3. **State 4: Expansion Valve Outlet**

  Since the expansion valve is isenthalpic, h4 = h3. The quality at state 4 is determined using the saturated liquid and vapor enthalpies at 5°C.

    h4 = 269.85 kJ/kg 
    x4 = 0.396 

4. **State 2s: Isentropic Compressor Outlet**
  Since the ideal compression process is isentropic, s2s = s1 and P2s = P2.

  At 50°C, the entropy at state 2s is between the saturated liquid and saturated vapor entropies. So state 2s is inside the saturation dome and the quality can be calculated. 

    s2s = 1.5987 kJ/(kg·K)
    x2s = 0.9722
    h2s = 388.588 kJ/kg

5. **State 2: Actual Compressor Outlet**

  Using the compressor isentropic efficiency of 0.75 and the enthalpies at states 1 and 2s, the actual compressor discharge enthalpy can be calculated.

    h2 = 395.943 kJ/kg

  The actual discharge h is greater than the saturated vapor h at the condenser pressure, state 2 is superheated vapor.




 

## Results

## Reflection