# State

## 정의

**State는 React가 컴포넌트에 연결해 렌더 사이에 보존하는 데이터다.**

수량, 선택 항목, 입력 내용처럼 UI가 기억해야 하는 정보를 저장한다. 업데이트를 요청하면 React가 이를 반영해 UI를 다시 계산한다.

## 선언과 업데이트

```jsx
const [quantity, setQuantity] = useState(1);

setQuantity(q => q + 1);
```

| 구성 | 의미 |
| --- | --- |
| `1` | 최초 초기값 |
| `quantity` | 현재 렌더의 State 값 |
| `setQuantity` | 업데이트를 요청하는 함수 |
| `q => q + 1` | 이전 State로 다음 값을 계산하는 함수 |

**업데이트 요청 → 다음 State 계산 → 렌더 → 필요한 DOM 변경 반영**

React는 여러 업데이트를 모아 처리할 수 있다. 다음 값이 현재 값과 `Object.is` 기준으로 같으면 업데이트를 건너뛸 수도 있다.

## 주요 특징

| 특징 | 내용 |
| --- | --- |
| 지속성 | 컴포넌트의 정체성이 유지되는 동안 렌더 사이에 값을 보존한다. |
| 독립성 | 서로 다른 위치의 컴포넌트는 각자의 State를 가진다. |
| 스냅샷 | 각 렌더와 그 이벤트 핸들러는 해당 렌더의 State를 참조한다. |
| 초기화 | 컴포넌트가 제거되거나 다른 정체성으로 교체되면 기존 State가 유지되지 않는다. |

React는 트리에서의 위치, 컴포넌트 타입, [[Key]] 등을 이용해 컴포넌트의 정체성을 판단한다.

## 구성 원칙

- **최소한의 정보 저장:** 가격과 수량으로 구할 수 있는 합계처럼 파생 값은 렌더 중 계산한다.
- **불변 업데이트:** 객체·배열은 변경된 새 값을 만들어 setter에 전달한다.
- **공유 위치 결정:** 여러 컴포넌트가 함께 사용하는 State는 공통 부모에서 관리하고 Props로 전달한다.

## 연결 및 참고

- [[전체 이해하기 — State|전체 이해하기#5-state-렌더-사이에-유지되는-컴포넌트의-기억]]
- 관련 개념: [[Component]], [[Props]], [[Hook]], [[Render]], [[Key]]
- [React — useState](https://ko.react.dev/reference/react/useState)
- [React — 스냅샷으로서의 State](https://ko.react.dev/learn/state-as-a-snapshot)
- [React — State를 보존하고 초기화하기](https://ko.react.dev/learn/preserving-and-resetting-state)
- [React — State 구조 선택하기](https://ko.react.dev/learn/choosing-the-state-structure)
