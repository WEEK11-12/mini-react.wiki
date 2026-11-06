# Hook

## 정의

**Hook은 함수 컴포넌트와 사용자 정의 Hook에서 State 등의 React 기능을 사용하는 함수다.**

내장 Hook을 사용하거나, 여러 Hook을 조합해 재사용 가능한 로직을 구성한다.

## 대표 Hook

| Hook | 역할 |
| --- | --- |
| `useState` | State를 선언하고 업데이트한다. |
| `useReducer` | reducer 함수로 State 업데이트 로직을 관리한다. |
| `useContext` | 상위 Provider가 제공하는 Context 값을 읽고 구독한다. |
| `useRef` | 렌더 사이에 값을 보관한다. `current` 변경은 리렌더를 요청하지 않는다. |
| `useEffect` | 컴포넌트를 외부 시스템과 동기화한다. |
| `useMemo` | 의존성이 같을 때 계산 결과를 재사용하는 성능 최적화다. |
| `useCallback` | 의존성이 같을 때 함수 참조를 재사용하는 성능 최적화다. |

## 사용 예시

```jsx
function Quantity() {
  const [value, setValue] = useState(1);

  return (
    <button onClick={() => setValue(v => v + 1)}>
      수량: {value}
    </button>
  );
}
```

`useState`는 현재 값을 제공하고, setter는 다음 값으로의 업데이트를 요청한다.

## 호출 규칙

`useState`, `useEffect` 등 위 Hook들은 다음 규칙을 따른다.

- **호출 위치:** 함수 컴포넌트 또는 사용자 정의 Hook의 최상위에서 호출한다.
- **호출 순서:** 조건문·반복문·이벤트 핸들러 안을 피하고, 조건부 반환보다 앞에 둔다.

React는 일관된 호출 순서를 이용해 각 Hook의 기록을 연결한다.

## 사용자 정의 Hook

**사용자 정의 Hook은 Hook을 사용하는 로직을 재사용 가능한 함수로 추출한 것이다.** 이름은 `use`로 시작한다.

예를 들어 수량 관리 로직을 `useQuantity`로 분리해 여러 컴포넌트에서 사용할 수 있다. 각 호출의 State는 독립적으로 관리된다.

## 연결 및 참고

- [[전체 이해하기 — Hook|전체 이해하기#6-hook-컴포넌트에서-react-기능을-사용하는-함수]]
- 관련 개념: [[Component]], [[State]], [[Render]]
- [React — 내장 React Hook](https://ko.react.dev/reference/react/hooks)
- [React — Hook의 규칙](https://ko.react.dev/reference/rules/rules-of-hooks)
- [React — 커스텀 Hook으로 로직 재사용하기](https://ko.react.dev/learn/reusing-logic-with-custom-hooks)
