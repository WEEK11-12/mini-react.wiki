# Props

## 정의

**Props는 컴포넌트에 전달되는 입력값들을 담은 객체다.**

문자열, 숫자, 객체, 배열, 함수, React element 등을 전달할 수 있다. 컴포넌트는 이 입력으로 UI와 동작을 구성한다.

## 전달과 읽기

```jsx
// 전달
<Quantity value={2} />

// 읽기
function Quantity({ value }) {
  return <p>{`수량: ${value}`}</p>;
}
```

위 코드에서 `Quantity`가 받는 Props는 `{ value: 2 }`다.

## 주요 특징

| 특징 | 내용 |
| --- | --- |
| 읽기 전용 | 받은 값과 그 안의 객체·배열을 직접 수정하지 않는다. |
| 렌더별 입력 | 새 Props를 전달받으면 해당 값으로 UI를 계산한다. |
| 다양한 출처 | State, 계산 결과, 고정값, 함수 등을 전달할 수 있다. |
| 함수 전달 | 콜백을 전달해 자식에서 발생한 동작을 처리한다. |

```text
부모 → 수량과 변경 요청 함수 전달 → 자식
부모 ← 버튼 클릭 시 전달받은 함수 호출 ← 자식
```

## children

**`children`은 JSX 태그 안에 중첩한 내용을 전달하는 Prop이다.**

```jsx
<Card>
  <p>상품 정보</p>
</Card>
```

`Card`는 문단 element를 `children`으로 받아 자신의 UI 안에 배치할 수 있다.

## 연결 및 참고

- [[전체 이해하기 — Props|전체 이해하기#4-props-컴포넌트가-전달받는-입력]]
- 관련 개념: [[Component]], [[State]], [[React element]]
- [React — 컴포넌트에 props 전달하기](https://ko.react.dev/learn/passing-props-to-a-component)
- [React — 이벤트에 응답하기](https://ko.react.dev/learn/responding-to-events)
