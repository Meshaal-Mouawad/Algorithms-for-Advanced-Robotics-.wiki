# Path Planning of Robots
* Path planning (motion planning) of mobile robots aims to generate an optimal path from a starting position to a destination within its environment including static and dynamic environments.

*Depending on its nature, it is classified into offline and online planning:*
 * Offline path planning: determines the trajectories when the obstacles are stationary.
 * Online path planning: deals with an environment accommodating dynamic obstacles.

# Path planning VS. Trajectory planning
Path planning algorithms generate a geometric path, from an initial to a final point, passing through pre-defined via-points, either in the joint space or in the operating space of the robot, while trajectory planning algorithms take a given geometric path and endow it with the time information. Trajectory planning algorithms are crucial in Robotics, because defining the times of passage at the via-points influences not only the kinematic properties of the motion, but also the dynamic ones. Namely, the inertial forces (and torques), to which the robot is subjected, depend on the accelerations along the trajectory, while the vibrations of its mechanical structure are basically determined by the values of the jerk (i.e. the derivative of the acceleration). 
# Path planning algorithms
Path planning algorithms are usually divided according to the methodologies used to generate the geometric path, namely:
* roadmap techniques
* cell decomposition algorithms
* artificial potential methods.

# trajectory planning algorithms
The algorithms for trajectory planning are usually named by the function that is optimized, namely:
* minimum time
* minimum energy
* minimum jerk

*Path Planning and Trajectory Planning Algorithms: A General Overview*, Authors: Alessandro Gasparetto, Paolo Boscariol, Albano Lanzutti, Renato Vidoni, Publisher: Springer International Publishing