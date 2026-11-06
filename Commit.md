# Commit

## 정의

**Commit은 React가 선택한 렌더 결과를 반영하는 단계다. 브라우저 환경에서는 필요한 DOM 변경을 이 단계에 적용한다.**

초기 표시에서는 DOM을 문서에 삽입하고, 업데이트에서는 유지할 노드를 재사용하면서 필요한 부분을 갱신한다.

## 주요 작업

| 작업 | 내용 |
| --- | --- |
| DOM 반영 | 노드 삽입·이동·제거, 속성·텍스트 변경 등을 수행한다. |
| Ref 갱신 | DOM 변경에 맞춰 필요한 ref 연결과 해제를 처리한다. |
| Layout Effect 처리 | 필요한 정리 작업을 수행하고, DOM 반영 후 `useLayoutEffect`의 설정 함수를 실행한다. |

`useLayoutEffect`의 설정 함수는 브라우저가 화면을 다시 그리기 전에 실행된다.

## 짧은 예시

```text
렌더 결과: 수량을 2로 표시
    ↓
Commit: 해당 DOM 텍스트를 "수량: 2"로 변경
    ↓
브라우저: 갱신된 문서를 화면에 표시
```

브라우저의 배치와 페인트는 DOM 반영 이후 화면을 표시하기 위한 작업이다.

## 주요 특징

- **필요한 DOM 변경 적용:** 기존 UI와 결과가 같으면 DOM 변경이 없을 수 있다.
- **기존 노드 재사용:** 유지 가능한 노드는 보존하면서 변경을 적용한다.
- **관련 작업 수행:** DOM 변경뿐 아니라 ref와 Layout Effect 등도 처리한다.

## 연결 및 참고

- [[전체 이해하기 — Commit|전체 이해하기#104-commit-계산한-업데이트를-반영하는-단계]]
- 관련 개념: [[Render]], [[Reconciliation]], [[React DOM]], [[DOM]], [[Hook]]
- [React — 렌더링 그리고 커밋](https://ko.react.dev/learn/render-and-commit)
- [React — DOM을 ref로 조작하기](https://ko.react.dev/learn/manipulating-the-dom-with-refs)
- [React — useLayoutEffect](https://ko.react.dev/reference/react/useLayoutEffect)
