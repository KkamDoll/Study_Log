---
type: permanent
course: 인공지능수학
date: 2026-05-31
tags: [PCA, 고유값, 최적화, 라그랑지안]
status: seedling
---

# 🌿 PCA와 고유값 문제

## 핵심 결과
PCA의 최대분산 문제를 풀면 결국 **데이터 공분산 행렬의 고유값 문제**가 된다.

$$\boldsymbol{S}\boldsymbol{b}_1 = \lambda_1 \boldsymbol{b}_1, \qquad \boldsymbol{b}_1^T\boldsymbol{b}_1 = 1$$

즉 **주성분은 공분산 행렬 $\boldsymbol{S}$ 의 고유벡터**이고, 그 분산의 크기는 대응하는 **고유값 $\lambda$** 이다.

## 유도 흐름
1. 데이터를 centered(평균 0)로 가정 → 분산만 분석
2. 공분산 행렬: $\boldsymbol{S} = \frac{1}{N}\sum_n \boldsymbol{x}_n \boldsymbol{x}_n^T$
3. 기저벡터 $\boldsymbol{b}_1$ 방향의 분산을 $\boldsymbol{b}_1^T \boldsymbol{S} \boldsymbol{b}_1$ 로 표현
4. $\|\boldsymbol{b}_1\| = 1$ 제약 하에 최대화 → **라그랑지안** 구성
5. 미분 = 0 → 고유값 방정식 도출

## 직관
- 가장 큰 고유값에 대응하는 고유벡터 = **제1주성분** (분산을 가장 많이 보존하는 방향)
- $M$ 개 주성분을 고르면 상위 $M$ 개 고유값에 대응하는 고유벡터들

## 🔗 연결
- 선행: [[PCA - 차원축소의 두 관점]]
- 핵심 수학: 제약조건 최적화(라그랑지안), 고유값분해
- 지도: [[인공지능수학 - 핵심 개념 지도 MOC]]
