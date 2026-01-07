# Renewable Energy & Data Center Co-Location Analysis

## Overview
This project explores how co-locating data centers with renewable energy plants can reduce energy waste, lower operating costs, and keep up with the fast-growing power needs of AI infrastructure.

I built a simple simulation showing how a solar power plant and an AI data center interact over time. The model highlights how energy that would otherwise be curtailed (wasted) can instead be productively used on-site.

---

## The Problem
- Solar and wind farms often generate more electricity than the grid can handle, especially during peak production hours.
- When this happens, clean energy is curtailed, leading to wasted potential and lost revenue.
- At the same time, AI data centers are rapidly increasing electricity demand, putting stress on an already constrained grid.

---

## The Approach
This project models a system where:
- A solar farm directly powers a nearby data center during daylight hours.
- The data center draws from the grid only when renewable generation is insufficient.
- Excess solar energy is used locally instead of being wasted.

This setup:
- Cuts down on renewable energy curtailment  
- Lowers average power costs  
- Improves the efficiency and value of renewable energy investments  

---

## Methodology
- Simulated solar output using a daily production curve
- Modeled a steady AI data center electricity load
- Compared two cases:
  1. Co-located energy   
  2. Separated systems (renewable energy exported to the grid)

The analysis is conceptual. It is designed to show trends and trade-offs rather than deliver actual operational forecasts.

---

## Tools & Technologies
- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Google Colab  

---

## Key Insights
- Co-location transforms excess renewable generation into useful computing power.
- Data centers gain access to cheaper, more stable energy during renewable generation hours.
- Renewable developers improve asset utilization and create new value streams.
- AI and renewables can grow together sustainably through smarter infrastructure planning.

---

## Why It Matters
AI growth is reshaping the energy landscape. Strategically siting data centers near renewable resources helps align economic and environmental goals which allows both industries to scale responsibly.

This project demonstrates how data driven modeling and energy market insight can guide these decisions.

---

## Notes
- Uses simulated data due to limited public availability of plant level generation data
- Focuses on analytical reasoning and system-level insight rather than precise market forecasting
