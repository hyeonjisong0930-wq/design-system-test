# ButtonGroup

화면 하단에 고정 배치되는 액션 버튼 묶음 컴포넌트.
단일 버튼이 아닌 메인 액션과 보조/대체 액션을 함께 제공할 때 사용합니다.

---

## Props

| prop | type | default |
|---|---|---|
| `type` | `strong` \| `neutral` \| `compactWeb` \| `cancel` | `strong` |
| `stickyBg` | `boolean` | `true` |
| `alternativeAction` | `boolean` | `false` |
| `subAction` | `boolean` | `false` |
| `slot` | `boolean` | `false` |

---

## Type

| type | 레이아웃 | 사용 맥락 |
|---|---|---|
| `strong` | 버튼 세로 쌓기 | 주요 액션을 가장 강하게 강조 |
| `neutral` | 버튼 가로 나열 | 두 액션의 위계가 비슷하거나 선택지를 동등하게 제공 |
| `compactWeb` | 설명 + 버튼 한 줄 가로 배치 | 웹 환경 또는 공간이 제약된 상황 |
| `cancel` | 단일 버튼 | 메인 액션 없이 탈출 수단만 필요할 때 |

---

## Boolean Props 제약

| prop | 사용 가능 type |
|---|---|
| `alternativeAction` | `strong`, `neutral`, `compactWeb` |
| `subAction` | `strong`, `neutral`, `compactWeb` |
| `slot` | `strong`, `neutral`, `compactWeb` |
| `cancel` | 위 3가지 props 모두 미지원 |

---

## 레이아웃 구조

### 공통

- 컨테이너 padding: `space4` 사방
- 버튼은 `button.md` 참조

### type별 버튼 배치

| type | 방향 | 버튼 너비 | gap |
|---|---|---|---|
| `strong` | vertical | 100% | `space2` |
| `neutral` | horizontal | flex: 1 균등 분할 | `space2` |
| `compactWeb` | horizontal — buttonGroupSlot flex:1, 버튼 shrink-0 | fit-content | `space2` |
| `cancel` | vertical | 100% | `space2` |

### buttonGroupSlot

`description=true`일 때 buttonWrap 위(strong, neutral, cancel) 또는 buttonWrap 내부 좌측(compactWeb)에 배치되는 슬롯 컴포넌트입니다.

| type | align | 내용 | 배치 |
|---|---|---|---|
| `description` | `center` | 설명 텍스트 | strong, neutral, cancel — buttonWarp 위, 가운데 정렬 |
| `description` | `left` | 설명 텍스트 | compactWeb — buttonWarp 내부 좌측, flex:1 |
| `check` | `left` | Checkbox 컴포넌트 | 좌측 정렬 |

**슬롯 텍스트 스타일**
- 폰트: `Subhead (R)`
- 색상: `semantic/onSurface40`

### subAction 스타일

버튼 컴포넌트를 사용하지 않고 텍스트 레벨로 직접 구성합니다.

- 배경 없음, border 없음
- 폰트: `Body (R)`
- 색상: `semantic/onSurface0`
- padding: 상하 `space3`, 좌우 없음

---

## stickyBg 구현 규칙

ButtonGroup은 화면 하단에 `position: sticky; bottom: 0`으로 고정합니다.
`stickyBg=true`일 때 버튼 컨테이너 위로 두 레이어가 `position: absolute`로 배치됩니다.

### 배경 레이어 구조 (위에서 아래)

```
[gradientBG] 높이 24px — 버튼 컨테이너 상단 바깥으로 -24px 확장
[background] 버튼 영역 전체 — semantic/background 토큰
```

### gradientBG 규칙

- 방향: 위 → 아래
- `linear-gradient(to bottom, rgba(배경색, 0.96) 0%, rgba(배경색, 0) 100%)`
- 기본값: `rgba(255, 255, 255, 0.96)` → `rgba(255, 255, 255, 0)`
- 페이지 배경색이 흰색이 아닌 경우 배경색에 맞게 변경 필요

### background 규칙

- 기본값: `semantic/background`
- 페이지 배경색이 다른 경우 해당 배경색 토큰으로 변경

### 스크롤 컨테이너 하단 여백

마지막 콘텐츠가 ButtonGroup에 가려지지 않도록
스크롤 컨테이너에 `padding-bottom`을 적용합니다.

ButtonGroup 높이 + gradientBG 24px를 합산한 값을 기준으로 계산합니다.

| 구성 | ButtonGroup 높이 | padding-bottom |
|---|---|---|
| 기본 (mainAction only) | 84px | 108px |
| + alternativeAction | 144px | 168px |
| + subAction | 116px | 140px |
| + description | 128px | 152px |

---

## customizeButton

기본 type 외 버튼 색상 커스텀이 필요한 경우 버튼 컴포넌트를 직접 조합하여 사용합니다.
카드 내부나 인라인 버튼은 ButtonGroup이 아닌 버튼 컴포넌트를 직접 사용합니다.

---
_updated: 2026-04-01_
