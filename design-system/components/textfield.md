# TextField

텍스트를 직접 입력하거나 수정할 때 사용하는 입력 필드 컴포넌트입니다.

---

## Props

| prop | type | default |
|---|---|---|
| `size` | `large` \| `medium` | `large` |
| `state` | `enabled` \| `focus` \| `succeed` \| `error` \| `disabled` | `enabled` |
| `label` | `boolean` | `false` |
| `required` | `boolean` | `false` |
| `supportingText` | `boolean` | `false` |
| `characterCount` | `boolean` | `false` |
| `icon` | `boolean` | `false` |

---

## Size

| size | height | padding 좌우 | radius |
|---|---|---|---|
| `large` | `size5` | `space4` | `radius3` |
| `medium` | `size3` | `space3` | `radius2` |

---

## Token Mapping

### 필드 background / border

| state | background | border |
|---|---|---|
| `enabled` | `semantic/background` | `semantic/line` |
| `focus` | `semantic/background` | `semantic/primary` |
| `succeed` | `semantic/background` | `semantic/line` |
| `error` | `semantic/background` | `semantic/error` |
| `disabled` | `semantic/background` | `semantic/line` |

배경이 `semantic/surface`인 컨텍스트에서 사용 시:
- background: `semantic/surface`
- border: `semantic/secondaryLine`

### cursor

- 색상: `semantic/primary`
- `focus` 상태에서만 표시

---

## Large

`label` 미지원 — placeholder가 label 역할을 대신함

placeholder는 상태에 따라 위치와 스타일이 변경됩니다.

| state | placeholder 위치 | 폰트 | 색상 |
|---|---|---|---|
| `enabled` | 필드 중앙 (입력 안내) | `Body (R)` | `semantic/onSurface60` |
| `focus` / `succeed` / `error` | 필드 상단으로 이동 | `Caption (R)` | `semantic/onSurface60` |
| `disabled` | 필드 상단 고정 | `Caption (R)` | `semantic/disabled` |

`focus` / `succeed` / `error` / `disabled` 상태에서 필드 내부는 placeholder(상단) + 입력 텍스트(하단) 2줄 구조입니다.
두 요소 사이 간격은 없습니다 (gap: 0).

| 요소 | 폰트 | 색상 |
|---|---|---|
| 입력 텍스트 | `Body (R)` | `semantic/onSurface0` |
| 입력 텍스트 (disabled) | `Body (R)` | `semantic/disabled` |

---

## Medium

`label`이 필드 위에 항상 고정 표시됩니다.

| 요소 | 폰트 | 색상 | 간격 |
|---|---|---|---|
| `label` | `Subhead (M)` | `semantic/onSurface40` (모든 상태 동일) | label ↔ 필드: `space2` |
| 입력 텍스트 | `Subhead (R)` | `semantic/onSurface0` | — |
| 입력 텍스트 (disabled) | `Subhead (R)` | `semantic/disabled` | — |

`icon` 미지원

---

## Required

| size | 위치 | 폰트 | 색상 |
|---|---|---|---|
| `large` | placeholder 우측 | `Body (R)` | `semantic/error` |
| `medium` | label 우측 | `Subhead (M)` | `semantic/error` |

---

## Supporting Text / Error Text

| 요소 | 폰트 | 색상 |
|---|---|---|
| `supportingText` | `Subhead (R)` | `semantic/onSurface40` |
| `errorText` | `Subhead (R)` | `semantic/error` |
| `characterCount` | `Subhead (R)` | `supportingText` / `errorText`와 동일 |

### 간격

| size | 필드 ↔ 텍스트 | 텍스트 ↔ characterCount | padding 좌우 |
|---|---|---|---|
| `large` | `space2` | `space2` | `space4` |
| `medium` | `space2` | `space2` | 없음 |

---

## Icon

`large` size + `focus` / `succeed` / `error` 상태에서만 표시됩니다.
비밀번호 입력 필드의 공개/숨김 토글에 사용합니다.

- 아이콘: `ic_visibility_off` ↔ `ic_visibility` 토글 (`icon.md` 참조)
- 크기: `size2`
- 필드 우측 배치, 좌측 padding: `space3`

---

## Props 충돌 규칙

- `supportingText`: `error` 상태에서 숨김 — `errorText`로 대체됨
- `errorText`: `error` 상태에서만 표시 — `supportingText`와 동시 노출 안 됨
- `characterCount`: `error` 상태에서는 `errorText` 옆에, 그 외는 `supportingText` 옆에 표시
- `label`: `medium` size에서만 유효
- `icon`: `large` + `focus` / `succeed` / `error` 조합에서만 유효
- `disabled` 상태에서 onClick 차단 필수

---

## 접근성

- `errorText`는 `aria-describedby`로 input과 연결 권장
- 키보드: Tab으로 포커스, 입력 후 Tab / Enter로 이동

---
_updated: 2026-03-31_
