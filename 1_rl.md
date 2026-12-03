# RL Backgrounds

## Definition

-  시행창고(Trial and Error)를 통해 발전해나가는 과정
-  순차적 의사 결정(Sequential Decision Making) 문제에서 누적 보상(Cumulative Reward)을 최대화 하기 위해 시행착오를 통해 행동을 교정하는 학습 과정
-  Agent와 Environment과 상호 작용하면서 각 상태에서 어떻게 행동할지에 대한 Policy을 학습
    *  Agent: 학습의 대상으로 환경 속에서 행동하는 주체
    *  Environment: Agent가 행동했을 때 결과에 영향을 미치는 Agent를 제외한 모든 요소

## Reward

- 정의: 의사결정(Action)을 하면 그에 대해 얼마나 잘하고 있는지 알려주는 신호
- 전제 조건: RL은 스칼라 형태의 보상이 있는 경우에만 적용 가능 
- RL의 목적은 **순차적 의사결정 과정에서 받은 보상의 총합인 누적 보상을 최대화**하는 것
- 시행착오를 통해 보상이 낮았던 행동은 덜하고, 보상이 높았던 행동은 더 하면서 보상을 최대화하도록 행동을 교정 **(강화)**

<br>

## MDP: Markov Decision Process = <S, A, P, R γ>

- S (상태 집합): Agent가 도달 가능한 모든 상태를 모아놓은 집합
- A (행동 집합): Agent가 취할 수 있는 모든 행동을 모아놓은 집합
- P (상태전이확률): 상태 s에서 행동 a를 했을 때 다음 상태가 s’이 될 확률
- R (보상 함수): 상태 s에서 행동 a를 하고 받을 reward의 기댓값
- γ (감쇠 인자): 미래에 얻을 보상에 비해 현재 얻는 보상에 대한 가중치로, 0~1 사이의 실수
- **G**: t 시점부터 미래에 받을 감소된 보상의 합; RL에서 최대화하고자하는 것은 누적 보상인 리턴.
    * 과거의 보상은 고려하지 않으며 현재로부터 미래에 받을 보상을 통해서 정의
    * Agent의 목적은 지금부터 미래에 받을 보상의 합인 G를 최대화하는 정책을 학습하는 것
- MDP 정보를 알면 벨만 방정식을 이용해 상태/행동 가치를 계산할 수 있고, 가치가 가장 높은 (최적 가치) 상태/행동을 선택하는 최적 정책 π을 찾을 수 있다 (Planning) → Agent를 환경에 가져다 놓고 행동하게 해서 경험으로부터 얻은(sampling) 보상을 이용해 가치 계산
 
### 마르코프 성질

- 정의: 미래는 오로지 현재에 의해서 결정된다. 즉, MDP에서 다음 상태 (S_(t+1))이 될 확률을 계산하려면 현재의 상태 (S_t)와 현재의 행동 (A_t)만 주어지면 충분하다
- RL 문제를 MDP로 모델링 하기 위해서는 상태 (S)가 마르코프해야 하며, 단일 상태 정보만을 이용하여 행동 (A)을 선택할 수 있도록 충분한 정보가 포함되게 상태를 정의해야함.

### 가치 함수

- 상태 가치 함수 (State Value Function): 상태 s로부터 미래에 일어날 보상을 기준으로 상태 S의 가치 평가

      V_π (s): 최적 정책 π를 따를 때의 상태 가치 함수
- 행동 가치 함수 (State-Action Value Function): 상태 s에서 행동 a가 얼마나 좋은지 행동의 가치 평가

      Q_π (s,a): 최적 정책 π를 따를 때의 행동 가치 함수

<br>

## 몬테카를로 학습 (MC: Monte Carlo Learning)

- 각 상태마다 에피소드가 끝날 때까지 얻었던 리턴들과 방문 횟수를 기록해두었다가 평균을 구함
- 특징: 분산이 크다 (에피소드가 종료할 때까지 많은 확률적 과정을 거침; 많은 상태 전이와 행동 선택), 실제 리턴의 평균을 가치함수로 사용함

## 시간차 학습 (TD: Temporal Difference Learning)

- 에피소드가 끝날 때까지 기다리지 않고, 한 step 진행 후 업데이트
- Bootstrapping (updates a guess towards a guess): 추측치 V(s_(t+1))로 추측치 V(s_t)를 업데이트
- V(s_t) <- V(s_t) + alpha * [(R_(t+1) + gamma * V(s_(t+1)) - V(s_t)]
- 특징: 분산이 작다 (한 번의 상태전이와 행동 선택), 추정치를 사용하므로 실제 가치와 차이가 있지만 practically 잘 동작함

<br>

## Deep RL

- Motivation
      * 기존 가치 기반 (value-based) 알고리즘을 이용하여 행동 공간 (action space)이 Discrete MDP 문제에서 최적 정책 학습.
      * 하지만, 그럼 행동의 수가 무수히 많은 or Continuous 행동 공간을 갖는 MDP 문제는 가치 기반 알고리즘 X. 그러므로 어떤 정책을 해야 할지 정책 π(a|s)를 직접 알려주는 정책 기반 (policy-based) 알고리즘 사용

- **Policy-based 알고리즘**
      * 정책 π(a|s)을 평가하는 기준을 세워서 그 값을 증가시키는 방향으로 신경망 Θ을 업데이트
      * 평가 기준: 보상의 합이 큰 정책이 좋은 정책
      * 예) Policy Gradient Theorem, REINFORCE, Q Actor Critic, Advantage Actor Critic (A2C), TD Actor Critic, TRPO, PPO, SAC

### Actor-Critic

<br>

### PPO (Proximal Policy Optimization)

- On-Policy 알고리즘; 하지만 강력한 점은 기존의 on-policy는 rollout 통해서 policy 업데이트하면 데이터들 다 버렸는데 이게 아깝다!! 이거를 ratio (현재 policy/예전 policy) + clipping 통해서 근처에 목적함수 업데이트하도록 하겠다

TBD

<br>

### GAE (Generalized Advantage Estimation)

- 정책 기반 알고리즘에서 정책을 평가하는 기준이 되는 Advantage을 계산하는 알고리즘
- 가치를 계산할 때 발생하는 분산과 편차의 균형을 잡아줘서 학습을 안정적으로 진행할 수 있게 해 줌

<br>
