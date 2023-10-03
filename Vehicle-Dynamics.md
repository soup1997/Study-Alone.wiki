# Motion of a Rigid Body on a Plane Surface
![image](https://github.com/soup1997/Study-Alone/assets/86957779/8744ede1-9a0c-4c06-99fc-63b69641dd3a)

|Coordinates|표기1|설명1|표기2|설명2| 
|------|---|---|---|---|
|Body fixed|$x$|longitudinal position|$u$|longitudinal velocity|
|Body fixed|$y$|lateral position|$v$|lateral velocity|
|Body fixed|$z$|vertical position|$w$|vertical velocity|
|Body fixed|$p$|vertical position|$\phi$|roll angle|
|Body fixed|$q$|vertical position|$\theta$|pitch angle|
|Body fixed|$r$|vertical position|$\psi$|yaw angle|
|Earth fixed|$X$|longitudinal position|$U$|longitudinal velocity|
|Earth fixed|$Y$|lateral position|$V$|lateral velocity|
|Earth fixed|$Z$|vertical position|$W$|vertical velocity|

## Coordinate Transformation
earth-fixed와 body-fixed 좌표계의 관계는 3개의 rotation term과 1개의 translation term으로 구성되어 있다.\
일반적으로 rotation term의 경우 Z(yaw), Y(pitch), X(roll) 축의 회전순서를 고려한다.

![image](https://github.com/soup1997/Study-Alone/assets/86957779/161fa9e7-6642-4cb8-bfb6-b76282e200d8)|![image](https://github.com/soup1997/Study-Alone/assets/86957779/c6507581-2ee7-436a-b077-46fba64df5b8)
---|---|

# Kinematics of Lateral Vehcicle Motion
kinematic model이란 motion의 영향을 주는 force를 고려하지 않은 채 오직 차량의 linkage(구조)만을 가지고 해석하는 방법이다.따라서 단순히 기하학적 관계만이 해당 시스템을 대표하는 것으로 말할 수 있다.\
lateral motion에서의 해석을 쉽게 하기 위해 사용되는 대표적인 model은 `bicycle model`이며 다음과 같은 특징을 가지고 있다.

1. 좌/우측 전/후륜은 각각 point A, B에서의 하나의 바퀴로 표현된다.
2. 전/후륜 모두 조향이 가능하다는 가정을 전제로 한다.
3. 차량이 평면에서의 움직임만을 가지고 있다고 가정한다. 

이와 더불어 추가적으로 고려해야 할 사항은 다음과 같다.
1. slip angle, $\beta$는 C.G에서 이동하는 속도와 차량이 향한 방향 사이의 각도를 의미한다.
2. C.G에서의 velocity는 $V$로 나타낸다. 
3. $O$는 각 바퀴의 수직방향으로 그려지는 직선 $\overline{AO}$, $\overline{BO}$의 교차점이다.
4. $R$은 차량의 경로의 반지름을 의미한다. $\overline{OC}$로 나타낸다. 또한 C.G에서의 velocity $V$는 이에 수직이다.

![image](https://github.com/soup1997/Study-Alone/assets/86957779/0232b150-84cd-4557-89ec-e58eb8c5a7f2)

위의 그림과 기하학적 관계를 이용하여 yaw rate를 구하는 방법은 다음과 같다.

1. 삼각형 OCA에 사인 법칙을 적용한다.\
![image](https://github.com/soup1997/Study-Alone/assets/86957779/3fef549b-2e11-4378-b984-893225c941c4)

2. 삼각형 OCB에 사인 법칙을 적용한다.\
![image](https://github.com/soup1997/Study-Alone/assets/86957779/a88ed1f7-d9ba-4d18-bd70-b31abeefabbd)

3. 각각 1번 2번식에 $\frac{l_f}{cos(\delta_f)}$ 항을 곱한다.

4. 최종적으로 전개되는 식은 다음과 같다.

![image](https://github.com/soup1997/Study-Alone/assets/86957779/3b171349-c8fb-46ab-8186-1c2efc36da21) | ![image](https://github.com/soup1997/Study-Alone/assets/86957779/e0de1210-6c80-4f17-9c0d-4ab36d6c3619)
---|---|

5. 위의 식을 합하면 다음과 같은 결과를 얻을 수 있다.\
![image](https://github.com/soup1997/Study-Alone/assets/86957779/3ee9eea6-16ba-4bdf-b3a8-6fba45bea522)

6. 차량의 경로의 반지름 $R$은 낮은 속도로 인해 천천히 변한다고 가정할때 이에 따라 차량의 회전 변화율인 yaw rate는 차량의 각속도와 동일해야한다.
* $\dot{X} = Vcos(\psi+\beta)$
* $\dot{Y} = Vsinb(\psi+\beta)$
* $\dot{\psi}=\frac{V}{R}=\frac{Vcos(\beta)}{l_f+l_r}(tan(\delta_f)-tan(\delta_r))$

결론적으로 $\beta,\delta_f,\delta_r$ 총 3개의 input을 통해 차량의 yaw rate를 구할 수 있다. 
추가적으로 3번째 yaw rate에 관한 식을 변형하면 slip angle $\beta$를 얻을 수 있다.
* $\beta=tan^-1(\frac{l_ftan(\delta_r)+l_rtan(\delta_f)}{l_f+l_r})$ 
# Bicycle Model of Lateral Vehicle Dynamics
