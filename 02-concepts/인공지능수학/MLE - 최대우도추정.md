---
type: permanent
course: 인공지능수학
date: 2026-05-31
tags: [MLE, 추정, 최적화]
status: seedling
---

# 🌿 MLE - 최대우도추정 (Maximum Likelihood Estimation)

## 핵심 아이디어
관측된 데이터가 **나타날 확률(우도)을 가장 크게 만드는** 파라미터 $\boldsymbol{\theta}$ 를 최적값으로 선택한다.

$$\boldsymbol{\theta}^* = \arg\max_{\boldsymbol{\theta}} \, p(\boldsymbol{y} \mid \boldsymbol{X}, \boldsymbol{\theta})$$

## 실전 계산: Negative Log-Likelihood
곱으로 된 우도는 다루기 어려우므로 **로그를 취해 합으로** 바꾸고, 최대화 대신 **음의 로그우도를 최소화**한다. 노이즈가 정규분포면 이 과정이 결국 **최소제곱(least squares)** 문제와 같아진다.

## 풀이 절차
1. 정규분포 우도를 식에 대입
2. 그래디언트 $\frac{d\mathcal{L}}{d\boldsymbol{\theta}}$ 를 구함
3. 그래디언트 = 0 인 지점이 최적 $\boldsymbol{\theta}$
4. Hessian이 positive definite → 그 지점이 최소값 보장
5. 결국 **선형 연립방정식** 문제로 환원 → [[Design Matrix와 정규방정식]]

## 한계
MLE는 데이터에만 의존하므로 **오버피팅에 취약**하다. 사전지식(prior)을 넣어 보완한 것이 → [[MAP - 최대사후추정]]

## 🔗 연결
- 선행: [[선형회귀의 문제 설정]]
- 대비: [[MAP - 최대사후추정]]
- 관련: [[오버피팅과 일반화]]
- 지도: [[인공지능수학 - 핵심 개념 지도 MOC]]
