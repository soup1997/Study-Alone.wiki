# Linear Algebra
SLAM에서 접할 수 있는 선형대수 문제에는 크게 비동차 시스템(`Non-honomegenous`), 동차 시스템(`Homogeneous`)이 존재한다.

## Non-homogeneous system ($Ax = b$)

![image](https://github.com/soup1997/Study-Alone/assets/86957779/4a6700f6-27ee-4e67-a9f2-36126ca1fa2d)

모르는 미지수를 $x$로 표시하고 어떤 현상이나 문제에 대해 관찰이나 측정으로부터 얻은 우리가 알고 있는 정보 행렬 $A$와 벡터 $b$로 표시한다.
행렬 A의 모양에 따라 3가지 경우로 나뉠 수 있다.

1. squared(full rank, $x=A^{-1}b$)\
행렬 $A$가 정방행렬이며 `Full rank`(선형독립인 행벡터의 갯수가 행렬의 행의 갯수와 동일) 가장 기본적인 경우를 의미하고 유일해가 존재하는 경우이다. 간단하게 행렬 $A$의 역행렬을 구하여 $x$를 구할 수 있다.

2. overdetermined ($x^*=argmin||Ax-b||$)\
행렬 A의 행의 크기가 열의 크기보다 큰 경우를 의미하며, 실제 세계에서 자주 발생하는 일반적인 경우이다. 모든 단서를 만족시키는 정확한 solution이 존재하지 않으며 
$Ax-b=0$의 근사해를 찾는 최소 자승 문제(`least-squares`)로 변경할 수 있다.

3. underdetermined\
행렬 A의 행의 크기가 열의 크기보다 작은 경우를 의미, 미지수의 개수가 단서의 개수보다 많은 경우이며 무한히 많은 해가 존재하거나 이 시스템을 만족시키는 해가 존재하지 않을 수 있다.

## Homogeneous system ($Ax = 0$)
영벡터가 아니면서 위의 수식을 만족시키를 벡터 $x$를 찾는 것이 목적이고 그러한 조건을 만족시키는 벡터 $x$를 행렬 $A$의 `null space`라 한다.\
동차 시스템의 해를 찾는 방법에는 `SVD(Singular value Decompostion)`이 있다. 이는 `Eigenvalue`와 `Eigenvector`를 이용한다.

### Eigen Value, Eigen Vector
![image](https://github.com/soup1997/Study-Alone/assets/86957779/f118b33d-012f-4ef9-b77a-8bc84efb9e77)

고윳값과 고유벡터는 정방행렬이면서 실수 값을 가지는 대칭행렬 $A=A^T$에 대하여 위의 수식을 만족시키는 벡터 $v$와 스칼라 $\lambda$의 조합을 의미한다.\
이때 고윳값($\lambda$)이 0인 것에 해당하는 고유벡터($v$)를 찾으면 $Av=0v=0$을 만족한다.\
그것이 바로 동차 시스템 $Av=0$의 해가 되고 행렬 $A$에 대한 `null space`가 된다.

### Singular value, Singular vector
일반적인 선형시스템에서 행렬 $A$가 정방행렬인 경우는 거의 드물고 대부분 비정방(`Non-squared`)행렬이다. 고윳값과 고유벡터의 성질을 유지하면서 비정방 행렬의 경우로 확장된 개념이 바로 특이값과 특이벡터이다.

![image](https://github.com/soup1997/Study-Alone/assets/86957779/6c273524-3012-41f9-8117-0b9ca7a3d93b)

비정방 행렬 $A$는 왼쪽 특이벡터들이 행벡터로 구성된 직교행렬 $U$와 특이값들이 대각성분으로 구성된 대각행렬 $D$, 오른쪽 특이벡터들이 열벡터로 구성된 직교행렬 $V$로 분해된다.

![image](https://github.com/soup1997/Study-Alone/assets/86957779/6f08e926-66ac-41db-939b-3a345432b300)

대각 행렬 $D$의 특이값들은 내림차순으로 정렬되어 행렬의 왼쪽 위부터 오른쪽 아래까지 배치되는데, 가장 작은 특이값에 해당하는 오른쪽 특이벡터를 찾으면 그것이 바로 선형시스템 $Ax=0$의 비자명해(`Non-trivial solution`)이 된다. 여기서 비자명해는 $||Ax||$를 최소화 시키는 단위벡터 $x$를 의미한다.

## Skew-symmetric matrix ($A^T=-A$)
반대칭 행렬은 어떤 행렬 $A$에 대하여 transpose 했을 때 자기 자신에 음수를 곱한 행렬이 나오는 행렬을 의미한다. 이러한 반대칭 행렬의 특성을 이용하는 예제가 대표적으로 두 벡터 사이의 외적(`Cross product`)을 반대칭 행렬과 벡터 사이의 곱셈으로 표현할 수 있다.

![image](https://github.com/soup1997/Study-Alone/assets/86957779/ae5d82c3-a88f-4c27-80b7-a20de4d42b7f)

# Non-linear optimization theorem
SLAM 시스템에서 자주 접하는 선형 시스템의 형태인 `Over-determined`시스템을 푸는 방법이다. 근사해를 찾기 위한 대표적인 방법으로 경사 하강법(`Gradient descent method`), 가우스-뉴턴법(`Gauss-Newton method`), 마지막으로 이 둘의 조합인 르벤버그-마쿼트법(`Levenberg-Marquardt method`)가 존재한다.

## Least suqare problem

## Gradient descent method

## Gauss-Newton method

## Levenberg-Marquardt method

# Rotation Representation