---
type: permanent
course: 인공지능수학
date: 2026-05-31
tags: [MAP, 베이지안, 추정]
status: seedling
---

# 🌿 MAP - 최대사후추정 (Maximum A Posteriori)

## 핵심 아이디어
MLE에 **파라미터의 사전확률(prior)** 을 더한 것. 데이터의 우도뿐 아니라 "파라미터가 원래 어떤 값일 법한가"라는 사전지식을 함께 고려한다.

$$\boldsymbol{\theta}^* = \arg\max_{\boldsymbol{\theta}} \, p(\boldsymbol{\theta} \mid \boldsymbol{X}, \boldsymbol{y}) \propto \underbrace{p(\boldsymbol{y}\mid \boldsymbol{X}, \boldsymbol{\theta})}_{\text{우도}} \cdot \underbrace{p(\boldsymbol{\theta})}_{\text{사전확률}}$$

## MLE와의 관계
- 사전확률이 **균등(uniform)** 하면 MAP = MLE
- 정규분포 prior를 쓰면 손실함수에 **정규화 항(regularization)** 이 붙는 것과 동치 → 오버피팅 완화

## 왜 중요한가
손실함수는 종종 확률모델에서 유도되는데, prior가 손실함수에 어떤 영향을 주는지 해석하는 것이 이 단원의 핵심이다. MLE/MAP의 한계는 다시 **베이지안 선형회귀**로 보완된다.

## 🔗 연결
- 대비: [[MLE - 최대우도추정]]
- 관련: [[오버피팅과 일반화]]
- 지도: [[인공지능수학 - 핵심 개념 지도 MOC]]
