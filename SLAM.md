# Occupancy Grid Maps
**Grid Map**: EKF와 EIF등과 같이 landmark나 feature 기반의 map표현이 아닌, 센서의 raw data를 이용하여 volumetric하게 map을 표현하는 방법
* 공간을 cell로 나누어 표현한다.
* grid로 표현된 구조는 고정이다.
* 각 cell은 `occupied`또는 `free space`로 가정된다.

## Assumption
1) Each cell is a binary random variable that models the occupancy.
 
![image](https://user-images.githubusercontent.com/86957779/233327357-2fc2ab04-ecf6-4c33-b424-7706c7c2a795.png)
* `occupied`: $p(m_i)=1$
* `free space`: $p(m_i)=0$
* `unknown`: $p(m_i)=0.5$
***
2) The world is static(map은 움직이지 않는다. 대부분의 mapping system은 이러한 가정을 한다.) \
![image](https://user-images.githubusercontent.com/86957779/233328531-8edfc702-a638-43e9-9b10-ea5f6c75b179.png)
***
3) The cells (the random variables) are independent of each other.\
따라서 전체 map의 확률은 각 cell확률의 곱으로 계산된다.\
![image](https://user-images.githubusercontent.com/86957779/233328902-b448b95f-5654-44d1-895b-28c4bd6399d9.png)
* $p(m)=\Pi_{i} p(m_i)$

## Estimating a Map From Data, $p(m|z_{1:t},x_{1:t})=\Pi_i p(m_i|z_{1:t},x_{1:t})$
주어진 센서 데이터 $z_{1:t}$와 포즈 데이터 $x_{1:t}$에 대해서, map을 추정한다. \
또한, $m_i$는 binary random variable이다. 이에 따라 각각의 cell이 점유 되어 있을 확률과 점유되어 있지 않을 확률은 다음과 같다.

<div align='center'>

![image](https://user-images.githubusercontent.com/86957779/233331151-3fea67fb-483a-4331-b978-0342010c843f.png)

![image](https://user-images.githubusercontent.com/86957779/233335153-96c2566d-b010-4344-a555-7544a52c7d14.png)

![image](https://user-images.githubusercontent.com/86957779/233336273-0b12ab15-4ac7-461a-9f72-63995d7d3a12.png)

</div>

## Static State Binary Bayes Filter
![image](https://user-images.githubusercontent.com/86957779/233337639-fbd9476c-2478-4d88-ad1a-07584dd6ad2f.png)

위의 식에 양변에 log를 취하는 log odds notation을 적용한다. 이렇게 함으로써 곱으로 구성되어 있는 식을 합으로 변경할 수 있다.

![image](https://user-images.githubusercontent.com/86957779/233338084-6ae2d119-6e93-4e9e-9026-d8695cf85cee.png)
![image](https://user-images.githubusercontent.com/86957779/233338026-a3f34965-f821-41fa-b3ac-fa3c5abb58e7.png)

log odds notation으로 부터 cell의 확률에 대한 최종적인 식은 아래와 같다.

![image](https://user-images.githubusercontent.com/86957779/233338317-efa8cf56-3900-4c07-9e14-7c4ebabb02f4.png)

이는 inverse sensor model을 의미한다. 즉, 로봇의 위치와 센서 관측값이 있을 때 각 cell이 occupied 되어 있을 확률이다.

# Reference
* http://jinyongjeong.github.io/tag/SLAM/

