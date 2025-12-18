---
id: control-systems
title: Chapter 06 Control Systems
sidebar_position: 06
---

# Chapter 7: Control Systems

## Learning Objectives

- Understand fundamental control theory concepts applied to humanoid robotics
- Differentiate between feedforward and feedback control strategies
- Explain model-based and model-free control approaches
- Analyze hierarchical control architectures for complex robotic systems
- Evaluate trade-offs between different control methods for real-time robot operation

## Introduction to Robot Control

Control systems transform high-level intentions into low-level actuator commands that produce desired robot behavior. They bridge the gap between planning and execution, ensuring robots accurately follow trajectories, maintain balance, manipulate objects, and respond to disturbances.

Humanoid robots present particularly challenging control problems due to their high dimensionality, complex dynamics, underactuation during locomotion, and requirements for real-time performance. Effective control systems must handle uncertainty in models, sensor noise, actuator limitations, and environmental variations.

## Fundamental Control Concepts

Control theory provides mathematical frameworks for designing systems that regulate behavior to achieve desired outcomes.

The control loop consists of the plant (the system being controlled), sensors measuring the plant's state, a controller computing control inputs, and actuators applying those inputs. Feedback control uses measurements of current state to adjust control actions. Feedforward control applies pre-computed inputs based on desired trajectories without feedback.

Stability determines whether the system converges to desired states or diverges. Lyapunov stability theory provides mathematical tools for analyzing and guaranteeing stability. Robustness measures how well controllers handle model uncertainties and disturbances.

Performance metrics include tracking accuracy, settling time, overshoot, and energy consumption. Controllers must balance competing objectives like fast response versus smooth motion or accuracy versus robustness.

## PID Control

Proportional-Integral-Derivative (PID) control is the most widely used control algorithm in industrial and robotic applications due to its simplicity and effectiveness.

The proportional term generates control proportional to current error, providing immediate corrective action. The integral term accumulates error over time, eliminating steady-state errors. The derivative term responds to error rate of change, providing damping and anticipatory action.

Tuning PID gains requires balancing responsiveness and stability. Higher proportional gains increase responsiveness but may cause oscillations. Integral action eliminates steady-state errors but can cause overshoot or instability. Derivative action provides damping but amplifies high-frequency noise.

PID controllers are commonly used for joint-level position or velocity control in humanoid robots. However, they do not account for coupling between joints or complex system dynamics, limiting performance for whole-body control.

## Feedforward Control

Feedforward control applies pre-computed inputs based on desired trajectories and system models without relying on feedback.

Inverse dynamics computes the torques required to produce desired accelerations given the robot's dynamics model. For a humanoid robot, this involves computing gravitational, Coriolis, centrifugal, and inertial forces across all joints.

Feedforward control can achieve high performance when accurate models are available, producing smooth, energy-efficient motions. However, it cannot compensate for model errors, disturbances, or unexpected events without feedback.

In practice, feedforward and feedback control are combined. Feedforward provides the bulk of control effort based on planned trajectories while feedback compensates for errors and disturbances. This hybrid approach achieves both accuracy and robustness.

## Model-Based Control

Model-based control explicitly uses mathematical models of robot dynamics to compute control actions.

The equations of motion for a humanoid robot describe how joint torques produce accelerations given the current configuration and velocity. These equations can be derived using Lagrangian or Newton-Euler formulations, accounting for link masses, inertias, and geometries.

Computed torque control (also called inverse dynamics control) uses the dynamics model to linearize and decouple the system. It computes torques that achieve desired joint accelerations as if each joint were an independent double integrator. This approach enables application of linear control theory to nonlinear robotic systems.

Model predictive control (MPC) solves optimization problems over finite time horizons, computing control sequences that optimize objectives while satisfying constraints. MPC can handle constraints on joint limits, torques, and contact forces explicitly. Receding horizon implementation repeatedly solves the optimization problem, updating plans based on current state.

The accuracy of model-based control depends on model fidelity. Errors in link parameters, friction models, or contact dynamics degrade performance. Adaptive control can estimate and compensate for parameter uncertainties online.

## Operational Space Control

Operational space control (also called task space control) specifies desired behaviors in terms of task-relevant coordinates rather than joint coordinates.

For manipulation, tasks might be specified as desired end-effector position and orientation. For locomotion, tasks include desired center of mass trajectory and foot positions. Specifying control objectives in task space is often more intuitive than joint space.

The controller computes joint torques that achieve desired task-space accelerations while accounting for robot dynamics. The Jacobian matrix relates joint velocities to task velocities. The dynamically consistent inverse (also called the operational space inverse) relates task forces to joint torques while accounting for coupling.

Multiple simultaneous tasks can be handled through prioritization. Higher-priority tasks (like maintaining balance) are satisfied exactly while lower-priority tasks (like tracking a hand trajectory) are achieved in the null space of higher-priority tasks. This enables hierarchical control of redundant systems.

## Impedance and Admittance Control

Interaction control regulates the relationship between motion and force, enabling compliant physical interaction.

Impedance control regulates the apparent mechanical impedance relating position and force. It specifies desired stiffness, damping, and inertia characteristics. High impedance (stiff) control maintains positions rigidly. Low impedance (compliant) control allows easy deflection under external forces.

Admittance control regulates the inverse relationship, relating force to motion. It accepts force commands and produces motion responses with specified compliance characteristics.

Variable impedance control dynamically adjusts compliance based on task requirements. During free motion, low impedance enables energy-efficient movement. During contact, higher impedance enables force application. This adaptation improves both performance and safety.

Series elastic actuators physically implement impedance through mechanical springs, providing inherent compliance. Virtual impedance can be implemented through control algorithms using force feedback.

## Force Control

Many manipulation and locomotion tasks require controlling forces rather than just positions.

Direct force control uses force sensors to close feedback loops around desired forces. For contact tasks like grasping, pushing, or leaning, force control ensures appropriate interaction forces without risking damage from excessive force or loss of contact from insufficient force.

Hybrid position/force control simultaneously controls position in some directions and force in others. For example, sliding an object across a surface requires force control normal to the surface and position control tangent to the surface. Selection matrices determine which directions use position versus force control.

Contact-consistent motion planning ensures planned trajectories remain feasible given contact constraints. Complementarity constraints enforce that surfaces can only push (not pull) and cannot interpenetrate. Optimization-based planning incorporates these constraints.

Force-torque sensors at the wrist or ankle provide direct force measurements. Joint torque sensors or motor current sensing enable sensorless force estimation. Contact detection identifies when interactions occur, switching between free-motion and contact control modes.

## Whole-Body Control Frameworks

Humanoid robots require coordinating all degrees of freedom simultaneously while respecting dynamics and constraints.

Whole-body control formulates control problems as optimization problems. Decision variables include joint accelerations or torques. Objectives encode desired task performance, energy minimization, and comfort. Constraints enforce physical limits, contact conditions, and dynamic feasibility.

Quadratic programming (QP) formulations express objectives as quadratic functions and constraints as linear inequalities. Efficient QP solvers enable real-time solution at control frequencies (100-1000 Hz). Hierarchical QP extends this to multiple priority levels, solving a sequence of QP problems.

The whole-body control problem for a walking humanoid might include: (highest priority) maintain balance and foot contact constraints, (medium priority) track desired center of mass and swing foot trajectories, (lower priority) maintain upright torso orientation, and (lowest priority) minimize joint torques.

Whole-body controllers must handle contact switching when feet make and break contact with the ground. Smooth transitions prevent control discontinuities that could destabilize the robot.

## Optimization-Based Control

Optimization provides a powerful framework for computing optimal control policies.

Trajectory optimization computes state and control trajectories that minimize cost functions while satisfying dynamic and constraint equations. Methods include direct collocation, shooting methods, and differential dynamic programming.

Optimal control problems for humanoid walking minimize cost-of-transport while ensuring dynamically feasible trajectories with bounded torques and maintained balance. The resulting trajectories can be tracked by lower-level controllers.

Nonlinear programming solvers like IPOPT or SNOPT handle general nonlinear objectives and constraints. Convex optimization exploits problem structure for guaranteed global optima and faster solving when applicable.

Real-time optimization iteratively solves optimization problems online, adapting to current state and environment. Warm-starting from previous solutions and exploiting sparse problem structure enable real-time performance.

## Robust and Adaptive Control

Real robots face model uncertainties, changing payloads, and unpredictable disturbances requiring robust and adaptive control.

H-infinity control designs controllers that minimize worst-case performance degradation under bounded uncertainties. It provides guaranteed robustness margins but can be conservative.

Sliding mode control drives system state to a manifold where desired behavior is guaranteed, using discontinuous control to reject disturbances. However, control chattering can excite unmodeled dynamics.

Adaptive control estimates unknown parameters online and adjusts control accordingly. Model reference adaptive control (MRAC) adjusts parameters to match a reference model's behavior. Adaptive inverse dynamics control estimates inertial parameters from observed motion.

Learning-based approaches can adapt to systematic model errors, unmodeled dynamics, or changing robot characteristics. Neural networks or Gaussian processes model residual dynamics not captured by nominal models.

## Hierarchical Control Architectures

Complex robotic systems often employ layered control architectures with different time scales and abstractions.

High-level planning operates at slow rates (0.1-1 Hz), generating task plans and waypoints. Mid-level control runs at moderate rates (10-100 Hz), generating trajectories and handling mode transitions. Low-level control executes at fast rates (100-10000 Hz), tracking trajectories and maintaining stability.

This hierarchy separates concerns, making systems easier to design and debug. Higher levels assume lower levels work correctly, providing abstractions that simplify reasoning. Lower levels operate reactively based on feedback without requiring high-level replanning.

Behavior-based architectures implement this hierarchy through layered behaviors. Reflexive layers handle immediate sensorimotor loops. Reactive layers implement basic competencies like obstacle avoidance. Deliberative layers perform planning and reasoning.

The separation is not always strict. Tight coupling between levels may be necessary for highly dynamic tasks. Whole-body optimization approaches blur distinctions between trajectory generation and low-level control.

## Learning-Based Control

Machine learning increasingly complements and replaces traditional control approaches.

Reinforcement learning trains control policies by maximizing cumulative reward through trial and error. Deep reinforcement learning uses neural networks to represent policies or value functions, enabling learning in high-dimensional state and action spaces.

Simulation enables extensive training without risking real hardware. Sim-to-real transfer techniques like domain randomization, system identification, and learning residuals address the reality gap.

Imitation learning bootstraps policies from expert demonstrations. Behavioral cloning directly supervises policy training. Inverse reinforcement learning infers reward functions from demonstrations, enabling generalization beyond demonstrated states.

Model-based reinforcement learning learns dynamics models from data and uses them for planning or policy optimization. This can be more sample-efficient than model-free approaches.

Learning can occur at multiple levels: learning low-level motor primitives, learning task-level policies, or learning meta-policies that adapt to new tasks. End-to-end learning maps directly from high-level inputs to low-level controls.

## Real-Time Control Implementation

Humanoid robots require hard real-time control to maintain stability and safety.

Control loops must execute at consistent rates with bounded latency. Real-time operating systems provide deterministic scheduling and timing guarantees. Priority-based scheduling ensures critical control loops preempt less critical processes.

Efficient algorithms and optimized implementations are essential. Linear algebra libraries exploit vectorization and parallelization. Sparse matrix operations reduce computational costs for large systems. Code profiling identifies and eliminates bottlenecks.

Distributed control architectures spread computation across multiple processors. Joint-level controllers may run on dedicated microcontrollers while whole-body optimization runs on central CPUs or GPUs. Communication protocols must provide low-latency, guaranteed delivery.

Safety mechanisms include watchdog timers detecting control failures, emergency stop procedures, and fallback controllers that maintain safe configurations when primary controllers fail.

## State Estimation for Control

Effective control requires accurate state information, but sensors provide noisy, incomplete, or delayed measurements.

State estimation algorithms combine sensor measurements with dynamics models to estimate full state. Kalman filters provide optimal estimates for linear Gaussian systems. Extended Kalman filters (EKF) handle nonlinear dynamics through linearization. Unscented Kalman filters (UKF) use deterministic sampling for better nonlinear approximation.

Sensor fusion combines proprioceptive, inertial, and exteroceptive sensors. IMUs provide high-rate orientation and acceleration. Joint encoders measure configuration. Vision estimates external states. Fusion provides better estimates than individual sensors.

Contact state estimation determines which parts of the robot touch the environment, critical for locomotion control. Force sensors directly measure contact forces. Contact detection algorithms infer contact from inconsistencies between expected and observed dynamics.

Delays in sensing and actuation affect control stability and performance. Predictive estimation extrapolates state forward to compensate for delays. Control algorithms can incorporate delay models explicitly.

## Safety and Constraint Enforcement

Physical robots must operate safely despite model errors, disturbances, and unexpected situations.

Joint limits constrain angles, velocities, and torques to safe ranges. Constraint enforcement through optimization or saturation prevents unsafe configurations. Collision avoidance generates repulsive forces or constrains motion near obstacles.

Torque limiting prevents excessive forces that could damage mechanisms or cause harm. Current limiting in motor drivers provides hardware-level protection. Software torque limits provide additional safety layers.

Momentum limits bound kinetic energy, ensuring safe impacts if collisions occur. ISO/TS 15066 specifies power and force limits for collaborative robots.

Emergency stops immediately halt motion when safety violations are detected. Soft stops gradually reduce velocity while maintaining control. Hard stops cut power to actuators, relying on mechanical brakes.

## Control for Human-Robot Interaction

Physical human-robot interaction requires specialized control approaches ensuring safety and intuitiveness.

Compliant control reduces apparent inertia and stiffness, allowing humans to easily guide robot motion. Zero-force control minimizes forces against human movement. Gravity compensation offsets robot weight, making manipulation effortless.

Admittance control interprets human applied forces as motion commands. Larger forces command faster motion in the force direction. This provides intuitive physical teaching interfaces.

Lead-through programming allows humans to physically move robots through desired trajectories, recording joint angles for playback. This enables non-expert programming for repetitive tasks.

Intent recognition infers human goals from observed actions or forces, enabling anticipatory assistance. Shared control blends human and autonomous control, with the robot filling in details while the human provides high-level guidance.

## Challenges and Future Directions

Despite progress, control of humanoid robots faces ongoing challenges.

High-dimensional, nonlinear dynamics make model-based control difficult. Model errors and unmodeled effects degrade performance. Computational constraints limit optimization horizon lengths and model complexity.

Contact dynamics introduce discontinuities and complex constraints. Sim-to-real transfer remains challenging for contact-rich tasks. Robustness to diverse disturbances and failure modes requires further improvement.

Future control systems will better integrate learning and classical control, leveraging strengths of both. Foundation models may provide high-level control policies grounded in language and visual understanding. Improved simulation and system identification will enhance model accuracy.

Neuromorphic computing and event-based sensing may enable extremely fast, energy-efficient control loops. Soft robotics approaches may simplify control through mechanical intelligence embedded in materials and structures.

## Key Takeaways

Control systems are the critical link between computational intelligence and physical action in humanoid robots. They transform high-level goals into low-level actuator commands while maintaining stability, tracking accuracy, and safety.

Multiple control paradigms exist from simple PID to sophisticated optimization-based whole-body control. Model-based approaches exploit known dynamics for high performance. Learning-based approaches adapt to unmodeled effects and changing conditions.

Effective control requires tight integration with perception for state estimation and with planning for trajectory generation. Real-time performance, robustness to uncertainty, and safety guarantees are essential for practical deployment.

As control algorithms, sensing, actuation, and computing advance, humanoid robots will achieve more capable, robust, and natural control enabling operation in complex, unstructured human environments.