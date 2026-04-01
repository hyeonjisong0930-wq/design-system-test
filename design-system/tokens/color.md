# Color

색상 토큰은 Primitive → Semantic 2계층 구조로 관리합니다.
컴포넌트 구현 시 반드시 **Semantic 토큰만** 참조합니다. Primitive 토큰 직접 사용 금지.
네이밍은 camelCase를 사용합니다.

---

## Primitive

브랜드 팔레트의 원본 색상값입니다. Semantic 토큰의 참조 소스로만 사용합니다.

### Neutral

| token                    | value     |
|--------------------------|-----------|
| `primitive/neutral/100`  | `#ffffff` |
| `primitive/neutral/98`   | `#f6f7f8` |
| `primitive/neutral/80`   | `#d3d5da` |
| `primitive/neutral/70`   | `#babdc5` |
| `primitive/neutral/60`   | `#80848e` |
| `primitive/neutral/40`   | `#606571` |
| `primitive/neutral/25`   | `#33353d` |
| `primitive/neutral/20`   | `#2a2b32` |
| `primitive/neutral/10`   | `#17181c` |
| `primitive/neutral/0`    | `#0a0a0a` |

### Blue

| token                      | value     |
|----------------------------|-----------|
| `primitive/blue/98`        | `#e0f9ff` |
| `primitive/blue/90`        | `#add7ff` |
| `primitive/blue/80`        | `#78b4ff` |
| `primitive/blue/70`        | `#468eff` |
| `primitive/blue/60`        | `#1e69ff` |
| `primitive/blue/50`        | `#054bda` |
| `primitive/blue/40`        | `#03359e` |
| `primitive/blue/30`        | `#052262` |
| `primitive/blue/blue20`    | `#020f2f` |

### Red

| token                  | value     |
|------------------------|-----------|
| `primitive/red/98`     | `#ffebe2` |
| `primitive/red/90`     | `#ffbfb1` |
| `primitive/red/80`     | `#ff8f7e` |
| `primitive/red/70`     | `#f85e4e` |
| `primitive/red/60`     | `#da3024` |
| `primitive/red/50`     | `#b00c08` |
| `primitive/red/40`     | `#800705` |
| `primitive/red/30`     | `#500a06` |
| `primitive/red/20`     | `#260503` |

### Yellow

| token                      | value     |
|----------------------------|-----------|
| `primitive/yellow/98`      | `#fffcf0` |
| `primitive/yellow/90`      | `#fef4cd` |
| `primitive/yellow/80`      | `#fee99a` |
| `primitive/yellow/70`      | `#fde481` |
| `primitive/yellow/60`      | `#fddc5b` |
| `primitive/yellow/50`      | `#fccf1c` |
| `primitive/yellow/40`      | `#e3b503` |
| `primitive/yellow/30`      | `#b08d02` |
| `primitive/yellow/20`      | `#655001` |

### Green

| token                    | value     |
|--------------------------|-----------|
| `primitive/green/98`     | `#dfffe5` |
| `primitive/green/90`     | `#a9eab6` |
| `primitive/green/80`     | `#6ad184` |
| `primitive/green/70`     | `#06b655` |
| `primitive/green/60`     | `#00982d` |
| `primitive/green/50`     | `#007712` |
| `primitive/green/40`     | `#00560b` |
| `primitive/green/30`     | `#003509` |
| `primitive/green/20`     | `#001804` |

### Purple

| token                    | value     |
|--------------------------|-----------|
| `primitive/puple/98`     | `#feeeff` |
| `primitive/puple/90`     | `#e2c3ff` |
| `primitive/puple/80`     | `#c995ff` |
| `primitive/puple/70`     | `#b063ff` |
| `primitive/puple/60`     | `#952fff` |
| `primitive/puple/50`     | `#7600d8` |
| `primitive/puple/40`     | `#54019d` |
| `primitive/puple/30`     | `#340a61` |
| `primitive/puple/20`     | `#17052f` |

---

## Semantic

역할 기반 색상 토큰입니다. **컴포넌트 구현 시 이 토큰만 사용합니다.**

### Surface / Text

| token                    | primitive 참조          | 사용 맥락                        |
|--------------------------|-------------------------|----------------------------------|
| `semantic/background`    | `primitive/neutral/100` | 컴포넌트 배경 (기본)             |
| `semantic/surface`       | `primitive/neutral/98`  | 카드, 섹션 배경                  |
| `semantic/onSurface0`    | `primitive/neutral/0`   | 기본 텍스트, 아이콘              |
| `semantic/onSurface40`   | `primitive/neutral/40`  | 보조 텍스트, label, placeholder  |
| `semantic/onSurface60`   | `primitive/neutral/60`  | placeholder, hint 텍스트         |
| `semantic/line`          | (직접 정의)             | 기본 border                      |
| `semantic/secondaryLine` | (직접 정의)             | 구분선, 테이블 row border         |
| `semantic/disabled`      | `primitive/neutral/80`  | disabled 상태 텍스트, 아이콘     |

### Primary

| token                    | primitive 참조      | 사용 맥락                    |
|--------------------------|---------------------|------------------------------|
| `semantic/primary`       | `primitive/blue/60` | 주요 액션 버튼, focus border  |
| `semantic/primaryStrong` | `primitive/blue/50` | primary hover 상태            |

### Error

| token                  | primitive 참조     | 사용 맥락               |
|------------------------|--------------------|-------------------------|
| `semantic/error`       | `primitive/red/50` | error border, errorText |
| `semantic/errorStrong` | `primitive/red/40` | error hover 상태        |

### Inverse

| token                | primitive 참조          | 사용 맥락                  |
|----------------------|-------------------------|----------------------------|
| `semantic/inverse0`  | `primitive/neutral/100` | dark 배경 위 기본 텍스트   |
| `semantic/inverse40` | `primitive/neutral/80`  | dark 배경 위 보조 텍스트   |
| `semantic/inverse60` | `primitive/neutral/70`  | dark 배경 위 hint 텍스트   |

---

## ❌ 구현 금지 사항

- hex 값 직접 입력 금지 → 반드시 semantic 토큰 변수 사용
- primitive 토큰 직접 참조 금지 → semantic 토큰을 통해서만 사용
- 새 색상 필요 시 primitive 팔레트에서 선택 → semantic 토큰 등록 후 사용
- 색상으로만 정보 전달 금지 → 텍스트, 아이콘 등 다른 수단과 함께 사용

---
_updated: 2026-03-31_
