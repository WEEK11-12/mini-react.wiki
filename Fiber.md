# Fiber

## 정의

**Fiber는 React가 UI의 작업 단위에 대한 상태와 업데이트 정보를 관리하는 내부 자료구조다.**

각 Fiber는 컴포넌트나 DOM 요소 등의 작업 단위에 대응하며, 서로 연결되어 트리를 구성한다. React의 Fiber 기반 재조정 구조 전체를 가리킬 때도 이 용어를 사용한다.

## 주요 정보

| 정보 | 역할 |
| --- | --- |
| 타입과 Key | 항목의 종류와 정체성을 판단한다. |
| 부모·자식·형제 연결 | UI 구조를 따라 작업을 진행한다. |
| Props와 State 관련 기록 | 현재 값과 처리 중인 값을 관리한다. |
| 업데이트와 우선순위 | 대기 중인 작업과 처리 순서를 추적한다. |
| 변경 표시 | 커밋에서 수행할 작업을 기록한다. |

## 동작에서의 역할

```text
업데이트 요청
    ↓
관련 Fiber를 통해 작업 추적
    ↓
새 UI 계산과 기존 구조 대응
    ↓
필요한 변경을 커밋
```

함수 컴포넌트의 Hook 기록은 해당 Fiber에 연결된다. React는 이 기록으로 State와 업데이트 큐 등을 관리한다.

## 주요 특징

- **작업 분할:** 렌더 작업을 개별 단위로 처리할 수 있게 한다.
- **진행 상태 관리:** 렌더 작업의 중단·재개·재시작을 지원하는 기반이 된다.
- **내부 구현:** 세부 필드와 처리 방식은 React 버전에 따라 달라질 수 있다.

## 연결 및 참고

- [[전체 이해하기 — Fiber|전체 이해하기#131-fiber-작업과-상태를-추적하는-내부-기록]]
- 관련 개념: [[Reconciliation]], [[State]], [[Hook]], [[Render]], [[Commit]]
- [React 레거시 FAQ — Virtual DOM과 Internals](https://ko.legacy.reactjs.org/docs/faq-internals.html)
- [React 소스 — Fiber 타입 정의](https://github.com/facebook/react/blob/main/packages/react-reconciler/src/ReactInternalTypes.js)
- [React 소스 — Hook 처리](https://github.com/facebook/react/blob/main/packages/react-reconciler/src/ReactFiberHooks.js)
