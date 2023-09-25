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
1. `slip angle` $\beta$, 바퀴가 가리키는 방향과 바퀴가 실제로 이동하는 방향 사이의 각도를 의미한다.
2. C.G에서의 velocity는 $V$로 나타낸다. 

![image](https://github.com/soup1997/Study-Alone/assets/86957779/0232b150-84cd-4557-89ec-e58eb8c5a7f2)


