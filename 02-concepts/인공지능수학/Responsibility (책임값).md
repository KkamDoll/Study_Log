---
type: permanent
course: 인공지능수학
date: 2026-05-31
tags: [GMM, Responsibility, EM]
status: seedling
---

# 🌿 Responsibility (책임값)

## 핵심 아이디어
**데이터 $\boldsymbol{x}_n$ 이 k번째 정규분포 성분으로부터 생성되었을 확률.** GMM의 모든 파라미터 업데이트에서 가중치 역할을 한다.

$$r_{nk} = \frac{\pi_k \, \mathcal{N}(\boldsymbol{x}_n \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)}{\sum_{j=1}^{K} \pi_j \, \mathcal{N}(\boldsymbol{x}_n \mid \boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)}$$

- 분자: k번째 성분의 우도 × 가중치
- 분모: 정규화 (전체 합이 1이 되도록)

## 두 가지 의미
1. **직관적 의미**: 각 데이터 점이 어느 클러스터에 "얼마나 속하는지"의 soft한 비율
2. **수학적 의미**: 베이즈 법칙으로 구한 잠재변수의 **후위확률** $p(z_{nk}=1 \mid \boldsymbol{x}_n)$ 과 정확히 같다 → [[GMM의 잠재변수 관점]]

## 파라미터 업데이트에서의 역할
세 파라미터 모두 Responsibility로 가중평균된 형태로 업데이트된다:
- $\boldsymbol{\mu}_k$: 관측 데이터값들의 가중평균
- $\boldsymbol{\Sigma}_k$: centered data 제곱의 가중평균
- $\pi_k$: Responsibility의 합 $N_k$ 를 전체 $N$ 으로 나눔

(모두 닫힌 형태로 안 풀려서 [[EM 알고리즘]] 으로 반복 계산)

## 🔗 연결
- 상위: [[밀도추정과 GMM]]
- 사용처: [[EM 알고리즘]]
- 수학적 정체: [[GMM의 잠재변수 관점]]
- 지도: [[인공지능수학 - 핵심 개념 지도 MOC]]
