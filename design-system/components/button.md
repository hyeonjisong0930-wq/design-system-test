# Button

> 참조 토큰: `tokens/color.md`, `tokens/shape.md`

버튼은 사용자의 액션을 유도하는 인터랙티브 컴포넌트입니다.
위계(type)와 크기(size)의 조합으로 페이지 내 액션의 중요도를 전달합니다.

---

## Props

| prop | type | default |
|---|---|---|
| `type` | `primary` \| `error` \| `tertiary` \| `gray` \| `ghost` | `primary` |
| `size` | `large` \| `medium` \| `small` | `large` |
| `state` | `enabled` \| `hovered` \| `disabled` | `enabled` |
| `icon` | `boolean` | `true` |
| `label` | `boolean` | `true` |
| `loading` | `boolean` | `false` |
| `onClick` | `function` | — |
| `children` | `ReactNode` | — |

---

## Type

| type | 사용 맥락 |
|---|---|
| `primary` | 화면의 주요 액션 |
| `error` | 탈퇴, 삭제 등 되돌릴 수 없는 부정적 액션 |
| `tertiary` | 필수이지만 화면을 벗어나지 않는 보조 액션 (예: 인증번호 전송) |
| `gray` | 취소, 닫기 등 보조 액션 |
| `ghost` | 강조 불필요한 낮은 중요도 액션 |

---

## Size

| size | 사용 맥락 |
|---|---|
| `large` | 페이지의 핵심 CTA — 사용자가 놓치지 않아야 하는 단일 액션 (예: 로그인, 회원가입) |
| `medium` | 콘텐츠 영역 내 보조 액션, 카드 내부 주요 버튼 (예: 필터 적용) |
| `small` | 텍스트·태그 혼합 또는 공간이 제한된 인라인 컨텍스트 (예: 테이블 행 내 액션) |

---

## Token Mapping

### Background

| type | enabled | hovered | disabled |
|---|---|---|---|
| `primary` | `semantic/primary` | `semantic/primaryStrong` | `semantic/disabled` |
| `error` | `semantic/error` | `semantic/errorStrong` | `semantic/disabled` |
| `tertiary` | `semantic/background` | `semantic/secondaryLine` | — |
| `gray` | `semantic/secondaryLine` | `semantic/line` | `semantic/disabled` |
| `ghost` | — | `semantic/secondaryLine` | — |

### Border

| type | enabled | hovered | disabled |
|---|---|---|---|
| `tertiary` | `semantic/primary` | `semantic/primary` | `semantic/line` |
| 나머지 | — | — | — |

### Text / Icon 색상

| type | state | 색상 토큰 |
|---|---|---|
| `primary`, `error` | all | `semantic/inverse0` |
| `tertiary` | enabled, hovered | `semantic/primary` |
| `tertiary` | disabled | `semantic/disabled` |
| `gray` | enabled, hovered | `semantic/onSurface0` |
| `gray` | disabled | `semantic/inverse0` |
| `ghost` | enabled, hovered | `semantic/onSurface0` |
| `ghost` | disabled | `semantic/disabled` |

### Size 토큰

| size | height | padding (좌우) | radius |
|---|---|---|---|
| `large` | `size4` | `space4` | `radius3` |
| `medium` | `size3` | `space3` | `radius2` |
| `small` | `size2` | `space2` | `radius1` |

### Typography

| size | font | weight |
|---|---|---|
| `large` | `Font Size/Body_size` | Bold (700) — primary, error, tertiary / Regular (400) — gray, ghost |
| `medium` | `Font Size/Subhaed_size` | Bold (700) — primary, error, tertiary / Regular (400) — gray, ghost |
| `small` | `Font Size/Subhaed_size` | Regular (400) |

---

## States

- `enabled` — 기본 상태
- `hovered` — 마우스 오버
- `disabled` — 비활성 (onClick 차단 필수)
- `loading` — `ic_loading` 아이콘 표시, onClick 차단, 기존 버튼 너비 유지

### Focus (키보드 포커스)

focus ring을 버튼 외곽에 별도 렌더링합니다.

- border: `semantic/primary` 2px
- padding: 2px (버튼과 ring 사이 여백)
- border-radius: 버튼 radius + 2px

---

## 제약 규칙

- `small` size는 `tertiary`, `gray`, `ghost` type만 지원 — `primary`, `error` 사용 금지
- `large` 버튼 텍스트: 최대 2줄 후 말줄임(`text-overflow: ellipsis`) 처리
- `medium`, `small` 버튼 텍스트: 전체 노출 권장
- 아이콘 단독 사용 시 의미가 명확해야 하며, 툴팁 등으로 텍스트 정보 제공 필수
- full-width 버튼: 모바일에서만 허용, tablet 이상은 `fit-content`

---

## Loading 처리

`loading`은 Figma variant가 아닌 별도 boolean prop으로 구현합니다.

```tsx
// loading=true 시 ic_loading 아이콘으로 교체, 너비는 유지
<Button type="primary" size="large" loading={isLoading}>
  저장하기
</Button>
```

- `loading=true`이면 children 대신 `ic_loading` 아이콘 렌더링
- 버튼 너비를 loading 전후로 동일하게 유지 (레이아웃 시프트 방지)
- `loading=true`이면 onClick 차단

---

## ❌ 구현 금지 사항

- `disabled` 상태에서 onClick 실행 금지
- `loading` 상태에서 onClick 실행 금지

---
_updated: 2026-03-31_
