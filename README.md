# The Principle of Diffusion

[교재 · Lai 외, v3](https://arxiv.org/abs/2510.21890v3)　/　[1–4장 · 티스토리](https://ksh0416.tistory.com/category/The%20Principle%20of%20Diffusion)　/　[필기본 모음](https://ksh0416.tistory.com/167)

## 5장　Flow-Based Perspective

4장에서 확률 흐름 ODE(PF-ODE)를 통해 확률분포의 변화를 결정론적인 운동으로 표현할 수 있었다. 이번에는 그 운동 자체에서 출발한다. **각 점을 어디로 보낼지 정하면, 그 점들로 이루어진 분포는 어떻게 변할까?**

[![두 단계, 여덟 단계, 연속 시간으로 나누어 본 같은 변환](notes/05/5.1/figures/flow.png)](notes/05/5.1/)

**지금 읽을 곳　[5.1　점을 옮겼는데 왜 밀도가 바뀔까? →](notes/05/5.1/)**

Normalizing Flows에서 Neural ODE까지 · 첫 대화 준비 · [교재 136–143쪽](https://arxiv.org/pdf/2510.21890v3#page=141)

| 다음 절 | 붙잡고 갈 질문 |
| --- | --- |
| [5.2　Flow Matching](https://arxiv.org/pdf/2510.21890v3#page=149) | 매번 ODE를 풀지 않고도 속도장을 학습할 수 있을까? |
| [5.3　확률 경로와 속도](https://arxiv.org/pdf/2510.21890v3#page=162) | 출발 분포와 도착 분포 사이에 어떤 경로를 놓을까? |
| [5.4　Canonical Affine Flow · 선택](https://arxiv.org/pdf/2510.21890v3#page=175) | 선형 결합으로 경로를 정하면 어떤 성질을 얻을까? |
| [5.5　정리](https://arxiv.org/pdf/2510.21890v3#page=181) | 스코어를 배우는 방법과 속도를 배우는 방법은 어디서 만날까? |

### 앞 장에서 다시 찾기

[Part A](https://ksh0416.tistory.com/142) · [VAE](https://ksh0416.tistory.com/143) · [DDPM](https://ksh0416.tistory.com/146) · [3장 EBM과 NCSN](https://ksh0416.tistory.com/150) · [4장 Score SDE 필기본 모음](https://ksh0416.tistory.com/167) · [보충 예제 · 동전으로 보는 최대우도](notes/01/01-data-distribution.md)

<details>
<summary>6장 이후 읽을 거리</summary>

- [6장](https://arxiv.org/pdf/2510.21890v3#page=182) · 여러 학습 목적을 하나의 관점으로 이해하기
- [7장](https://arxiv.org/pdf/2510.21890v3#page=214) · 최적 수송과 연결하기
- [8–9장](https://arxiv.org/pdf/2510.21890v3#page=251) · 생성 방향을 제어하고 샘플링 속도 높이기
- [10–12장](https://arxiv.org/pdf/2510.21890v3#page=350) · 빠른 생성 모델과 이산 공간으로 확장하기

</details>
