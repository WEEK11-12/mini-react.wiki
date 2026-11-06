# JSX

## 정의

**JSX는 JavaScript 안에서 태그 형태로 UI 구조를 작성하는 문법 확장이다.**

React 환경에서는 빌드 도구가 JSX를 React element를 생성하는 JavaScript 호출로 변환한다.

## 기본 표현

```jsx
const quantity = 2;
const element = <p className="quantity">수량: {quantity}</p>;
```

| 표현 | 의미 |
| --- | --- |
| `<p>` | 브라우저의 문단 요소를 지정한다. |
| `className="quantity"` | Prop을 전달한다. |
| `{quantity}` | JavaScript 표현식의 값을 사용한다. |
| 태그 안의 내용 | `children`으로 전달된다. |

사용자 정의 컴포넌트는 대문자로 시작하는 이름을 사용한다.

```jsx
<Quantity value={2} />
```

## 작성 규칙

- **태그 닫기:** `<p>...</p>`, `<img />`처럼 모든 태그를 닫는다.
- **여러 요소 묶기:** 하나의 JSX 표현식에 나란한 요소를 담으려면 부모 태그나 Fragment(`<>...</>`)로 감싼다.
- **표현식 삽입:** `{}` 안에 변수, 함수 호출, 조건식 등을 넣는다.
- **속성 이름:** `className`, `onClick` 등 React의 Prop 이름을 사용한다. `aria-*`, `data-*`는 하이픈을 유지한다.

## 처리 흐름

**JSX 작성 → JavaScript 호출로 변환 → 실행 시 React element 생성**

React는 생성된 element를 처리해 UI를 렌더한다. JSX 대신 `createElement`를 직접 사용해 element를 만들 수도 있다.

## 연결 및 참고

- [[전체 이해하기 — JSX|전체 이해하기#73-jsx]]
- 관련 개념: [[Component]], [[Props]], [[React element]]
- [React — JSX로 마크업 작성하기](https://ko.react.dev/learn/writing-markup-with-jsx)
- [React — 중괄호가 있는 JSX 안에서 JavaScript 사용하기](https://ko.react.dev/learn/javascript-in-jsx-with-curly-braces)
- [React — createElement](https://react.dev/reference/react/createElement)
