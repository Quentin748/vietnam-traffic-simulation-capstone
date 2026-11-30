# Vietnam Traffic Simulation Capstone
Modelling and improving traffic flow at a congested intersection in Ho Chi Minh City using SUMO (Simulation of Urban MObility).
## Overview
Saigon's intersections are dominated by motorbikes, which makes congestion hard to model and hard to fix. This project measures real traffic at one intersection, builds a simulation of its current layout, and tests changes to see how much they cut waiting time and queue length.
**Chosen intersection:** [name, district, HCMC]
## Research Question
How much can [signal timing changes / a roundabout / a motorbike-specific lane] reduce average wait time and queue length at [intersection name]?
## Method
1. **Select** one congested or flooded intersection in Vietnam.
2. **Count** traffic by vehicle type (motorbikes, cars, buses, trucks) for 30–60 minutes at peak and off-peak times.
3. **Model** the current layout in SUMO and calibrate it against the counts.
4. **Test** improvements: signal timing changes, a roundabout, and a motorbike-specific lane.
5. **Compare** before and after: average wait time and queue length.
6. **Extension:** 3D visualisation of the simulation.
