# TitleBar

화면 상단에 고정되는 타이틀 바 컴포넌트입니다.

---

## Props

| prop | type | default |
|---|---|---|
| `type` | `button` \| `icon` | `button` |
| `scroll` | `off` \| `on` | `off` |
| `title` | `boolean` | `true` |
| `button1` | `boolean` | `true` |
| `button2` | `boolean` | `true` |
| `icon1` | `boolean` | `true` |
| `icon2` | `boolean` | `true` |
| `icon3` | `boolean` | `true` |

---

## 레이아웃

| 항목 | 값 |
|---|---|
| 높이 | 56px 고정 |
| padding 좌우 | `space4` |
| 내부 방향 | horizontal |
| 세로 정렬 | center |

### 내부 구조

```
[ic_back]  [titleWrap / flex:1]  [buttonWrap / shrink-0]
```

**titleWrap**
- `flex: 1`, `min-width: 0`
- 뒤로가기 아이콘 + 타이틀 텍스트로 구성
- gap: `space4`

**buttonWrap**
- `shrink-0`
- type=button: gap `space4` / type=icon: gap `space5`

---

## Type

### button

우측에 텍스트 버튼을 배치합니다.

| 요소 | 폰트 | 색상 |
|---|---|---|
| 타이틀 | `Large (R)` | `semantic/onSurface0` |
| button1 / button2 | `Body (R)` | `semantic/onSurface40` |

### icon

우측에 아이콘 버튼을 최대 3개까지 배치합니다.
어떤 아이콘을 사용할지는 화면 맥락에 따라 결정합니다 (`icon.md` 참조).

| 요소 | 크기 | 색상 |
|---|---|---|
| icon1 / icon2 / icon3 | `size2` | `semantic/onSurface40` |
| 타이틀 | `Large (R)` | `semantic/onSurface0` |

---

## Scroll

| scroll | background | backdrop-filter | 하단 line |
|---|---|---|---|
| `off` | `semantic/background` (불투명) | 없음 | 없음 |
| `on` | `rgba(255,255,255,0.8)` | `blur(12px)` | `semantic/secondaryLine` 1px |

**scroll=on 전환 시점**: 스크롤 컨테이너의 `scrollTop > 16px`

---

## 뒤로가기

- 아이콘: `ic_back` (`icon.md` 참조)
- 크기: `size2`
- 클릭 시 이전 페이지(상위 depth)로 이동 — 라우터의 이전 경로로 직접 이동

---

## textOverflow

타이틀 텍스트가 길 경우 `text-overflow: ellipsis` 처리합니다.
titleWrap이 `flex: 1`이므로 buttonWrap 영역을 침범하지 않아요.

---

## Props 충돌 규칙

- `button1` / `button2`: `type=button`에서만 유효
- `icon1` / `icon2` / `icon3`: `type=icon`에서만 유효

---

## 접근성

- `ic_back` 대체텍스트: `"뒤로가기"`
- icon1 / icon2 / icon3 대체텍스트: 각 아이콘의 기능을 나타내는 텍스트로 지정 (`icon.md` 참조)
- 키보드: Tab으로 버튼 포커스 이동

---
_updated: 2026-04-01_
