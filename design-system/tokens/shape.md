# Shape

UI의 크기(size), 간격(space), 모서리 반경(radius) 등 레이아웃과 형태 스케일을 정의합니다.
모든 수치는 CSS Custom Property로 관리하며, 네이밍은 camelCase를 사용합니다.

---

## Space

패딩, 마진, 요소 간 간격에 사용합니다. 4px 그리드 기반입니다.

| token    | value | usage                                 |
|----------|-------|---------------------------------------|
| `space1` | 4px   | 아이콘과 텍스트 사이 간격             |
| `space2` | 8px   | 버튼 사이 간격                        |
| `space3` | 12px  | md 컴포넌트 내부 패딩, 인풋 사이 간격 |
| `space4` | 16px  | lg 컴포넌트 내부 패딩                 |
| `space5` | 24px  | 섹션 내부 패딩, 그룹 간 간격          |
| `space6` | 32px  | 모달 패딩, 주요 컨텐츠 블록           |
| `space7` | 40px  | 페이지 여백, 레이아웃 간격            |
| `space8` | 48px  | 섹션 구분, Hero 여백                  |
| `space9` | 56px  | 섹션 간 여백                          |

---

## Size

컴포넌트의 높이, 아이콘 크기 등 고정 치수에 사용합니다.

| token   | value | usage                          |
|---------|-------|--------------------------------|
| `size1` | 16px  | 아이콘 (small)                 |
| `size2` | 24px  | 아이콘 (default), sm 버튼 높이 |
| `size3` | 36px  | md 버튼, 인풋 높이             |
| `size4` | 52px  | lg 버튼 높이                   |
| `size5` | 62px  | lg 인풋 높이                   |

---

## Radius

모서리 반경에 사용합니다.

| token       | value | usage                  |
|-------------|-------|------------------------|
| `radius1`   | 4px   | chip, badge, tooltip   |
| `radius2`   | 8px   | md 버튼, 인풋          |
| `radius3`   | 12px  | lg 버튼, 인풋, md 카드 |
| `radius4`   | 24px  | lg 카드, 모달          |
| `radius999` | 999px | 아바타                 |

---

## ❌ 구현 금지 사항

- 수치 하드코딩 금지 → 반드시 토큰 변수 사용
- 토큰에 없는 임의 수치 입력 금지 → 새 수치가 필요하면 토큰 추가 후 사용
- 아이콘 크기 임의 px 지정 금지 → `size1`(small), `size2`(default) 사용
- `border-radius: 50%` 사용 금지 → 원형은 `radius999` 사용

---
_updated: 2026-03-31_
