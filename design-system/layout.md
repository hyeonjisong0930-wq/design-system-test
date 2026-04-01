# Layout

> 참조 토큰: `tokens/spacing.md`, `tokens/color.md`

모바일-웹 반응형 서비스를 위한 레이아웃 가이드입니다.
브레이크포인트 기준과 max-width 토큰을 정의합니다.

---

## Principle

1. **Mobile-first** — 모바일 기준으로 작성 후 tablet → desktop 순으로 확장합니다.
2. **Column 기반** — 각 breakpoint의 column 수에 맞춰 컴포넌트가 재배치됩니다.
3. **Fluid Width** — 컨텐츠는 `max-width` 토큰으로 제한하고, 좌우 padding으로 여백 처리합니다.
4. **Component size** — 모바일은 `size="lg"`, tablet 이상은 `size="md"`를 기본값으로 사용합니다.
5. **Full-width 버튼** — 모바일에서만 허용합니다. tablet 이상은 `fit-content`를 사용합니다.

---

## Breakpoint

| name    | range       | columns | gutter | margin |
|---------|-------------|---------|--------|--------|
| mobile  | ~ 767px     | 4       | 16px   | 16px   |
| tablet  | 768~1023px  | 8       | 20px   | 24px   |
| desktop | 1024px ~    | 12      | 24px   | 32px   |

### CSS 미디어쿼리 기준 (min-width, mobile-first)

```css
/* mobile: 기본값 (미디어쿼리 없음) */

@media (min-width: 768px)  { /* tablet  */ }
@media (min-width: 1024px) { /* desktop */ }
```

---

## Max-width 토큰

페이지 용도에 따라 토큰을 선택합니다.
네이밍은 camelCase를 사용합니다.

| token                   | mobile | tablet | desktop  | 용도                         |
|-------------------------|--------|--------|----------|------------------------------|
| `layoutMaxWidthCompact` | 100%   | 100%   | 840px    | 폼, 단일 콘텐츠 페이지       |
| `layoutMaxWidthFluid`   | 100%   | 100%   | 100%     | 대시보드, 데이터 집약 화면   |

### 구현 예시

```css
/* 토큰 선언 */
:root {
  --layoutMaxWidthCompact: 840px;
  --layoutMaxWidthFluid: 100%;
}

/* compact 레이아웃 (폼 페이지) */
.layout-compact {
  width: 100%;
  max-width: var(--layoutMaxWidthCompact);
  margin: 0 auto;
  padding: 0 32px;
}

/* fluid 레이아웃 (대시보드) */
.layout-fluid {
  width: 100%;
  max-width: var(--layoutMaxWidthFluid);
  padding: 0 32px;
}
```

### React 사용 예시

```tsx
// compact — 폼 페이지
<div style={{ maxWidth: 'var(--layoutMaxWidthCompact)', margin: '0 auto', padding: '0 32px' }}>
  <PatientForm />
</div>

// fluid — 대시보드
<div style={{ maxWidth: 'var(--layoutMaxWidthFluid)', padding: '0 32px' }}>
  <Dashboard />
</div>
```

---

## Component Size 분기

breakpoint에 따라 컴포넌트 size prop을 전환합니다.
CSS override가 아닌 **props 방식**을 권장합니다.

```tsx
const isMobile = useBreakpoint('mobile'); // ~ 767px

<Button size={isMobile ? 'lg' : 'md'}>확인</Button>
<TextField size={isMobile ? 'lg' : 'md'} />
```

| component | mobile | tablet 이상 |
|-----------|--------|-------------|
| Button    | `lg`   | `md`        |
| TextField | `lg`   | `md`        |

---

## 컴포넌트 나란히 배치 규칙

인풋(TextField, Select)과 버튼을 가로로 나란히 배치할 때 **같은 size를 사용해야 합니다.**
서로 다른 size 조합은 금지입니다.

| 인풋 size | 버튼 size | 버튼 높이 |
|---|---|---|
| `large` | `large` | 인풋 높이(`size5`)에 맞춤 — 버튼 height를 `size5`로 지정 |
| `medium` | `medium` | `size3` |

`large` 인풋과 `large` 버튼을 나란히 배치할 경우, 버튼의 기본 높이(`size4`)가 아닌 인풋 높이(`size5`)에 맞춰 버튼 height를 재지정합니다.

---

## ❌ 구현 금지 사항

- breakpoint 수치 하드코딩 금지 → CSS 변수 또는 미디어쿼리 기준값 사용
- max-width 수치 직접 입력 금지 → `layoutMaxWidthCompact`, `layoutMaxWidthFluid` 토큰 사용
- desktop에서 버튼 `width: 100%` 사용 금지
- 컴포넌트 내부에서 gutter/margin 임의 정의 금지 → 레이아웃 wrapper에서만 처리
- size prop 분기를 CSS `@media`로 처리 금지 → JS 레벨에서 props로 전달
