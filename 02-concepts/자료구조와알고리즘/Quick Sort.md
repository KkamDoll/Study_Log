---
type: concept
topic: 자료구조와알고리즘
tags: [concept, 정렬]
status: seedling
created: 2026-05-31
---

# Quick Sort

> 피벗을 기준으로 분할하는 무작위 분할정복 정렬. 평균 O(n log n)이지만 in-place로 빠르다.

## 동작 (Divide-and-Conquer)
[[분할정복 패러다임]] 기반:
1. **Divide**: 무작위 원소 하나를 피벗 x로 선택, 시퀀스를 셋으로 분할
   - L: x보다 작은 원소
   - E: x와 같은 원소
   - G: x보다 큰 원소
2. **Conquer**: L과 G를 재귀적으로 정렬
3. **Combine**: L, E, G를 순서대로 이어붙임 (단순)

## 핵심: Partition
각 원소를 피벗과 비교해 L/E/G로 보냄. 삽입·제거가 시퀀스 양 끝에서 O(1)이므로 **partition 전체는 O(n)**.

## 코드
```python
def quick_sort(S):
    if len(S) <= 1:
        return S
    pivot = S[len(S)//2]
    L = [x for x in S if x < pivot]
    E = [x for x in S if x == pivot]
    G = [x for x in S if x > pivot]
    return quick_sort(L) + E + quick_sort(G)
```

## 복잡도
- 평균: **O(n log n)** (피벗이 적당히 균등 분할)
- 최악: **O(n²)** (피벗이 매번 최소/최대 → 한쪽만 줄어듦)
- 무작위 피벗으로 최악을 사실상 회피
- 실행 과정은 **이진 트리**로 표현됨 (각 노드 = 재귀 호출)

## Merge Sort와의 차이
- Quick: **divide가 핵심**, combine은 단순
- [[Merge Sort]]: divide 단순, combine(병합)이 핵심
- Quick는 in-place 가능 → 메모리 유리, 안정 정렬 아님

## 🔗 연결
- 패러다임: [[분할정복 패러다임]]
- 대비: [[Merge Sort]], [[정렬 알고리즘 비교표]]
- 상위 주제: [[자료구조와 알고리즘 - 핵심 개념 지도 MOC]]
