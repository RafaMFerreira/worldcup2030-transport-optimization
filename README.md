# WorldCup2030 Transport Optimization
Optimization of public transport for the FIFA World Cup 2030 (Portugal, Spain, Morocco)

## Introduction
The 2030 FIFA World Cup, hosted across Portugal, Spain, and Morocco, presents a massive challenge for public transport systems.  
This project models and optimizes transport routes for fans, considering multiple constraints:
- Stadium locations, airports, train stations
- Schedules and capacities of transport modes
- Environmental impact (CO₂ emissions)
- Dynamic conditions (delays, route blocks, strikes)

The system was developed as part of the **Fundamentos de Inteligência Artificial** course.

## Data
Two datasets (simulated via AI for realism):
- **jogos.csv** → Matches (date, time, stadium, city, country)  
- **rotas.csv** → Routes (origin, destination, transport type, time, price, capacity, emissions, departure time)  

## Methods
- Problem formulated as a **graph search problem** (directed weighted graph with constraints).  
- Implemented algorithms: **Uniform Cost Search (UCS)**, with variations depending on user priority:
  - `mais_rapido()` → minimizes travel time  
  - `mais_barato()` → minimizes cost  
  - `mais_ecologico()` → minimizes CO₂ emissions  
- Simulation of imprevistos: blocked routes, reduced capacity, delays.  
- Interactive command-line interface to plan journeys and compare results.

## Key Findings
- UCS consistently finds optimal paths under all priorities.  
- Crises/imprevistos (e.g., route blocks) require recalculation and adaptation of paths.  
- Trade-offs between objectives:
  - **Fastest** → favors flights and high-speed trains, but expensive and polluting.  
  - **Cheapest** → favors buses and conventional trains, but longer travel times.  
  - **Greenest** → favors trains/metro, but may increase cost/time.  
- The system demonstrates flexibility and robustness, though real-time data and multi-objective optimization would improve realism.  

## Repository Structure
- `Projeto_FIA.py` → Python implementation (NetworkX + pandas)  
- `jogos.csv` → simulated dataset of matches  
- `rotas.csv` → simulated dataset of transport routes  
- `README.md` → project documentation  

## Authors
- Diana Borges  
- João Duarte  
- [Mª Eduarda Ferreira](https://github.com/Eduarda-Ferreiraa)
- [Rafael Ferreira](https://github.com/RafaMFerreira)
