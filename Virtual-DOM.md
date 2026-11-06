# Virtual DOM

## 정의

**Virtual DOM은 원하는 UI를 메모리상의 데이터로 표현하고, 그 표현에 맞게 실제 DOM을 동기화하는 프로그래밍 개념이다.**

문맥에 따라 메모리에 있는 UI 표현 자체를 가리키기도 한다.

## 기본 원리

**UI 표현 생성 → 기존 정보와 비교 → 필요한 DOM 변경 적용**

개발자는 현재 데이터에 맞는 UI를 기술하고, 라이브러리는 이를 실제 DOM에 반영한다.

```text
이전 UI: 수량 1
    ↓
새 UI 표현: 수량 2
    ↓
변경점 판단
    ↓
DOM의 수량 텍스트 갱신
```

## React에서의 대응

| 개념 | React의 구성과 동작 |
| --- | --- |
| UI의 메모리 표현 | React element와 그 계층 구조 |
| 새 UI 계산 | 컴포넌트 렌더 |
| 기존 상태와 구조의 기록 | Fiber 등의 내부 정보 |
| 기존 구조와 새 표현의 대응 | Reconciliation 과정의 비교와 판단 |
| DOM 반영 | Commit에서 React DOM의 변경 작업 수행 |

## 주요 특징

- **선언적 UI:** 현재 데이터로 어떤 UI를 표시할지 기술한다.
- **변경점 기반 갱신:** 기존 구조와 새 표현을 비교해 필요한 변경을 적용한다.
- **구현 방식의 다양성:** UI 표현과 비교 알고리즘의 구체적인 구조는 라이브러리에 따라 달라진다.

## 연결 및 참고

- [[전체 이해하기 — Virtual DOM|전체 이해하기#8-virtual-dom-메모리의-ui-표현을-실제-ui와-동기화하는-개념]]
- [[전체 이해하기 — React 동작과의 대응|전체 이해하기#12-virtual-dom-개념과-실제-react의-대응]]
- 관련 개념: [[React element]], [[Reconciliation]], [[React DOM]], [[Fiber]]
- [React 레거시 FAQ — Virtual DOM과 Internals](https://ko.legacy.reactjs.org/docs/faq-internals.html) — 개념 설명을 위한 이전 공식 문서
