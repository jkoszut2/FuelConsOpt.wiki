Welcome to the wiki for the `FuelConsOpt` repo!

This project consists of a straight line acceleration simulator which calculates the time and fuel consumption required to traverse a fixed distance for a given engine torque map and fuel consumption map amongst other parameters such as transmission gear ratios. Advanced functionality includes the implementation of dynamic programming to find the optimal tradeoff between lap time and fuel consumption (or CO2 emissions) for the FSAE endurance and efficiency events, using historical competition data.

Acceleration and Fuel Consumption Simulation

<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_accel_sim.png" alt="Acceleration Sim Example" width="750"/>  

Optimal Trajectory Generation via Dynamic Programming

<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprog1.png" alt="Acceleration Sim Example" width="750"/>

The examples below compare the actual time and fuel consumption trajectories to the boundary cases when the input is saturated, i.e., the input is 0 or 0.4. This input in this case refers to the enleanment of the normalized air-fuel ratio (commonly referred to as lambda). Nominal operation is near a lambda of 1 so an enleanment of 0.4 gives an almost (1-(1/1.4)~=0.3) 30% decrease in fuel consumption and CO2 emissions. This is validated by the dashed black boundary in the figure on the right-half side below. The boundary shows a fuel consumption of almost 12 grams with no enleanment and around 8.5 grams with maximum enleanment. 1-(8.5/12) is just about 0.3, lining up with expectations!

<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprog2.png" alt="Acceleration Sim Example" width="350"/>
<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprog3.png" alt="Acceleration Sim Example" width="350"/>  

Application to FSAE Endurance and Efficiency Events

The examples below **do not** use a terminal cost. This assumes that the braking point stays the same regardless of final end-of-straight (EOS) velocity.

<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprogparallelized1.png" alt="Acceleration Sim Example" width="500"/>
<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprogparallelized2.png" alt="Acceleration Sim Example" width="500"/>

The examples below **do** use a terminal cost. A terminal cost in this context accounts for the fact that a lower EOS velocity pushes the braking point later into the path which requires keeping the fuel flowing through the engine for a little longer than if the braking point was not pushed back. A higher final velocity (achieved by using smaller input) is expected when adding a terminal cost. Including the terminal cost is assumed to be a more realistic representation of the situation.

<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprogparallelized_nonzerocosttogo1.png" alt="Acceleration Sim Example" width="500"/>
<img src="https://github.com/jkoszut2/FuelConsSim2/blob/main/wiki/ex_dynprogparallelized_nonzerocosttogo2.png" alt="Acceleration Sim Example" width="500"/>
