---
layout: project
title: MAE 2210 Thermodynamics Automobile Air-Conditioning System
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
![]({{ site.baseurl }}/assets/images/thermo-designreq.png)

### Assumptions
- Steady-state operation
- Negligible pressure losses in the evaporator, condenser, and connecting lines
- Saturated vapor enters the compressor
- Saturated liquid leaves the condenser
- Expansion valve is isenthalpic, so h4 = h3
- Changes in kinetic and potential energy are negligible

## R-134a Baseline Summary 
![]({{ site.baseurl }}/assets/images/thermo-r134a.png)

## Part A: Determine the R-1234yf Operating Pressures 

Using the provided R-1234yf saturated-temperature table:
### 1. Evaporator Pressure at 5°C

<span style="color: #2563eb;">**P<sub>sat</sub>(5°C) = 3.73075 bar**</span>

### 2. Condenser Pressure at 50°C
<span style="color: #2563eb;">**P<sub>sat</sub>(50°C) = 13.023 bar**</span>

### 3. Compressor Pressure Ratio 
<span style="color: #2563eb;">**P<sub>2</sub>/P<sub>1</sub> = 3.491, approximately 4.09% lower than that of the R-134a system.**</span>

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

### R-1234yf State Table 
![R-1234yf state table]({{ site.baseurl }}/assets/images/thermo-table1.png)

## Part C: Calculate R-1234yf System Performance 

### 1. Refrigeration Effect 

 <span style="color: #2563eb;">**q<sub>e</sub> = 96.670 kJ/kg**</span>

![Calculations]({{ site.baseurl }}/assets/images/thermo-c1.png)


### 2. Required Refrigerant Mass Flow Rate, Q̇<sub>e = 6.50 kW 

 <span style="color: #2563eb;">**ṁ = 0.06724 kg/s**</span>

![Calculations]({{ site.baseurl }}/assets/images/thermo-c2.png)

### 3. Compressor Power 

 <span style="color: #2563eb;">**Ẇ<sub>c</sub> = 1.978 kW**</span>

 ![Calculations]({{ site.baseurl }}/assets/images/thermo-c3.png)

### 4. Cooling COP 

 <span style="color: #2563eb;">**COP<sub>R</sub> = 3.286**</span>

 ![Calculations]({{ site.baseurl }}/assets/images/thermo-c4.png)

### 5. Condensor Heat-Rejection Rate 

 <span style="color: #2563eb;">**Q̇<sub>c</sub> = 8.478 kW**</span>

 ![Calculations]({{ site.baseurl }}/assets/images/thermo-c5.png)

### 6. Compressor Inlet Volumetric Flow Rate 

 <span style="color: #2563eb;">**V̇<sub>1</sub> = 0.003243 m<sup>3</sup>/s**</span>
 <span style="color: #2563eb;">**V̇<sub>1</sub> = 11.676 m<sup>3</sup>/hr**</span>

 ![Calculations]({{ site.baseurl }}/assets/images/thermo-c6.png)

## Part D: Evaluate the Conversion 

Comparing the R-1234yf results with the R-134a baseline, addressing each of the following: 

### 1. Change in refrigerant mass flow rate

 <span style="color: #2563eb;">**33.65% increase**</span>

![Calculations]({{ site.baseurl }}/assets/images/thermo-d1.png)

Increase because more R-1234yf must circulate the same capacity since it has a lower refrigeration effect. 

### 2. Change in compressor inlet volumetric flow rate

 <span style="color: #2563eb;">**14.58% increase**</span>

 ![Calculations]({{ site.baseurl }}/assets/images/thermo-d2.png)

An increase in mass flow rate results in a higher volumetric flow rate. 

### 3. Change in compressor displacement

 <span style="color: #2563eb;">**14.58% increase**</span>

 ![Calculations]({{ site.baseurl }}/assets/images/thermo-d3.png)

### 4. Change in compressor power

 <span style="color: #2563eb;">**10.50% increase**</span>

 ![Calculations]({{ site.baseurl }}/assets/images/thermo-d4.png)

### 5. Change in cooling COP

 <span style="color: #2563eb;">**9.48% decrease**</span>

 ![Calculations]({{ site.baseurl }}/assets/images/thermo-d5.png)

 The new system is less energy efficient because more compressor power is required. 

### 6. Change in condenser heat rejection requirement

 <span style="color: #2563eb;">**2.27% increase**</span>

 ![Calculations]({{ site.baseurl }}/assets/images/thermo-d6.png)

As the compressor requires more power, the condenser also rejects more heat. 

### 7. Changes in operating pressures

 <span style="color: #2563eb;">**Evaporator Pressure: 2.89% increase**</span>

  ![Calculations]({{ site.baseurl }}/assets/images/thermo-d7a.png)

 <span style="color: #2563eb;">**Condenser Pressure: 1.26% increase**</span>

  ![Calculations]({{ site.baseurl }}/assets/images/thermo-d7b.png)

 <span style="color: #2563eb;">**Compressor Pressure Ratio: 4.09% decrease**</span>

  ![Calculations]({{ site.baseurl }}/assets/images/thermo-d7c.png)

### 8. Interpretation 
<span style="color: #2563eb;">**Even though the cooling capacity and saturation temperatures are unchanged, R-1234yf has different thermodynamic properties. The lower refrigeration effect of R-1234yf needs a higher mass flow rate to maintain the same cooling capacity. The compressor displacement must increase by approximately 14.58% if compressor speed and volumetric efficiency stays unchanged.The expansion valve may also require resizing or recalibration to accommodate the increased mass flow rate, different operating pressures, and different refrigerant properties.Furthermore, the increased compressor power and condenser heat-rejection requirements may require modifications to other system components.**</span>

### R-134a vs R-1234yf Comparison Table 
![Refrigerant performance comparison table]({{ site.baseurl }}/assets/images/thermo-table2.png)
