# Select

옵션 목록에서 값을 선택할 때 사용하는 선택 필드 컴포넌트입니다. 직접 텍스트 입력은 불가합니다.

---

## Props

| prop | type | default |
|---|---|---|
| `size` | `large` \| `medium` | `large` |
| `state` | `enabled` \| `focus` \| `succeed` \| `error` \| `disabled` | `enabled` |
| `label` | `boolean` | `false` |
| `required` | `boolean` | `false` |
| `supportingText` | `boolean` | `false` |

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

---

## Large

`label` 미지원 — placeholder가 label 역할을 대신함

| state | placeholder 위치 | 폰트 | 색상 |
|---|---|---|---|
| `enabled` | 필드 중앙 (선택 안내) | `Body (R)` | `semantic/onSurface60` |
| `focus` / `succeed` / `error` | 필드 상단으로 이동 | `Caption (R)` | `semantic/onSurface60` |
| `disabled` | 필드 상단 고정 | `Caption (R)` | `semantic/disabled` |

`focus` / `succeed` / `error` / `disabled` 상태에서 필드 내부는 placeholder(상단) + 선택된 값(하단) 2줄 구조입니다.
두 요소 사이 간격은 없습니다 (gap: 0).

| 요소 | 폰트 | 색상 |
|---|---|---|
| 선택된 값 | `Body (R)` | `semantic/onSurface0` |
| 선택된 값 (disabled) | `Body (R)` | `semantic/disabled` |

---

## Medium

`label`이 필드 위에 항상 고정 표시됩니다.

| 요소 | 폰트 | 색상 | 간격 |
|---|---|---|---|
| `label` | `Subhead (M)` | `semantic/onSurface40` (모든 상태 동일) | label ↔ 필드: `space2` |
| 선택된 값 | `Subhead (R)` | `semantic/onSurface0` | — |
| 선택된 값 (disabled) | `Subhead (R)` | `semantic/disabled` | — |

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

### 간격

| size | 필드 ↔ 텍스트 | padding 좌우 |
|---|---|---|
| `large` | `space2` | `space4` |
| `medium` | `space2` | 없음 |

---

## ic_arr_open

드롭다운 방향 아이콘 (`icon.md` 참조)

- 크기: `size1`
- 색상: `semantic/onSurface40` (모든 상태 동일)
- `focus` 상태에서만 180도 회전, 나머지 상태는 0도

---

## Props 충돌 규칙

- `supportingText`: `error` 상태에서 숨김 — `errorText`로 대체됨
- `errorText`: `error` 상태에서만 표시 — `supportingText`와 동시 노출 안 됨
- `label`: `medium` size에서만 유효
- `disabled` 상태에서 onClick 차단 필수

---

## 접근성

- `ic_arr_open` 대체텍스트: 닫힌 상태 `"펼치기"` / 열린 상태(focus) `"접기"`
- `errorText`는 `aria-describedby`로 select와 연결 권장
- 키보드: Space/Enter로 열기, 방향키로 항목 이동, Esc로 닫기

---
_updated: 2026-04-01_
