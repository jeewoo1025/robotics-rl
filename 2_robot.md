# Robot

## Global 좌표 vs. Root-Local 좌표 vs. Root-Heading 좌표
- Global 좌표
    * 시뮬레이터 상에서 world에 고정된 좌표계
    * 원점: 시뮬레이터 환경의 시작 지점
    * “로봇이 지금 맵의 어디에 있는가”를 알려주기 때문에 내비게이션에서는 중요하지만 휴머노이드 제어에서는 거의 사용 안 함 
- Root-Local 좌표
    * 원점: 로봇의 root (pelvis) = (0,0,0)
    * 축도 pelivs의 회전을 그대로 따라가는 좌표계. 즉, 로봇이 몸을 앞으로 숙이면 좌표계의 x축 (앞)도 함께 아래로 기울어짐. 이 상태에서 “앞으로 가라”는 명령은 root-local 기준으로 주면, 실제 world에서는 바닥을 향한 대각선 방향이 되어버림
- Root-heading 좌표
    * 원점: 로봇의 root (pelvis) = (0,0,0)
    * 축은 항상 중력 반대 방향 (위)를 바라보고 있음. 즉, 로봇이 숙인 상태에서도 “앞”은 바닥과 평행한 방향.
 
## Rotation 표현하는 방법

### rotation matrix
- 오일러 각을 기반으로 x,y,z 각 축을 기준으로 회전하는 각도 사용
- [개념 정리: Rotation Matrix](https://xoft.tistory.com/109)

## Quaternion
- 4개의 실수 값을 3개의 복소수의 표현한 형태 (w,x,y,z)
- w: 스칼라 요소, xi+jy+zk: 벡터 요소 (i,j,k: x,y,z축을 나타내는 허수 단위 벡터)
- [개념 정리: Quaternion 회전](https://xoft.tistory.com/110)
- [선형대 수학: 쿼터니언과 짐벌락 현상](https://roytravel.tistory.com/m/402)

