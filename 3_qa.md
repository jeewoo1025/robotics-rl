# QA

## RL

### on-policy와 off-policy 차이는?

on/off를 연결되어 있다/떨어져있다로 해석.
- 행동 정책 (behvaior policy): 환경에서 행동하며 경험을 쌓는데 사용하는 정책
- 목표 정책 (target policy): 학습의 목표/대상이 되는 정책

행동 정책 == 목표 정책: on policy
이전 정책으로 쌓은 경험을 재활용 할 수 없으면 정책을 업데이트할 때마다 경험을 새로 쌓아야함.
예) PPO, TRPO

행동 정책 != 목표 정책: off policy
과거의 경험 재사용 가능.
예) Q-Learning

### PPO에서 GAE advantage를 계산한다는 의미는? 
TBD

### GAE란 무엇인가? advantage를 계산한다는 의미는? bootstrap이란 무엇을 뜻하는가?
TBD
