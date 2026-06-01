---
type: concept
topic: 자료구조와알고리즘
tags: [MOC, 자료구조, 알고리즘]
status: evergreen
created: 2026-05-31
---

# 🗺️ 자료구조와 알고리즘 — 핵심 개념 지도 (MOC)

> Goodrich 교재 기반. 이번 학기 진도: 정렬된 맵 → 트리 계열 → 정렬 알고리즘.

## 📈 큰 그림

```
탐색을 빠르게 하려는 여정
        ↓
정렬된 구조 (Sorted Map, Skip List)
        ↓
트리로 O(log n) 탐색 (BST)
        ↓
균형을 강제 (AVL, (2,4), Red-Black, Splay)
        ↓
정렬 알고리즘 (Merge Sort, Quick Sort)
```

## 🔑 개념 노트

### 탐색 구조
- [[Sorted Map과 이진탐색]]
- [[Skip List]]

### 트리 계열
- [[이진탐색트리 BST]]
- [[균형이진탐색트리란]]
- [[AVL 트리]]
- [[Splay 트리]]
- [[(2,4) 트리]]
- [[Red-Black 트리]]

### 정렬
- [[분할정복 패러다임]]
- [[Merge Sort]]
- [[Quick Sort]]
- [[정렬 알고리즘 비교표]]

## 🧵 핵심 통찰
- BST는 평균 O(log n)이지만 최악 O(n) → 그래서 **균형**이 필요
- 균형 트리들은 "어떻게 균형을 강제하느냐"가 다를 뿐 목표는 같음
- Merge/Quick 둘 다 [[분할정복 패러다임]]이지만 "일을 나누는 단계 vs 합치는 단계" 중 어디에 무게가 실리는지가 다름

## 🔗 연결
- 상위 허브: [[🏠 코딩 제2의 뇌]]
- 구현 언어: [[Python]]
