# 2024-05-23

## Tire Lateral Force Estimation Using Kalman Filter

**Eunjae Lee¹, Hojin Jung², and Seibum Choi²***

1. Hankook Tire R&D Center, Daejeon, Korea
2. Mechanical Engineering Department, KAIST, Daejeon, Korea

(Received 26 July 2017; Revised 28 November 2017; Accepted 4 December 2017)

### Abstract

Lateral tire force is a fundamental factor in vehicle stability analysis. Although various methods have been used to measure these forces, real vehicle tests are indispensable due to the limitations of indoor tire force measurement systems. This paper proposes a nonlinear planar full car model combined with a tire model to estimate individual tire lateral forces using a discrete-time extended Kalman-Bucy filter (EKBF).

### Keywords

Kalman filter, Relaxation length, Tire force estimation, Planar full car model, Cornering stiffness model

### Introduction

Vehicle stability evaluation has traditionally relied on subjective tests by trained evaluators. However, to analyze these results quantitatively, various objective test methods and parameters have been developed. Despite these advancements, identifying which axle lacks tire grip in specific situations remains challenging. Indoor tire measurement systems cannot replicate real road conditions, necessitating costly real vehicle tests. This paper aims to reduce these costs by designing a tire force estimator.

### Planar Full Car Model

The study uses a three-degree-of-freedom model of vehicle motion to estimate lateral tire forces. This model, widely used for describing vehicle lateral dynamics, includes equations of motion incorporating longitudinal velocity, lateral velocity, yaw rate, vehicle mass, and other relevant parameters.

### Vertical Load Calculation

Lateral tire force is influenced by load transfer during cornering. The model calculates vertical load changes to improve the accuracy of lateral tire force estimation.

### Tire Dynamics for Vehicle Model Integration

The tire model includes a modified cornering stiffness that accounts for weight shifting and slip angle. This model helps in accurately representing the tire-road interaction.

### Weight Shifting Effect in Cornering Stiffness

Cornering stiffness varies with vertical load changes during maneuvers like lane changes. An empirical model is used to reconstruct cornering stiffness, improving lateral force accuracy.

### Dynamic Tire Model

A first-order dynamic model representing the lagged behavior of lateral tire force is used. The model includes a modified relaxation length for better estimation accuracy.

### Key Equations

1. **Lateral Force Model:**

    \[
    F_{y} = C_{\alpha} \alpha
    \]

    where \( F_{y} \) is the lateral force, \( C_{\alpha} \) is the cornering stiffness, and \( \alpha \) is the slip angle.

2. **Dynamic Model:**

    \[
    \frac{dF_{y}}{dt} = -\frac{F_{y}}{\lambda} + C_{\alpha} \frac{v_{y}}{v_{x}}
    \]

    where \( \lambda \) is the relaxation length, \( v_{y} \) is the lateral velocity, and \( v_{x} \) is the longitudinal velocity.

## Estimator Design

The paper reviews various tire force estimation methods, concluding that the Kalman filter, particularly the extended Kalman-Bucy filter (EKBF), is advantageous due to its robustness against parameter uncertainties.

### EKBF Design for State Estimation of Nonlinear Model

By integrating various dynamic equations, the state-space form of the full car vehicle dynamic model is obtained. The state vector includes longitudinal velocity, lateral velocity, yaw rate, wheel angular velocities, and tire forces.

### State-Space Representation:

1. **State Equation:**

    \[
    \dot{x} = f(x, u) + w
    \]

    where \( x \) is the state vector, \( u \) is the input vector, and \( w \) is the process noise.

2. **Measurement Equation:**

    \[
    y = h(x) + v
    \]

    where \( y \) is the measurement vector and \( v \) is the measurement noise.

### Experimental Results

The proposed estimator was validated by comparing estimated lateral tire forces with real measurements from a test vehicle equipped with a steering robot and dynamic motion sensors. The results showed that the estimator is effective, even in highly transient maneuvers like double lane changes.

### Conclusion

This paper presents a method for estimating tire forces at all wheel positions using an eleven-degree-of-freedom vehicle model. The modified tire relaxation length and cornering stiffness models improved the estimation accuracy for severe transient maneuvers. The EKBF-based estimator showed accurate performance in experimental tests, aiding vehicle and tire design engineers in improving chassis control systems.



