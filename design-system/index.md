# Design System

---

## 폴더 구조

```
design-system/
  index.md                   ← 지금 이 파일

  guidelines/
    ux-principles.md         ← 설계 방향 및 플랫폼별 가이드라인
    ux-writing.md            ← 텍스트 작성 원칙

  tokens/
    color.md
    shape.md
    typography.md

  assets/
    icon.md
    icon/

  layout.md

  components/
    button.md
    button-group.md
    textfield.md
    select.md
    checkbox-radio.md
    titlebar.md
```

---

## 읽기 순서

화면을 구현하기 전에 아래 순서로 읽습니다.

1. `guidelines/ux-principles.md`
2. `tokens/color.md`
3. `tokens/shape.md`
4. `tokens/typography.md`
5. `assets/icon.md`
6. `layout.md`
7. 구현할 컴포넌트 MD 파일

텍스트를 작성할 때는 `guidelines/ux-writing.md` 추가 참조

---

## 금지 사항

- 색상 hex, rgb 직접 사용 금지 — 반드시 semantic 토큰 사용
- 간격, 크기 px 직접 지정 금지 — space / size 토큰 사용 (토큰에 없는 고정값은 주석 필수)
- 폰트 크기, 줄 높이 임의 지정 금지 — typography 토큰 사용
- `assets/icon.md` 목록 외 아이콘 임의 사용 금지 — 신규 생성 시 터미널 출력 후 등록 필요
- 컴포넌트 MD에 없는 props 임의 추가 금지
- 컴포넌트 내부 스타일 외부에서 덮어쓰기 금지
- `!important` 사용 금지
- 인라인 스타일 사용 금지 (예외적 경우 주석 필수)

---
_updated: 2026-04-01_
