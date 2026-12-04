---
title: "sz 693 MAE 2210 Portfolio Project"
permalink: /projects/automobile-ac/
---
## MAE 2210 Final Project
## Net ID: SZ693
## Part A: Determine the R-1234yf operating pressures

From the saturated_temperature tables @ T=5°C :
P1 = P4 = 3.73075 bar
From the saturated_temperature tables @ T=50°C :
P2 = P3 = 13.023 bar

Pressure Ratio:

r = P2/P1 = 13.023/3.73075 = 3.49

Compared to R-134a: 

% diff = (3.491 − 3.64)/3.64 × 100% = -4.1%

## Part B: Determine the four thermodynamic states

State 1:

From saturated temperature table @ T=5°C :

h1 = hg = 366.52 kJ/kg
s1 = sg = 1.5987 kJ/(kgK)
v1 = vg = 0.048235 m³/kg

State 3:

Saturated liquid @ T=50°C :

h3 = 269.85 kJ/kg

State 4:

h4 = h3 = 269.85 kJ/kg
x₄ = (h₄ − hf)/hfg = (269.85 - 206.51)/160.01 = 0.3956

State 2s:

s2s = s1 = 1.5987 kJ/(kgK) - Because its isentropic compression

@ T=50°C :
sf = 1.2312 kJ/(kg·K)
sg = 1.6092 kJ/(kg·K)
hf = 269.85 kJ/kg
hfg = 122.13 kJ/kg

- Therefore, since s2s falls between sf and sg (sf < s2s < sg), we can interpolate to find x2s

x2s = (s2s - sf)/(sg - sf) = (1.5987 − 1.2312)/(1.6092 − 1.2312) = 0.9722

h2s = hf+(x2s * hfg) = 269.85 + (0.97222)(122.13) = 388.59 kJ/kg

State 2:

Using given equation:

h2 = h1 + (h2s − h1)/η = 366.52 + (388.5875 − 366.52)/0.75 = 395.94 kJ/kg


| State | P (bar) | Temperature | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|---|---|---|---|---|---|
| 1 | 3.73075 | 5°C, saturated vapor | 366.52 | 1.5987 | 0.048235 |
| 2s | 13.023 | 50°C, saturated mixture | 388.59 | 1.5987 | — |
| 2 | 13.023 | Superheated vapor | 395.94 | — | — |
| 3 | 13.023 | 50°C, saturated liquid | 269.85 | — | — |
| 4 | 3.73075 | 5°C, saturated mixture | 269.85 | — | — |


## Part C: Calculate R-1234yf system performance

1. Refrigeration Effect: qe = h1 - h4 = 366.52 − 269.85 = 96.67 kJ/kg

2. Required refrigerant mass flow rate: ṁ = Q̇e/q = 6.50/96.67 = 0.0672 kg/s

3. Compressor power: Ẇ = ṁ(h2 − h1) = 0.067239(395.9433 − 366.52) = 1.98 kW

4. Cooling COP: COP = Q̇e/Ẇ = 6.50/1.9784 = 3.29

5. Condenser heat-rejection rate: Q̇c = Q̇e + Ẇ = 6.50 + 1.9784 = 8.48 kW

6. Compressor inlet volumetric flow rate: V̇ = ṁv1 = (0.067239)(0.048235) x 3600sec/h = 11.68 m³/h

## Part D: Evaluate the conversion

1. Mass Flow Rate % change = (0.067239 − 0.05031)/0.05031 × 100% = 33.7% increase

2. Volumetric Flow Rate % change = (11.676 − 10.19)/10.19 × 100% = 14.6% increase

3. Displacement Ratio = 11.676/10.19 = 1.146 - 1.000 = 0.146 x 100% = 14.6% increase

4. Compressor Power = (1.9784 − 1.79)/1.79 × 100% = 10.5% increase

5. Cooling COP = (3.2855 − 3.63)/3.63 × 100% = -9.5% so 9.5% decrease

6. Condenser Heat Rejection = (8.4784 − 8.29)/8.29 × 100% = 2.3% increase

7. Operating Pressures:

Condenser Pressure Change = (13.023 − 13.189)/13.189 x 100% = -1.26% so 1.26% decrease

Evaporator Pressure Change = (3.73075 − 3.626)/3.626 x 100% = 2.89% increase

8. R-1234yf must require a higher mass flow rate in order to maintain the same cooling capacity. The compressor displacement must linearly increase by 14.6%.  Compressor power and condenser heat rejection increase whilst the COP decreases. Therefore the valve may have to get re-sized. 

| Quantity | R-134a | R-1234yf |
|---|---|---|
| Cooling capacity (kW) | 6.50 | 6.50 |
| Evaporator pressure (bar) | 3.626 | 3.731 |
| Condenser pressure (bar) | 13.189 | 13.023 |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 |
| Discharge enthalpy (kJ/kg) | 286.22 | 395.94 |
| Compressor power (kW) | 1.79 | 1.98 |
| Cooling COP | 3.63 | 3.29 |
| Condenser heat rejection (kW) | 8.29 | 8.48 |
| Volumetric flow rate (m³/h) | 10.19 | 11.68 |
| Pressure ratio | 3.64 | 3.49 |
