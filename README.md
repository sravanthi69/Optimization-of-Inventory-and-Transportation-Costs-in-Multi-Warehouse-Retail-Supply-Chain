#  Optimization of Inventory and Transportation Costs in Multi-Warehouse Retail Supply Chain

This project applies **Linear Programming (LP)** to optimize the total operational cost of a **multi-warehouse retail supply chain**.  The goal is to minimize combined transportation, inventory holding, and shortage penalty costs while meeting customer demand within capacity constraints.  
The project demonstrates how **Operations Research** and **data analytics** can work together to make smarter logistics and resource-allocation decisions.

---

## Project Overview

Efficient supply-chain management requires balancing product demand, warehouse capacity, and transportation costs.  
This project uses a data-driven optimization approach to design a cost-efficient distribution network.

The workflow begins with Exploratory Data Analysis (EDA)on real-world-inspired supply-chain data, examining product sales, warehouse utilization, and cost components.  
Based on these insights, a **mathematical optimization model** is built using **PuLP** in Python to determine optimal shipment quantities, inventory levels, and warehouse activation plans.

---

## Model Development

**Objective:**  
Minimize  
> Total Cost = Transportation Cost + Holding Cost + Shortage Penalty  

**Decision Variables:**  
- `X[(wh, loc)]` → Quantity shipped from warehouse `wh` to location `loc`  
- `I[wh]` → Inventory held at warehouse `wh`  
- `Y[wh]` → Binary indicator for warehouse activation  
- `U[loc]` → Unmet demand (penalized)

**Constraints:**  
- Demand satisfaction for each customer location  
- Capacity limits for each warehouse  
- Inventory balance across the network  
- Activation logic for operating warehouses  

The model is solved using **PuLP’s CBC solver**, producing an optimal cost structure that satisfies operational and logistical constraints.

---

## Analysis and Insights

After building the base model, the project extends to include shortage penalties and conducts:
- **Sensitivity analysis:** Evaluating how costs respond to capacity or penalty changes.  
- **Scenario analysis:** Simulating demand surges, capacity reductions, and transport-cost fluctuations.  

These analyses reveal cost-to-service trade-offs and guide decisions such as:
- When to activate or deactivate warehouses  
- How much penalty is tolerable before service quality drops  
- How capacity changes influence total cost and unmet demand  






