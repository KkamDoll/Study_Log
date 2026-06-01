---
type: permanent
course: 인공지능수학
date: 2026-05-31
tags: [GMM, K-means, KDE, 클러스터링]
status: seedling
---

# 🌿 GMM의 활용 - K-means와 KDE

## K-means 클러스터링
GMM의 특수한 경우로 볼 수 있다.
- GMM의 **평균을 클러스터 중심**으로
- **공분산을 단위행렬**로 고정하면 → K-means 알고리즘
- 가까운 거리의 데이터 포인트를 묶는 클러스터링이며, [[EM 알고리즘]] 으로 수행

## 밀도추정의 다른 방법들
**히스토그램 (Binning)**
구간(bin)을 나눠 몇 개의 데이터가 들어가는지 개수를 셈. 가장 단순한 비모수적 방법.

**커널 밀도추정 (KDE, Kernel Density Estimation)**
비모수적(nonparametric) 밀도추정. N개 iid 샘플에 대해 커널 함수로 확률을 추정:

$$p(\boldsymbol{x}) = \frac{1}{N}\sum_{n=1}^{N} k(\boldsymbol{x} - \boldsymbol{x}_n)$$

- 커널 $k(\cdot)$: nonnegative이고 적분하면 1
- 주로 Uniform, 정규분포 등을 사용

## 모수 vs 비모수
- **모수적(parametric)**: GMM — 파라미터 개수가 고정
- **비모수적(nonparametric)**: 히스토그램, KDE — 데이터에 따라 유연

## 🔗 연결
- 상위: [[밀도추정과 GMM]]
- 알고리즘: [[EM 알고리즘]]
- 지도: [[인공지능수학 - 핵심 개념 지도 MOC]]
