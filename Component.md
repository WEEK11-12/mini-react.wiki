# Component

## 정의

**React 컴포넌트는 UI의 일부를 정의하는 재사용 가능한 단위다.**

함수 컴포넌트는 React가 호출하는 JavaScript 함수다. Props, State, Context를 바탕으로 표시할 내용을 계산해 반환한다.

## 기본 구조

```jsx
function Quantity({ value }) {
  return <p>{`수량: ${value}`}</p>;
}
```

```text
입력: value = 2
    ↓
Quantity 실행
    ↓
결과: "수량: 2"를 표시하는 문단의 React element
```

컴포넌트는 JSX로 사용하며, 호출과 실행 순서는 React가 관리한다.

```jsx
<Quantity value={2} />
```

## 주요 특징

| 특징 | 내용 |
| --- | --- |
| 조합 | 여러 컴포넌트를 결합해 더 큰 UI를 구성한다. |
| 재사용 | 같은 정의를 여러 위치에서 서로 다른 Props로 사용한다. |
| 독립적인 State | 각 위치에 렌더된 컴포넌트의 State는 독립적으로 관리된다. |
| 순수한 렌더 | 같은 입력으로 같은 UI를 계산하며, 렌더 중 외부 상태를 변경하지 않는다. |

사용자 동작은 이벤트 핸들러에서 처리하고, 외부 시스템과의 동기화는 필요한 경우 Effect로 구성한다.

## 처리 흐름

**컴포넌트 호출 → UI 계산 → 필요한 DOM 변경 반영**

UI 계산은 [[Render]], DOM 반영은 [[Commit]] 단계에 해당한다. 반환값에는 [[React element]], 문자열, 배열, `null` 등이 사용된다.

## 연결 및 참고

- [[전체 이해하기 — Component|전체 이해하기#3-component-ui를-계산하는-재사용-가능한-단위]]
- 관련 개념: [[Props]], [[State]], [[React element]], [[Render]]
- [React — 첫 번째 컴포넌트](https://ko.react.dev/learn/your-first-component)
- [React — 컴포넌트를 순수하게 유지하기](https://ko.react.dev/learn/keeping-components-pure)
- [React — 렌더링 그리고 커밋](https://ko.react.dev/learn/render-and-commit)
