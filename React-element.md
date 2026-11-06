# React element

## 정의

**React element는 어떤 타입을 어떤 Props로 표시할지 기술하는 JavaScript 객체다.**

JSX 또는 `createElement`로 생성하며, 자식 element들을 포함해 UI의 계층 구조를 표현한다.

## 기본 구조

```jsx
<p>수량: 2</p>
```

핵심 필드만 나타내면 다음과 같다. 실제 객체에는 React의 내부 필드도 포함된다.

```js
{
  type: 'p',
  key: null,
  props: {
    children: '수량: 2'
  }
}
```

| 필드 | 역할 |
| --- | --- |
| `type` | HTML 태그 이름, 컴포넌트 함수 등 표시할 타입을 지정한다. |
| `props` | 해당 타입에 전달할 입력을 담는다. |
| `props.children` | 중첩된 element, 텍스트 등의 내용을 담는다. |
| `key` | 형제 항목을 업데이트 전후에 대응시키는 식별값이다. |

## 컴포넌트를 지정하는 element

```jsx
<Quantity value={2} />
```

```js
{
  type: Quantity,
  key: null,
  props: { value: 2 }
}
```

React는 이 element를 처리하며 `Quantity`를 호출하고, 반환된 UI 표현을 이어서 처리한다.

## 주요 특징

- **선언적 표현:** 표시할 UI의 타입과 입력을 데이터로 기술한다.
- **계층 구조:** `children`을 통해 다른 element와 내용을 포함한다.
- **불변성:** 생성된 element와 Props는 읽기 전용으로 취급한다. 변경된 UI는 새로운 element로 표현한다.

## 연결 및 참고

- [[전체 이해하기 — React element|전체 이해하기#7-react-element-표시할-내용을-기술하는-객체]]
- 관련 개념: [[JSX]], [[Component]], [[Props]], [[Virtual DOM]], [[Key]]
- [React — createElement](https://react.dev/reference/react/createElement)
