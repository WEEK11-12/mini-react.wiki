# Key

## 정의

**Key는 같은 부모 아래의 항목을 업데이트 전후에 대응시키기 위해 지정하는 식별값이다.**

React는 Key와 타입 등을 이용해 기존 항목을 식별하고, 재사용·이동·추가·제거할 부분을 판단한다.

## 기본 사용

```jsx
products.map(product => (
  <ProductCard key={product.id} product={product} />
))
```

상품 ID를 Key로 사용하면 목록 순서가 바뀌어도 같은 상품의 컴포넌트를 대응시킬 수 있다.

```text
이전: [머그컵: A] [노트: B]
이후: [노트: B] [머그컵: A]

Key A와 B를 기준으로 각 항목을 이어서 식별
```

## 지정 원칙

| 원칙 | 내용 |
| --- | --- |
| 유일성 | 같은 부모 아래의 형제 항목 사이에서 유일해야 한다. |
| 안정성 | 같은 항목은 렌더 사이에 같은 Key를 유지한다. |
| 데이터 기반 | 데이터에 포함된 고유 ID를 우선 사용한다. |
| 지정 위치 | `map()` 등에서 반환하는 최상위 element에 지정한다. |

순서가 바뀌는 목록에서는 배열 인덱스를 Key로 사용하면 항목과 State의 대응이 어긋날 수 있다. 렌더마다 임의의 Key를 생성하면 항목이 새로 만들어질 수 있다.

## State와의 관계

같은 부모 아래에서 타입과 Key가 유지되면 컴포넌트의 State를 보존할 수 있다. Key를 바꾸면 다른 컴포넌트로 취급되어 State가 초기화된다.

Key는 React가 사용하는 특수 값이다. 컴포넌트에서 식별자가 필요하면 별도의 Prop으로도 전달한다.

## 연결 및 참고

- [[전체 이해하기 — Key|전체 이해하기#14-key-형제-항목의-정체성을-지정하는-값]]
- 관련 개념: [[Reconciliation]], [[Diff]], [[State]], [[React element]]
- [React — 리스트 렌더링](https://ko.react.dev/learn/rendering-lists)
- [React — State를 보존하고 초기화하기](https://ko.react.dev/learn/preserving-and-resetting-state)
