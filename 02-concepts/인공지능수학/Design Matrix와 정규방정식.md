---
type: permanent
course: 인공지능수학
date: 2026-05-31
tags: [선형대수, 정규방정식, 선형회귀]
status: seedling
---

# 🌿 Design Matrix와 정규방정식

## Design Matrix (설계행렬)
훈련 데이터 입력들을 행으로 쌓은 행렬:

$$\boldsymbol{X} := [\boldsymbol{x}_1, \boldsymbol{x}_2, \dots, \boldsymbol{x}_N]^T \in \mathbb{R}^{N \times D}$$

## 정규방정식 (Normal Equation)
MLE의 그래디언트를 0으로 놓고 풀면, $\text{rk}(\boldsymbol{X}) = D$ 일 때 양변에 $\boldsymbol{X}^T\boldsymbol{X}$ 를 곱해 닫힌 해를 얻는다:

$$\boldsymbol{\theta}^* = (\boldsymbol{X}^T\boldsymbol{X})^{-1}\boldsymbol{X}^T\boldsymbol{y}$$

## 의미
- 최적화 문제가 결국 **하나의 선형 연립방정식**으로 환원된다는 점이 핵심
- $(\boldsymbol{X}^T\boldsymbol{X})^{-1}\boldsymbol{X}^T$ 는 **무어-펜로즈 유사역행렬**
- 중복 데이터나 $D$ 차원 이상 데이터가 있어도 $\text{rk}(\boldsymbol{X}) = D$ 로 간주

## 🔗 연결
- 선행: [[MLE - 최대우도추정]]
- 확장: [[비선형 피처와 다항식 회귀]]
- 지도: [[인공지능수학 - 핵심 개념 지도 MOC]]
