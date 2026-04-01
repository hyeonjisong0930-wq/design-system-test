# Typography

## 기본 원칙

1. 기본 글꼴: **Pretendard Variable**
2. 웹 환경 전역 설정: `font-smoothing: antialiased`
3. 단위: `rem` 기본 (1rem = 16px)
4. 숫자 고정폭: `font-feature-settings: 'lnum' 1, 'tnum' 1` 전역 적용 — 숫자를 고정폭으로 렌더링

---

## 스케일

weight 표기 — B: Bold (700) / M: Medium (500) / R: Regular (400)

| token          | size      | px   | weight | line-height | note |
|----------------|-----------|------|--------|-------------|------|
| `Title (B)`    | 1.75rem   | 28px | 700    | 1.28        |      |
| `Title (R)`    | 1.75rem   | 28px | 400    | 1.28        |      |
| `Large (B)`    | 1.25rem   | 20px | 700    | 1.3         |      |
| `Large (R)`    | 1.25rem   | 20px | 400    | 1.3         |      |
| `Body (B)`     | 1rem      | 16px | 700    | 1.5         |      |
| `Body (R)`     | 1rem      | 16px | 400    | 1.5         |      |
| `Subhead (B)`  | 0.875rem  | 14px | 700    | 1.43        |      |
| `Subhead (M)`  | 0.875rem  | 14px | 500    | 1.43        |      |
| `Subhead (R)`  | 0.875rem  | 14px | 400    | 1.43        |      |
| `Caption (B)`  | 0.75rem   | 12px | 700    | 1.34        |      |
| `Caption (R)`  | 0.75rem   | 12px | 400    | 1.34        |      |

---

## Variables 토큰 이름

Figma Variables에 등록된 토큰 이름입니다. 컴포넌트 description에서 이 이름으로 참조합니다.

| Variables 이름              | 값    |
|-----------------------------|-------|
| `Font Size/Title_size`      | 28px  |
| `Font Size/Large_size`      | 20px  |
| `Font Size/Body_size`       | 16px  |
| `Font Size/Subhaed_size`    | 14px  |
| `Font Size/Caption_size`    | 12px  |
| `Line Height/Title_height`  | 36px  |
| `Line Height/Large_height`  | 26px  |
| `Line Height/Body_height`   | 24px  |
| `Line Height/Subhaed_height`| 20px  |
| `Line Height/Caption_height`| 16px  |


---

## ❌ 구현 금지 사항

- 폰트 크기 px 직접 입력 금지 → Variables 토큰 참조 또는 rem 단위 사용
- 정의된 스케일 외 임의 폰트 크기 사용 금지
- font-weight: Regular(400), Medium(500), Bold(700) 외 사용 금지
- Caption 계열 외 `font-feature-settings` 임의 적용 금지
