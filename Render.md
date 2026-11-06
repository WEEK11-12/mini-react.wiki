# Render

## 정의

**Render는 React가 컴포넌트를 호출해 현재 입력과 State에 맞는 UI를 계산하는 과정이다.**

함수 컴포넌트는 Props, State, Context를 사용해 React element 등의 렌더링 가능한 값을 반환한다.

## 기본 흐름

```text
렌더 요청
    ↓
현재 데이터로 컴포넌트 호출
    ↓
반환된 UI 표현 처리
    ↓
필요한 자식 컴포넌트를 이어서 렌더
```

예를 들어 수량 State가 2이면 컴포넌트는 `수량: 2`를 표시하는 UI 표현을 반환한다.

## 렌더가 발생하는 경우

| 경우 | 설명 |
| --- | --- |
| 초기 표시 | 루트에 전달된 UI를 처음 계산한다. |
| State 업데이트 | 해당 컴포넌트의 새 State를 반영한다. |
| 부모의 렌더 | 기본적으로 자식 컴포넌트도 이어서 렌더한다. |
| Context 변경 | 해당 Context를 사용하는 컴포넌트에 새 값을 반영한다. |

메모이제이션 등의 최적화에 따라 일부 렌더는 생략될 수 있다.

## 주요 특징

- **순수한 계산:** 같은 입력에 같은 UI를 반환하고, 렌더 중 외부 상태를 변경하지 않는다.
- **변경점 판단:** UI를 처리하면서 기존 구조와 새 표현을 대응시킨다.
- **필요한 변경 반영:** 계산 결과에 필요한 DOM 변경은 이후 [[Commit]]에서 적용한다.

렌더 결과가 기존 UI와 같으면 DOM 변경 없이 끝날 수 있다.

## 연결 및 참고

- [[전체 이해하기 — Render|전체 이해하기#101-render-이번-ui를-계산하는-과정]]
- 관련 개념: [[Component]], [[State]], [[React element]], [[Reconciliation]], [[Commit]]
- [React — 렌더링 그리고 커밋](https://ko.react.dev/learn/render-and-commit)
- [React — 컴포넌트를 순수하게 유지하기](https://ko.react.dev/learn/keeping-components-pure)
- [React — memo](https://ko.react.dev/reference/react/memo), [useContext](https://ko.react.dev/reference/react/useContext)
