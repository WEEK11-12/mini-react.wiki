# DOM

## 정의

**DOM(Document Object Model)은 문서를 노드 트리로 표현하고, 그 구조와 내용을 읽거나 변경할 수 있게 하는 객체 모델과 API다.**

브라우저는 HTML을 처리해 DOM을 구성하고, DOM과 스타일 정보를 바탕으로 화면을 표시한다.

## 구성

| 노드 | 역할 | 예 |
| --- | --- | --- |
| Document | 문서 전체 | `document` |
| Element | 태그에 해당하는 요소 | `p`, `button` |
| Text | 문자열 내용 | `수량: 1` |
| Comment | 주석 | HTML 주석 |

노드는 부모·자식·형제 관계로 연결된다.

```text
section
└─ p
   └─ Text: "수량: 1"
```

## 주요 동작

| 동작 | 대표 API |
| --- | --- |
| 요소 조회 | `document.querySelector()` |
| 요소 생성 | `document.createElement()` |
| 자식 연결 | `parent.appendChild()` |
| 텍스트 변경 | `node.textContent` |
| 속성 변경 | `element.setAttribute()` |
| 요소 제거 | `element.remove()` |

새 요소는 문서 트리에 연결하여 사용한다. 화면 표시 여부와 모양은 CSS 등의 조건에 따라 결정된다.

## React에서의 역할

**DOM은 React가 계산한 UI를 반영하는 대상이다.**

[[React DOM]]이 필요한 노드를 생성·변경·제거한다. 포커스나 스크롤처럼 DOM 객체를 직접 제어하는 작업에는 ref를 사용한다.

## 연결 및 참고

- [[전체 이해하기 — DOM|전체 이해하기#2-dom-브라우저가-다루는-문서의-객체-모델]]
- 관련 개념: [[React DOM]], [[Commit]]
- [MDN — DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model), [Node](https://developer.mozilla.org/en-US/docs/Web/API/Node)
- [React — DOM을 ref로 조작하기](https://ko.react.dev/learn/manipulating-the-dom-with-refs)
