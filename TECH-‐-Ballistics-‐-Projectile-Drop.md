The goal of this page is to provide a basic overview and some useful material for understanding and predicting projectile trajectory in ArmA.

## Premise
Projectiles in ArmA rely on a number of different mechanism to simulate a round's trajectory. While there are smaller effects to consider, the largest contributors to how a bullet flies in ArmA are gravity and aerodynamic drag. Gravity is given as a static value across all terrains, while drag appears to be simulated as a force (similar to a [Stokes' Law](https://en.wikipedia.org/wiki/Stokes%27_law)). Both can be modeled using a simple backward difference equation for velocity, $$V$$, and position, $$P$$. When attempting to understand these equations, it is important to know that each value is calculated based on previous values, specifically the $n^{th}$ value will be based on the previous ($n-1$) value. This is not specifically how ArmA models it, but rather a close approximate to provide a frame of reference, and more importantly, a method to check projectile trajectories.

## Model
This model is based on descriptions given in [BI studio link that is down] and [link I need to find from VBS wiki]. As mentioned before, the model is not fully accurate but a close approximation. The model is simulated using the following equations.

$$P = \left[P_x,\ P_y,\ P_z\right],\ \ \ \ V = \left[V_x,\ V_y,\ V_z\right]$$

$$V_{mag} = \sqrt{v_x(n-1)^2+v_y(n-1)^2+v_z(n-1)^2}$$

$$V_x(n) = V_x(n-1) - \mu V_{mag} v_x(n-1) dT$$

$$V_y(n) = V_y(n-1) - \mu V_{mag} v_y(n-1) dT$$

$$V_z(n) = V_z(n-1) - \left[a_g+ \mu V_{mag} v_y(n-1)\right] dT$$

$$P_x(n) = P_x(n-1) + \left(V_x(n) + V_x(n-1)\right) dT$$

$$P_y(n) = P_y(n-1) + \left(V_y(n) + V_y(n-1)\right) dT$$

$$P_z(n) = P_z(n-1) + \left(V_z(n) + V_z(n-1)\right) dT$$

where $\mu$ is a value of air friction given given per projectile, $a_g$ is gravity (9.80665 $$\frac{m}{s^2}$$), and $dT$ is the simulation time step. While there is some amount of error, the accuracy is more than sufficient for purposes where this may be useful, see the two figures below.

![plot1](https://github.com/user-attachments/assets/38bcd25a-8357-4330-994f-65116eb50c88)
Figure 1. Comparison between a projectile simulated using the above equations and shoot in ArmA.
![plot0](https://github.com/user-attachments/assets/a02b15cc-c8d6-4677-afc8-94ff5baf66a9)
Figure 2. Trajectory and velocity error of a projectile compared between ArmA and the set of equations above.

## Useful Material
[Bullet trajectory logger mission file](https://github.com/user-attachments/files/18725875/BulletTrajectoryLogger.zip)

[Excel projectile sim file](https://github.com/user-attachments/files/18725876/projectileSim_sanitized.xlsx)

## TODO finish on-screen drawing as rounds cross certain distances.