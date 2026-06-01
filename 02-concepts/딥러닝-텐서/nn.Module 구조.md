---
type: concept
topic: 딥러닝-텐서
tags: [concept, pytorch, nn.Module]
status: seedling
created: 2026-05-31
---

# nn.Module 구조

> 모든 PyTorch 모델의 기본 클래스. `__init__`(레이어 정의)과 `forward`(계산) 두 메서드가 핵심.

## 기본 구조
```python
import torch.nn as nn

class LinearModel(nn.Module):
    def __init__(self):
        super().__init__()          # 반드시 부모 초기화!
        self.linear = nn.Linear(1, 1)  # 레이어 정의

    def forward(self, x):           # 순전파 계산
        return self.linear(x)

model = LinearModel()
```

## 두 메서드만 기억
- `__init__()`: 사용할 **레이어를 정의** (nn.Linear, nn.Conv2d 등)
- `forward(x)`: 입력 x가 레이어를 통과하는 **계산 흐름** 정의
- `super().__init__()` 빠뜨리면 에러 → 흔한 실수

## Mini-batch와 DataLoader
- 전체 데이터를 한 번에 학습하면 느림 → 작은 묶음(batch)으로 나눠 학습
- `DataLoader`가 매 epoch마다 자동으로 배달
- `shuffle=True`: 데이터 순서를 외우는 과적합 방지

## 학습 루프 (전형)
```python
for x, y in dataloader:
    optimizer.zero_grad()    # 기울기 초기화
    pred = model(x)          # forward
    loss = criterion(pred, y)
    loss.backward()          # 역전파
    optimizer.step()         # 파라미터 업데이트
```

## 🔗 연결
- 업데이트 단계: [[경사하강법과 옵티마이저]]
- 안정화: [[가중치 초기화와 정규화]]
- MOC: [[딥러닝 텐서 - 핵심 개념 지도 MOC]]
