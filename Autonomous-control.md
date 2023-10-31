There are several steps to autonomous control with a model whilst not going full state-space control:
1. Localisation 
   - Process of finding the state of the robot (robot pose, in x, y, z, theta, phi, gamma) or system (system pose in x,y,z, theta, phi, gamma)
2. Path planning 
   - Process of drawing a constrained line to travel the wanted space (terrain, maze, arm angles, etc)
       - Typical curves: hermite splines, Cubic hermite splines allows for C1 continuity, Quintic hermite splines allow for C2 continuity
3. Trajectory Generation
   - Process of generating a parameterized vector/array/list/lookup table (it can also be done in real-time), where we plan with time the states needed for control with respect to time. For example for a 1d arm: theta, omega, omega_dot. For example for a differential drive: position, linear velocity, linear acceleration, yaw angle, angular velocity, angular acceleration.
   - This process takes into account the kinematics of the system
       - Ex: for a differential drive, your max linear velocity depends on your angular velocity and vice versa. Think about it, you cannot go full speed forward whilst turning at the maximum angular velocity at the same time. You can either turn at full angular velocity, or move at maximum linear velocity. 
   - This process requires a motion profile, which is an arbitrary definition for the velocity limit of our system. Although it is arbitrary, it still needs to not exceed the physical limits of the actual robot. 
       - A typical profile is known as the trapezoid profile, where a V_max (also called cruise velocity V_cruise) and A is defined. A being the constant acceleration.
       - Another one is known as a s-curve profile, where V_max is defined, A_max is defined, and J is defined. A_max is the maximum acceleration. J is the maximum Jerk (d^3x/dt^3, dA/dt). This leads to a smoother velocity at the cost of more complex computations.
![image](https://github.com/mcgill-robotics/rover/assets/20101307/b755e583-1004-42e2-86a2-1c49552c82e2)

(https://file.tavsys.net/control/controls-engineering-in-frc.pdf, p.238)

4. Trajectory Following:
- This process takes the trajectory and feeds it in a control system.
- Control system is the glue that translates Software data to physical results
- This part is more for embedded part.
- Use of Traditional control method (Model-free) PID, Feed-forward controllers, or Model-based control methods (state-space, LQR) to make the physical robot do want we want it to do accurately and efficiently (These controllers should have a seperate wiki section)
- There are many strategies, none are perfect, many are bad (ex: D controller)
- We feeding the vector/array/list/lookup table of the trajectory to the controller.
[block diagram of a control system is here]


In a simpler way:
1. We find out where we are to make a **configuration space** (not detailed, that's just the vocabulary word in robotics)
2. We draw a line (in **configuration space**) based on where we want to go (has physical meaning, no kinematic meaning) to make a **Path**
3. We apply kinematics to the line (has physical meaning, has kinematic meaning) to **Trajectory**
4. We take the **Trajectory** and feed it in the control system to make it happen in real life

Footnote: Why do all of this if we can just use a Position PID?
1. Position PID is a 1D version of these four steps, and the path drawn is a straight line since we're in 1D space
2. In position PID, there is a problem where the output of the PID might exceed the capabilities of the system (control command), and this can leads to issues such as integral windup. ex: the error makes the PID output a control command of 100m/s, but the system can only physically output 5m/s. The trajectory generation allows us to address this issue since we can limit max_vel and acceleration to something reasonable, or to barely under the physical limitations of the real system. In other words, with trajectory generation, we take into account the real kinematics of the system.
3. We lose control over velocity => we lose control over acceleration. Depending on the PID gains, in position control, a sudden error may lead to super fast acceleration of the system (thus dangerous forces), which is not only dangerous, but also can lead to imprecision, due to physical dynamics (ex: air resistance, wheel slippage, friction, etc.) 
4. Position PID works best for linear system (a system where the forces are constant is rough definition), and for small errors