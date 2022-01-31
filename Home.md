Welcome to the FuelConsSim2 wiki!

This repository includes a straight line acceleration simulator which can calculate the time and fuel consumption required to traverse a fixed distance for a given engine torque map and fuel consumption map, amongst other parameters such as transmission gear ratios. More advanced functionality includes the implementation of dynamic programming to find the optimal tradeoff between lap time and fuel consumption for the FSAE endurance and efficiency events, using past competition data.

Acceleration and Fuel Consumption Simulation

<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_accel_sim.png" alt="Acceleration Sim Example" width="750"/>  

Optimal Trajectory Generation via Dynamic Programming

<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprog1.png" alt="Acceleration Sim Example" width="750"/>
<br/>
The examples below compare the actual time and fuel consumption trajectories to the boundary cases when the input is saturated, i.e., the input is 0 or 0.4.
<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprog2.png" alt="Acceleration Sim Example" width="350"/>
<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprog3.png" alt="Acceleration Sim Example" width="350"/>  

Application to FSAE Endurance and Efficiency Events

The examples below **do not** use a terminal cost.

<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprogparallelized1.png" alt="Acceleration Sim Example" width="500"/>
<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprogparallelized2.png" alt="Acceleration Sim Example" width="500"/>

The examples below **do** use a terminal cost. A higher final velocity (achieved by using smaller input) is expected when using a terminal cost.

<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprogparallelized_nonzerocosttogo1.png" alt="Acceleration Sim Example" width="500"/>
<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprogparallelized_nonzerocosttogo2.png" alt="Acceleration Sim Example" width="500"/>
