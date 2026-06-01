---
type: concept
topic: 자료구조와알고리즘
tags: [concept, 정렬]
status: seedling
created: 2026-05-31
---

# Merge Sort

> 반으로 나눠 각각 정렬한 뒤 병합하는 분할정복 정렬. 항상 O(n log n), 안정 정렬.

## 동작 (Divide-and-Conquer)
[[분할정복 패러다임]] 기반:
1. **Divide**: 시퀀스를 절반으로 분할 (단순, O(1)~O(n))
2. **Conquer**: 두 절반을 재귀적으로 정렬
3. **Combine**: 정렬된 두 절반을 **병합(merge)** → 핵심 작업

## 핵심: Merge
정렬된 두 리스트를 앞에서부터 비교하며 하나의 정렬 리스트로 합침. n개 원소 병합에 O(n).

## 코드
```python
def merge_sort(S):
    if len(S) <= 1:
        return S
    mid = len(S) // 2
    left = merge_sort(S[:mid])
    right = merge_sort(S[mid:])
    # merge
    result, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    result.extend(left[i:]); result.extend(right[j:])
    return result
```

## 복잡도
- 모든 경우 **O(n log n)** (최악도 보장됨 ← Quick Sort와의 큰 차이)
- 공간 **O(n)** 추가 필요 (병합용 버퍼)
- **안정 정렬(stable)**

## Quick Sort와의 차이
- Merge: divide 단순, **combine(병합)이 핵심**, 최악도 O(n log n) 보장, 추가 메모리 필요
- [[Quick Sort]]: divide(partition) 핵심, 최악 O(n²), in-place 가능

## 🔗 연결
- 패러다임: [[분할정복 패러다임]]
- 대비: [[Quick Sort]], [[정렬 알고리즘 비교표]]
- 상위 주제: [[자료구조와 알고리즘 - 핵심 개념 지도 MOC]]
