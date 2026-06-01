---
type: permanent
course: 인공지능수학
date: 2026-05-31
tags: [GMM, 잠재변수, 생성모델, 베이즈]
status: seedling
---

# 🌿 GMM의 잠재변수 관점

## 핵심 아이디어
GMM을 **잠재변수(latent variable) $\boldsymbol{z}$ 가 있는 생성모델**로 재해석할 수 있다. 지시변수 $z_k \in \{0,1\}$ 를 도입해서 "이 데이터가 어느 성분에서 나왔는지"를 표현한다.

$$z_k = 1 \Rightarrow p(\boldsymbol{x} \mid z_k=1) = \mathcal{N}(\boldsymbol{x} \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$$

## One-hot 표현 (1-of-K)
$\boldsymbol{z}$ 는 단 하나의 성분만 1 → $\sum_k z_k = 1$. 이를 **one-hot encoding / 1-of-K representation** 이라 하고, 이런 변수의 분포를 **Multinoulli**(베르누이의 일반화)라 부른다. 사전분포는 weight로 정함: $p(z_k=1) = \pi_k$.

## 생성적 과정 (Ancestral Sampling)
1. $\boldsymbol{z} \sim p(\boldsymbol{z}) = \boldsymbol{\pi}$ → "어느 분포에서 뽑을지" 먼저 고름
2. $\boldsymbol{x} \sim p(\boldsymbol{x} \mid z=1)$ → 고른 분포에서 값 하나 뽑음

조상(분포)에 따라 값이 정해지므로 ancestral sampling.

## 두 가지 핵심 연결
- **우도함수**: 잠재변수를 주변화(marginalize out)하면 → 정확히 일반 GMM 우도식과 같아진다
- **후위분포**: 베이즈 법칙으로 $p(z_{nk}=1 \mid \boldsymbol{x}_n)$ 을 구하면 → 정확히 [[Responsibility (책임값)]] 이 나온다

즉 Responsibility가 수학적으로도 의미 있는 값(후위확률)임이 증명된다.

## PCA와의 비교
- PCA: 주성분 1개 구조 + 노이즈 → 구조를 "따르는" 데이터 생성
- GMM: K개 분포 → "확률모델을 따르는" 데이터 생성

## 🔗 연결
- 상위: [[밀도추정과 GMM]]
- 정체 규명: [[Responsibility (책임값)]]
- 알고리즘: [[EM 알고리즘]]
- 지도: [[인공지능수학 - 핵심 개념 지도 MOC]]
