---
type: permanent
course: 인공지능수학
date: 2026-05-31
tags: [EM, GMM, 최적화, 알고리즘]
status: seedling
---

# 🌿 EM 알고리즘 (Expectation-Maximization)

## 핵심 아이디어
GMM처럼 파라미터 업데이트가 **닫힌 함수꼴로 안 풀리는** 문제를 푸는 반복 알고리즘. Dempster 외(1977) 제안. GMM뿐 아니라 모든 **잠재변수 모델**에 적용 가능.

## 두 단계의 반복
파라미터 $\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k, \pi_k$ 를 초기화한 뒤, 수렴할 때까지 반복:

**E-step (Expectation)**
현재 파라미터로 모든 데이터의 **Responsibility $r_{nk}$ 를 계산** → [[Responsibility (책임값)]]
(= 데이터 n이 성분 k에서 나왔을 후위확률)

**M-step (Maximization)**
계산한 $r_{nk}$ 로 파라미터 $\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k, \pi_k$ 를 다시 계산

## 수렴
모든 step이 **로그우도 값을 증가**시키므로, 로그우도가 더 안 늘면 수렴. (예제 데이터는 2~3회, 시각화 예제는 62회 만에 수렴)

## ⚠️ 두 가지 함정
1. **Local optimum**: 정규분포 여러 개 → 초기값에 따라 국지 최적에 빠질 수 있음
2. **Overfitting/발산**: 한 성분이 데이터 한 점에만 붙으면 공분산이 0으로 수렴하며 우도가 발산할 수 있음

## 🔗 연결
- 푸는 대상: [[밀도추정과 GMM]]
- 핵심 재료: [[Responsibility (책임값)]]
- 이론적 배경: [[GMM의 잠재변수 관점]]
- 응용: [[GMM의 활용 - K-means와 KDE]]
- 지도: [[인공지능수학 - 핵심 개념 지도 MOC]]
