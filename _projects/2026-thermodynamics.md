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

Using the provided R-1234yf saturated-temperature table:

<span style="color: #2563eb;">**1. P<sub>sat</sub>(5°C) = 3.73075 bar**</span>

<span style="color: #2563eb;">**2. P<sub>sat</sub>(50°C) = 13.023 bar**</span>

<span style="color: #2563eb;">**3. P<sub>2</sub>/P<sub>1</sub> = 3.491, approximately 4.09% lower than that of the R-134a system.**</span>

### Calculations

Because there are negligible pressure losses across the evaporator, P<sub>1</sub> = P<sub>4</sub>.
Because there are negligible pressure losses across the condenser, P<sub>2</sub> = P<sub>3</sub>.

![Part A calculations]({{ site.baseurl }}/assets/images/thermo-a3.png)

## Part B: Determine the Four Thermodynamic States

### 1. State 1: Compressor Inlet

State 1 is saturated vapor at 5°C, from the R-1234yf temperature table:

 <span style="color: #2563eb;">**h<sub>1</sub> = 366.52 kJ/kg**</span>

 <span style="color: #2563eb;">**s<sub>1</sub> = 1.5987 kJ/(kgK)**</span>

 <span style="color: #2563eb;">**v<sub>1</sub> = 0.048235 m³/kg**</span>

### 2. State 3: Condenser Outlet

State 3 is saturated liquid at 50°C. From the R-1234yf temperature table:

 <span style="color: #2563eb;">**h<sub>3</sub> = 269.85 kJ/kg**</span>

### 3. State 4: Expansion Valve Outlet

Since the expansion valve is isenthalpic, h<sub>4</sub> = h<sub>3</sub>. The quality at state 4 is found using the saturated liquid and vapor h at 5°C.

 <span style="color: #2563eb;">**h<sub>4</sub> = 269.85 kJ/kg**</span>

 <span style="color: #2563eb;">**x<sub>4</sub> = 0.396**</span>

![State 4 calculations]({{ site.baseurl }}/assets/images/thermo-b3.png)

### 4. State 2s: Isentropic Compressor Outlet

Since the ideal compression process is isentropic, s<sub>2s</sub> = s<sub>1</sub> and P<sub>2s</sub> = P<sub>2</sub>.

At 50°C, the entropy at state 2s is between the saturated liquid and saturated vapor entropies, so state 2s is inside the saturation dome, and the quality can be calculated.

 <span style="color: #2563eb;">**s<sub>2s</sub> = 1.5987 kJ/(kgK)**</span>

 <span style="color: #2563eb;">**x<sub>2s</sub> = 0.9722**</span>

 <span style="color: #2563eb;">**h<sub>2s</sub> = 388.588 kJ/kg**</span>

![State 2s calculations]({{ site.baseurl }}/assets/images/thermo-b4.png)

### 5. State 2: Actual Compressor Outlet

Using the compressor isentropic efficiency of 0.75 and the h at states 1 and 2s, the actual compressor discharge enthalpy can be calculated.

 <span style="color: #2563eb;">**h<sub>2</sub> = 395.943 kJ/kg**</span>

Because the actual enthalpy is greater than the saturated vapor enthalpy at the condenser pressure, state 2 is superheated vapor.

![State 2 calculations]({{ site.baseurl }}/assets/images/thermo-b5.png)
