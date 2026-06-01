---
type: permanent
course: 인공지능수학
date: 2026-05-31
tags: [밀도추정, GMM, 분포]
status: seedling
---

# 🌿 밀도추정과 GMM (혼합정규분포)

## 핵심 아이디어
회귀분석·PCA가 "함수꼴로 추세를 추정"했다면, **밀도추정(Density Estimation)** 은 특정 구간에 **데이터가 얼마나 분포하는가(밀도)** 를 추정한다.

## 왜 정규분포 하나로는 부족한가
현실 데이터는 여러 요소가 섞여 하나의 정규분포로 안 나타나는 경우가 많다. 이형집단이 섞이면 **클러스터(cluster)** 가 생긴다.

## 혼합정규분포 모델 (GMM)
데이터 분포를 **K개 정규분포의 가중합**으로 표현:

$$p(\boldsymbol{x}) = \sum_{k=1}^{K} \pi_k \, \mathcal{N}(\boldsymbol{x} \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k), \quad \sum_k \pi_k = 1$$

- $\pi_k$: k번째 성분의 가중치(weight)
- $\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k$: 각 성분의 평균·공분산
- 학습 목표: **개별 정규분포와 가중치 모두**를 추정

## 추정이 어려운 이유
정규분포 1개는 로그우도 미분으로 닫힌 해가 있지만, **2개 이상의 합은 닫힌 함수꼴이 존재하지 않는다.** → [[EM 알고리즘]] 필요

## 🔗 연결
- 추정 방법: [[EM 알고리즘]]
- 핵심 도구: [[Responsibility (책임값)]]
- 대비: [[PCA - 차원축소의 두 관점]] (PCA는 주성분 1개 구조, GMM은 K개 확률모델)
- 지도: [[인공지능수학 - 핵심 개념 지도 MOC]]
