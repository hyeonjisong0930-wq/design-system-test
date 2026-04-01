# Checkbox / Radio

체크박스와 라디오 버튼 컴포넌트입니다.

- **Checkbox**: 목록에서 하나 이상의 항목을 선택할 때 사용
- **Radio**: 그룹 내에서 하나의 항목만 선택할 때 사용

---

## Props

| prop | type | default |
|---|---|---|
| `checked` | `on` \| `off` | `on` |
| `disabled` | `on` \| `off` | `off` |

---

## Token Mapping

| state | 아이콘 색상 | 라벨 색상 |
|---|---|---|
| `checked=on, disabled=off` | `semantic/primary` | `semantic/onSurface0` |
| `checked=off, disabled=off` | `semantic/onSurface40` | `semantic/onSurface40` |
| `checked=on, disabled=on` | `semantic/disabled` | `semantic/disabled` |
| `checked=off, disabled=on` | `semantic/disabled` | `semantic/disabled` |

---

## 레이아웃

| 요소 | 값 |
|---|---|
| 방향 | horizontal |
| 아이콘 크기 | `size2` (24×24) |
| 아이콘 ↔ 라벨 간격 | `space1` |
| 라벨 폰트 | `Body (R)` |

---

## 아이콘

| 컴포넌트 | checked=on | checked=off |
|---|---|---|
| Checkbox | `ic_checkbox_on` | `ic_checkbox_off` |
| Radio | `ic_radio_on` | `ic_radio_off` |

대체텍스트 및 선택 상태는 `icon.md` 참조

---

## Placement

여러 선택지를 배치할 때 `flex-wrap` 정렬을 권장합니다.

- 항목 간 gap: `space5`
- 항목별 터치 영역: 상하 여백 포함 세로 **48px** 확보 필요
- 항목 간 구분이 더 명확히 필요한 경우 chip 컴포넌트 사용 권장

---

## Props 충돌 규칙

- `disabled=on` 상태에서 onClick 차단 필수
- Radio는 그룹 단위로 관리 — 동일 그룹 내 하나만 `checked=on` 유지

---

## 접근성

- Checkbox `aria-checked`: `checked=on` → `true` / `checked=off` → `false`
- Radio `aria-checked`: `checked=on` → `true` / `checked=off` → `false`
- Radio 그룹은 `role="radiogroup"`으로 묶기
- 키보드: Space로 선택 토글, Radio는 방향키로 그룹 내 이동

---
_updated: 2026-04-01_
