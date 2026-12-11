# Hamburg Route Optimization and Scheduling System

### Using Data Analytics and Optimization Algorithms to Minimize Travel Time and Maximize Daily Operational Efficiency

## Project Overview

This project develops a data-driven route optimization and scheduling system designed to improve daily field service operations in Hamburg, Germany.

The solution uses route optimization algorithms to determine efficient customer visit sequences, reduce driving distance and travel time, and evaluate whether daily customer schedules are operationally feasible.

The project combines Python analytics, Google OR-Tools, Streamlit, OSRM routing data, and Microsoft Power BI.

## Business Problem

Field service operations often involve multiple customer visits within limited working hours. Inefficient route planning can increase travel costs, reduce productivity, and make daily schedules difficult to complete.

This project addresses these challenges by comparing route optimization algorithms and evaluating their operational impact.

## Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- Google OR-Tools
- OSRM Routing API
- Geopy and Nominatim
- Streamlit
- Folium
- Microsoft Power BI

## Optimization Algorithms

Four approaches were evaluated:

1. Baseline Route
2. Nearest Neighbor
3. Nearest Neighbor with 2-opt
4. Google OR-Tools

## Key Results

The Google OR-Tools solution achieved the best results among the tested approaches.

| Performance Metric | Baseline | Google OR-Tools |
|---|---:|---:|
| Driving Distance | 50.60 km | 31.18 km |
| Driving Time | 91.58 min | 58.01 min |

**Key improvements:**
- 38.38% reduction in driving distance.
- 36.66% reduction in driving time.
- 19.42 km distance saved.
- 33.57 minutes of driving time saved.

## Schedule Feasibility

The project also evaluates whether the optimized route can be completed within the defined working schedule.

The analysis identified a scheduling constraint:

- Working day: 08:00–16:30
- Available working time: 510 minutes
- Customer service time: 525 minutes
- Optimized driving time: 58.01 minutes
- Lunch break: 30 minutes
- Total required time: 613.01 minutes
- Schedule overrun: 103.01 minutes

Although route optimization significantly improves transportation efficiency, the original workload remains infeasible within the defined working day.

## Interactive Streamlit Application

The application provides functionality for:

- Customer location management.
- Customer address validation.
- Duplicate customer prevention.
- Route optimization.
- Optimization objective selection.
- Interactive route visualization.
- Working schedule configuration.
- Service duration management.
- Schedule feasibility evaluation.

## Power BI Dashboard

The Power BI dashboard presents the project's findings across three pages:

1. Executive Overview
2. Schedule Feasibility
3. Business Insights and Recommendations

## Project Scope

The initial analytical evaluation covers one depot and ten customer locations in Hamburg.

The solution is designed as a prototype that demonstrates how route optimization and operational scheduling analytics can support field service planning.

## Limitations

- Travel times are based on OSRM routing estimates rather than live traffic.
- Some geocoded locations are approximate.
- The initial optimization evaluates one vehicle and ten customers.
- The scheduling analysis does not implement full appointment time windows.

## Business Value

The project demonstrates how optimization algorithms and data visualization can support better operational decisions by reducing travel requirements, improving route efficiency, and identifying scheduling constraints.

## Author

Developed as a Data Analytics and Operations Optimization portfolio project.
