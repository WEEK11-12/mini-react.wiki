# React DOM

## 정의

**React DOM은 React UI를 브라우저 DOM 환경에 표시하는 렌더러다.**

React의 업데이트 처리와 협력하여 DOM 노드를 생성·변경·제거하고, 브라우저 이벤트를 React의 이벤트 처리와 연결한다.

## 기본 사용

```jsx
import { createRoot } from 'react-dom/client';

const container = document.getElementById('root');
const root = createRoot(container);

root.render(<App />);
```

| 구성 | 역할 |
| --- | --- |
| `container` | React UI를 표시할 DOM 요소 |
| `createRoot(container)` | 해당 컨테이너에 React 루트를 생성 |
| `root.render(<App />)` | 루트에 표시할 UI를 전달 |
| `root.unmount()` | 루트의 UI를 제거하고 관련 자원을 정리 |

루트를 구성한 뒤에는 State 등의 업데이트에 따라 React가 UI 갱신을 처리한다.

## 주요 기능

| 기능 | 내용 |
| --- | --- |
| DOM 관리 | UI 결과에 맞게 요소·텍스트·속성 등을 갱신한다. |
| 이벤트 연결 | 클릭·입력 등의 브라우저 이벤트를 핸들러와 연결한다. |
| Hydration | 서버가 생성한 HTML에 React의 동작을 연결한다. |
| Portal | UI 일부를 지정한 다른 DOM 위치에 표시한다. |

Hydration에는 `hydrateRoot`, Portal에는 `createPortal`을 사용한다.

## 연결 및 참고

- [[전체 이해하기 — React DOM|전체 이해하기#9-react-dom-react-ui를-브라우저에-표시하는-렌더러]]
- 관련 개념: [[DOM]], [[React element]], [[Commit]]
- [React — React DOM](https://ko.react.dev/reference/react-dom)
- [React — createRoot](https://ko.react.dev/reference/react-dom/client/createRoot)
- [React — hydrateRoot](https://ko.react.dev/reference/react-dom/client/hydrateRoot), [createPortal](https://ko.react.dev/reference/react-dom/createPortal)
