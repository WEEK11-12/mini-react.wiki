# Reconciliation

## 정의

**Reconciliation(재조정)은 기존 UI와 새 UI 표현을 대응시켜, 유지하거나 변경할 부분을 판단하며 UI를 갱신하는 과정이다.**

React는 이 과정에서 기존 컴포넌트와 DOM 구조의 재사용 여부를 결정한다. 컴포넌트의 정체성이 유지되면 해당 State도 보존된다.

## 주요 판단 기준

| 기준 | 역할 |
| --- | --- |
| 타입 | 같은 위치의 요소나 컴포넌트를 이어서 사용할 수 있는지 판단한다. |
| 위치와 Key | 부모 아래에서 이전 항목과 새 항목을 대응시킨다. |
| Props와 자식 | 대응된 항목의 내용과 하위 구조에서 변경할 부분을 확인한다. |

## 기본 동작

```text
기존 UI 정보 + 새 UI 표현
    ↓
이전 항목과 새 항목 대응
    ↓
재사용·추가·제거 및 내용 변경 판단
    ↓
필요한 변경 반영
```

예를 들어 같은 위치의 `Quantity`에 수량 2가 전달되면 컴포넌트의 정체성을 유지하며 UI를 갱신한다. 다른 타입으로 교체되면 해당 부분을 새로 구성한다.

## 처리 단계

- **Render:** 새 UI를 계산하며 기존 구조와 대응시키고 변경점을 판단한다.
- **Commit:** 판단한 결과에 필요한 DOM 변경 등을 반영한다.

[[Diff]]는 재조정에 사용되는 비교 작업을 가리킨다.

## 연결 및 참고

- [[전체 이해하기 — Reconciliation|전체 이해하기#102-reconciliation-새-ui에-맞춰-기존-구조를-갱신하는-과정]]
- 관련 개념: [[Diff]], [[Key]], [[State]], [[Render]], [[Commit]]
- [React — State를 보존하고 초기화하기](https://ko.react.dev/learn/preserving-and-resetting-state)
- [React 레거시 문서 — Reconciliation](https://legacy.reactjs.org/docs/reconciliation.html)
- [React 레거시 FAQ — Virtual DOM과 Internals](https://ko.legacy.reactjs.org/docs/faq-internals.html)
