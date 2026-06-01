---
type: permanent
course: 인공지능수학
date: 2026-05-31
tags: [PCA, 차원축소]
status: seedling
---

# 🌿 PCA - 차원축소의 두 관점

## 핵심 아이디어
PCA(주성분분석)는 **고차원 데이터를 특성을 최대한 유지하며 저차원으로 사상(projection)** 하는 선형 차원축소 기법. Pearson(1901), Hotelling(1933)의 고전 알고리즘.

## 왜 필요한가
- 고차원 데이터(이미지 등)는 시각화·해석이 어려움
- 차원 간 중복(redundancy)이 많아 일부 조합으로 표현 가능
- 예: MNIST는 784차원(28×28) → 핵심 차원만 남기고 싶음

## 인코더-디코더 구조
$$\boldsymbol{z} = \boldsymbol{B}^T\boldsymbol{x} \quad (\text{encoder}), \qquad \tilde{\boldsymbol{x}} = \boldsymbol{B}\boldsymbol{z} \quad (\text{decoder})$$

$\boldsymbol{z}$ 는 저차원으로 압축된 bottleneck. 사상행렬 $\boldsymbol{B}$ 는 **orthonormal**(열벡터끼리 직교, 자기자신과 내적 1)로 가정.

## 같은 답에 이르는 두 관점
1. **최대 분산 관점**: 사상 후 데이터의 분산을 **최대로** 유지 (정보 = 공간을 넓게 점유 = 분산)
2. **재구성 오차 관점**: 원본과 복원본 $\tilde{\boldsymbol{x}}$ 의 차이(compression loss)를 **최소화**

두 관점은 수학적으로 같은 해를 준다. → [[PCA와 고유값 문제]]

## 🔗 연결
- 다음: [[PCA와 고유값 문제]]
- 사용 수학: 기저변환, 사상, 고유값, 제약조건 최적화
- 지도: [[인공지능수학 - 핵심 개념 지도 MOC]]
