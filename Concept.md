# Homogeneous Coordinate (동차 좌표계)
* n차원의 좌표를 n+1개의 좌표로 나타내는 것
* 좌측은 `Homogeneous coordinate` 우측은 `Cartesian(Euclidean) coordinate`을 의미한다.

$$X=
\begin{bmatrix}
u\\
v\\
w 
\end{bmatrix} 
= w\begin{bmatrix}
x\\
y\\
1
\end{bmatrix}
= \begin{bmatrix}
x\\
y\\
1
\end{bmatrix} 
\Leftrightarrow 
X = \begin{bmatrix} 
x\\ 
y \end{bmatrix}$$

* 3차원에서의 회전행렬(Rotation matrix)와 평행 이동행렬(translation matrix) 다음과 같이 정의된다.  
 
 $$R^{3D}(w, \phi, \kappa)=R_z^{3D}(\kappa)R_y^{3D}(\phi)R_x^{3D}(w)$$

$$t=
\begin{bmatrix}
t_x\\
t_y\\
t_z\end{bmatrix}$$

* 따라서 3차원에서의 최종적으로 물체의 회전과 이동을 한번에 표현하는 homogeneous transformation matrix는 다음과 같다.   

$$M=
\lambda
\begin{bmatrix}
R & t\\
0^T & 1
\end{bmatrix}$$

# 3D Rotation Matrix
3D rotation matrices can be obtainded from these three using matrix multiplication. a roation whose yaw, pitch, and roll angles are $\alpha, \beta$ and 
$\gamma$ respectively. 

<div align='center'>

![image](https://user-images.githubusercontent.com/86957779/229416315-b7e5a595-3f3a-4bd5-af54-29906cd541cd.png)

</div>
