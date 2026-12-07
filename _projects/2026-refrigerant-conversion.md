---
layout: project
title: "Automotive A/C Redesign: R-134a to R-1234yf"
description: Thermodynamic analysis of converting a car A/C system to a new refrigerant (MAE 2210)
technologies:
  - Thermodynamics
  - Refrigerant property tables
featured: true   # change to true to always show this project on your home page
image: /assets/images/ac-cycle.png
imagealt: Diagram of a vapor-compression refrigeration cycle with compressor, condenser, expansion valve and evaporator
---
In this MAE 2210 project, I analyzed the conversion of an automobile air-conditioning system from R-134a to the lower-global-warming-potential refrigerant R-1234yf, while keeping the same 6.5 kW cooling capacity and operating temperatures. Using R-1234yf property tables, I determined the cycle's thermodynamic states and calculated the refrigerant mass flow, compressor power, COP, and condenser heat rejection, then compared them to the R-134a baseline. I found that R-1234yf requires about 34% more mass flow and a roughly 15% larger compressor displacement, with about a 10% lower COP. This shows why switching refrigerants requires redesigning the compressor and expansion valve, even though operating pressures barely change.

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

📄 [Download my full solution (PDF)]({{ "/assets/Files/R1234yf-solution.pdf" | relative_url }})

<iframe src="{{ '/assets/files/R1234yf-solution.pdf' | relative_url }}" width="100%" height="900px" style="border: 1px solid #ccc;"></iframe>