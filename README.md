# 🏠 코딩 제2의 뇌

> 이희찬의 코딩 학습 지식 베이스 · 배우고 → 연결하고 → 다시 꺼내 쓰는 곳

---

## 🧭 빠른 이동

| 폴더 | 용도 |
|------|------|
| `00-inbox` | 일단 던지기 (배운 것, 막힌 것) |
| `01-languages` | 언어별 핵심 ([[Python]]) |
| `02-concepts` | 개념 영구메모 (아래 MOC) |
| `03-snippets` | 재사용 코드 조각 |
| `04-problems` | 문제풀이 로그 (백준/프로그래머스/LeetCode) |
| `05-projects` | 내가 만드는 프로젝트 |
| `06-resources` | 책/강의/레퍼런스 |

---

## 🗺️ 개념 지도 (시작점)

- [[자료구조와 알고리즘 - 핵심 개념 지도 MOC]]
- [[딥러닝 텐서 - 핵심 개념 지도 MOC]]
- [[인공지능수학 - 핵심 개념 지도 MOC]]
- [[Python]]

---

## 🌊 지식 흐름

```
배운 것 / 막힌 것
      ↓
00-inbox (빠른 캡처)
      ↓
02-concepts (내 언어로 정리한 영구 개념노트)
      ↓
03-snippets · 04-problems (실전에서 꺼내 씀)
      ↓
05-projects (직접 만들며 적용) → 다시 [[연결]]
```

---

## 📊 최근 작업 (Dataview)
### 최근 수정한 노트 10개
```dataview
TABLE file.mtime AS "수정일", type AS "종류"
FROM "02-concepts" OR "03-snippets" OR "04-problems" OR "05-projects"
SORT file.mtime DESC
LIMIT 10
```

### 아직 여물지 않은 개념 (복습 대상)
```dataview
LIST
FROM "02-concepts"
WHERE status = "seedling"
SORT file.name ASC
```

### 푼 문제 모음
```dataview
TABLE platform AS "플랫폼", difficulty AS "난이도", solved_date AS "푼 날짜"
FROM "04-problems"
WHERE type = "problem"
SORT solved_date DESC
```

---

## ✅ 지금 집중

- [ ] 
- [ ] 

## 🔗 진행 중인 프로젝트
- [[]]
