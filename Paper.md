# 2024-05-23

## [Tire Lateral Force Estimation Using Kalman Filter](https://link.springer.com/article/10.1007/s12239-018-0064-6)

### Introduction

Vehicle stability evaluation has traditionally relied on subjective tests by trained evaluators. Three common parameters that have been widely used by numerous tire-manufacturing companies for indoor tests are three parameters.

* cornering stiffness: $C_\alpha$ 
* lateral stiffness: $K_L$
* distortion stiffness: $K_D$

Theses three tire parameters comprise the standard indices to determine the lateral motion of a tire by providing specific physical meanings of the tire lateral motion. Then, theses parameters can be implemented in a tire relaxation length model. In the aspects of lateral tire force estimation, use of advanced tire relaxation length model can help improve the accuracy of tire lateral force estimatino especially in transient response.

This paper suggests the improved method of **lateral tire force estimation** by applying **modified relaxation length** and **modified cornering stiffness** in the dynamic tire model.

### Planar Full Car Model
3-DoF model of vehicle motion to estimate lateral tire forces

![image](https://github.com/soup1997/Study-Alone/assets/86957779/dd7d75a0-d367-43d5-b6f7-e77ac32c8833)
![image](https://github.com/soup1997/Study-Alone/assets/86957779/fe498a35-9682-4c6e-bcb0-a521acd88e23)
![image](https://github.com/soup1997/Study-Alone/assets/86957779/bed08ed0-7ce6-4e16-b724-94c9db5c72c4)

Where $V_x,V_y,\gamma, m, I_z, \delta_1, \delta_2, t, l_f, l_r$ are the longitudinal velocity, lateral velocity, yaw rate, vehicle mass, moment of inertia about yaw axis, left wheel steering angle, right wheel steering angle, half of track width, distance from front axle to the **CG** and distance from rear axle to the **CG**

$F_x, F_y$ are longitudinal tire force and lateral tire force followed by subscripts $fl, fr, rl, rr$ representing front left, front right, rear left, rear right, respectively. $C_{av}$ is the lumped parameter to represent the drag resistance, which is expressed as follows:

![image](https://github.com/soup1997/Study-Alone/assets/86957779/4ce81683-63cb-42d1-a04b-2218ef210293)

Where $\rho_{air}, C_d, A$ are density of air, coefficient of air drag and front corss sectional area, respectively.

Front and rear slip angle at each wheel are represented as follows:

![image](https://github.com/soup1997/Study-Alone/assets/86957779/0a9e4e45-26da-4e75-9abb-4ec9cd366161)

Where $\phi, \epsilon_f, \epsilon_r$ are roll angle, front roll steer compliance, and rear roll steer compliance, respectively.

### Vertical Load Calculation
Lateral tire force is influenced by **load transfer** during cornering. The amount of transfer is determined by the vehicle geometry, stiffness of the suspension, and the sprint rate of the tires. The model calculates vertical load changes to improve the accuracy of lateral tire force estimation.

![image](https://github.com/soup1997/Study-Alone/assets/86957779/44545cab-d999-40ec-aa81-1d3e0a08d2fa)

Couplings between the **vertical load** and **lateral force** are describes as follows:

![image](https://github.com/soup1997/Study-Alone/assets/86957779/19fceeae-0588-4745-9865-538d29479ce8)

Where $l, h_{cg}, a_x, a_y, g, c_{\phi f}, c_{\phi r}, h_r$ are the wheel base length, height from ground to **CG**, longitudinal acceleration, lateral acceleration, graviational acceleration, front roll stiffness, rear roll stiffness, and distance from CG to roll axis, respectively.


### Wheel Dynamics Model
Wheel dynamics can be dereived as:

![image](https://github.com/soup1997/Study-Alone/assets/86957779/14b1e567-f81b-4aeb-ba47-1018998d3ecc)

Where $\omega_i, I_w, T_{di}, T_{bi}, R_e, F_{xi}, R_r$ are the wheel angular velocity, wheel moment of inertia, driving torque, braking torque, effective radius, longitudinal force, and rolling resistance coefficient, respectively

### Output Shaft Torque Dynamics Model
The information of driving torque transffered from the engine is essential. To consider dynamic model responses such as torque converter slip and transmission gear shifting event, torque observer can be designed using engine toque and other vehicle data from CAN signal. Here output shaft torque is divided into load torque and inertia torque, and inertia torque is expressed by considering drivetrain as a lumped mass as delineated below:

![image](https://github.com/soup1997/Study-Alone/assets/86957779/c4907115-fb93-4979-a337-031508ea94cf)

![image](https://github.com/soup1997/Study-Alone/assets/86957779/79b3d127-8670-47ac-8087-15e2895bee14)

Where $T_0$ and $J_v$ are the output shaft torque and lumped moment of inertia. Here, Equations (11) and (12) apply to front wheel drive type.

### Tire Dynamics for Vehicle Model Integration
By negelecting longitudinal force, the simplified nonlinear lateral force is given by:

![image](https://github.com/soup1997/Study-Alone/assets/86957779/2f28370a-9cc5-4389-b383-ccfcfb18c429)

where $C_{yi}$ is the cornering stiffness at each tire position. Here, $f(\lambda_i)$ is expressed as follows:

![image](https://github.com/soup1997/Study-Alone/assets/86957779/52a49bfc-30df-4a21-8ba2-9c3a83dbdfd6)

Here, $\mu$ is the road friction coefficient. In this paper, the nominal $\mu$ is assumed as 0.9 to represent a nominal high mu surface.

### Weight Shifting Effect in Cornering Stiffness
Cornering stiffness varies with vertical load changes during maneuvers like lane changes. An empirical model is used to reconstruct cornering stiffness, improving lateral force accuracy. The cornering stiffness from the simple empirical lateral tire force model that includes both weight shifting and side slip angle term given by:

![image](https://github.com/soup1997/Study-Alone/assets/86957779/3d5a58ae-1881-43dd-aea1-e854309136cc)

Where $C_1, C_2$ are the cornering stiffness relation coefficients and $F_{z,n}, \Delta F_z$ are the static vertical load and the difference between dynamic vertical load that includes vehicle acceleration and static vertical load. To improce the accuracy of the lateral foce, adjustment factors, $k_1$ and $k_2$, are applied to the cornering stiffness equation. Theses values can be changed according to the test tire characteristics. From the equation (16), following modified cornering stiffness $C_y$ is adopted in this study:

![image](https://github.com/soup1997/Study-Alone/assets/86957779/c2e9163a-e101-4f63-acdf-132c76b9353c)

### Dynamic Tire Model
A first-order dynamic model representing the lagged behavior of lateral tire force is used. The model includes a modified relaxation length for better estimation accuracy.

![image](https://github.com/soup1997/Study-Alone/assets/86957779/7145e38c-0094-4fde-a6b2-47db77dfb173)

### Modified relaxation length model

![image](https://github.com/soup1997/Study-Alone/assets/86957779/11768a9f-0ced-4b3c-aea9-0ebd14efa99f)

Where $C_\alpha$ is exactly same as $C_1F_{z, n}$ and $K_L$is lateral stiffness. However, relaxation length model can be further elaborated through considering three tire characteristics parameters as follows:

![image](https://github.com/soup1997/Study-Alone/assets/86957779/9987e5db-b4a0-4afa-9a12-a9a465a64f5b)

Where $K_D$ is distortion stiffness. This study suggets the improved tire force estimation by applying modified relaxation length model. Experiment result of indoor testing machine is used as nominal values of $C_\alpha, K_L, K_D$.

Where $\sigma$ is the relaxation length discussed below

### Estimator Design

![image](https://github.com/soup1997/Study-Alone/assets/86957779/ac0e0501-514f-4a8d-8424-720db16ea5e5)

![image](https://github.com/soup1997/Study-Alone/assets/86957779/8a680f80-d6e6-40b0-abe7-354caf2fda33)

![image](https://github.com/soup1997/Study-Alone/assets/86957779/fc4632b3-d0e1-4573-a878-d21ed07db844)

![image](https://github.com/soup1997/Study-Alone/assets/86957779/7a07f53c-f1a8-40c5-800a-fa1c2dd5a1fc)

![image](https://github.com/soup1997/Study-Alone/assets/86957779/65ae5bdf-d673-4c03-ae5c-0364b60795b7)

![image](https://github.com/soup1997/Study-Alone/assets/86957779/fc49a682-9d9e-4594-a5a2-4db3a56e274f)

![image](https://github.com/soup1997/Study-Alone/assets/86957779/b0d5b5a0-583d-4f36-828a-5b1b5c1c1d70)

![image](https://github.com/soup1997/Study-Alone/assets/86957779/2d76a395-d080-4681-82f7-8edad6889735)
