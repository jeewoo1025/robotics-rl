# QA

## RL

### on-policy와 off-policy 차이는?

on/off를 연결되어 있다/떨어져있다로 해석.
- 행동 정책 (behvaior policy): 환경에서 행동하며 경험을 쌓는데 사용하는 정책
- 목표 정책 (target policy): 학습의 목표/대상이 되는 정책

행동 정책 == 목표 정책: on policy
이전 정책으로 쌓은 경험(rollout)을 재활용 할 수 없으면 정책을 업데이트할 때마다 경험을 새로 쌓아야함.
정책의 목적이랑 목적함수랑 같다. 즉 내가 타겟(목적)을 위해 모은 데이터가 목적함수 업데이트하는 의도랑 일치한다
예) PPO, TRPO
gradient를 추정할 샘플이 현재 정책에서 나와야 하므로, 정책이 바뀌면 데이터를 짧게 다시 모아야 한다. 

행동 정책 != 목표 정책: off policy
과거의 경험 재사용 가능. 긍까 정책의 목적이 굳이 목적함수랑 않 같아도 된다. 
다른 정책(과거 자신 포함)이 모은 데이터로 목표 정책을 학습하므로 replay buffer 사용 가능. 
일종의 LLM의 SFT나 DPO는 off policy인 거다. 즉 내가 타겟(목적)을 위해 모은 데이터가 목적함수 업데이트하는 의도랑 일치하지 않아도 된다
예) Q-Learning, DQN

### PPO에서 GAE advantage를 계산한다는 의미는? 
TBD

### GAE란 무엇인가? advantage를 계산한다는 의미는? bootstrap이란 무엇을 뜻하는가?
TBD
