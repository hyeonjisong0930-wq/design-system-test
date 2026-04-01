# Icon

아이콘은 의미를 전달하거나 액션을 유도할 때 사용합니다.
텍스트 없이 단독으로 사용할 경우 반드시 대체텍스트를 제공해야 합니다.
장식 목적으로만 사용할 경우 `aria-hidden="true"` 처리합니다.

---

## 아이콘 목록

| 이름 | 대체텍스트 | 선택 상태 | 사용처 |
|---|---|---|---|
| `ic_loading` | 로딩중 | — | 로딩 상태 표시 |
| `ic_checkbox_on` | 체크박스 | 선택됨 | Checkbox 컴포넌트 |
| `ic_checkbox_off` | 체크박스 | 선택안됨 | Checkbox 컴포넌트 |
| `ic_checkbox_indeterminate` | 불확실체크박스 | — | Checkbox 컴포넌트 (indeterminate) |
| `ic_radio_on` | 라디오 | 선택됨 | Radio 컴포넌트 |
| `ic_radio_off` | 라디오 | 선택안됨 | Radio 컴포넌트 |
| `ic_visibility_off` | 공개켜기 | 선택안됨 | TextField — 비밀번호 숨김 상태 |
| `ic_visibility` | 공개끄기 | 선택됨 | TextField — 비밀번호 공개 상태 |
| `ic_arr_open` | 펼치기 / 접기 | — | Select — 드롭다운 방향 표시, focus 시 180도 회전 |
| `ic_back` | 뒤로가기 | — | TitleBar — 이전 페이지 이동 |
| `ic_more` | 더보기 | — | TitleBar icon type |
| `ic_search` | 검색 | — | TitleBar icon type, 검색 진입 |
| `ic_share` | 공유하기 | — | TitleBar icon type, 공유 액션 |
| `ic_close` | 닫기 | — | 모달 닫기, OX 표시의 X — 반드시 텍스트와 함께 사용 |
| `ic_edit` | 쓰기 | — | 기록, 편집, 수정 액션 |
| `ic_error` | 에러,삭제됨 | — | 에러 상태, 삭제 완료 표시 |
| `ic_check_circle` | 확인됨 | — | 완료, 성공 상태 표시 |
| `ic_notification` | 알림 | — | 알림 진입 |
| `ic_menu` | 메뉴 | — | 메뉴 진입 |
| `ic_copy` | 복사 | — | 복사 액션 |
| `ic_announce` | 공지 | — | 공지 진입 |
| `ic_upload` | 업로드 | — | 파일 업로드 |
| `ic_delete` | 삭제 | — | 삭제 액션 |
| `ic_calendar` | 달력펼치기 | — | 날짜 선택 진입 |
| `ic_download` | 다운로드 | — | 파일 다운로드 |
| `ic_add` | 추가하기 | — | 항목 추가 액션 |

---

## 크기

| token | 사용처 |
|---|---|
| `size1` | 보조 아이콘, 인라인 아이콘 (16px) |
| `size2` | 기본 아이콘, 버튼 아이콘 (24px) |

---

## 사용 규칙

- 아이콘 색상은 `fill="currentColor"` 사용 — 부모 요소의 color 토큰으로 제어
- SVG 파일 내 `fill="black"` → `fill="currentColor"`로 교체 필수
- 아이콘 크기는 size 토큰으로만 지정 — px 직접 지정 금지
- 목록에 없는 아이콘이 필요한 경우 `fill="currentColor"` 기준으로 SVG를 직접 생성하고, 구현 완료 후 터미널에 아래 형식으로 출력
  ```
  ⚠️ 신규 아이콘 생성됨: ic_[name] / 대체텍스트: [text] — icon.md 및 피그마 등록 필요
  ```

---

## 클릭 / 터치 영역

아이콘 자체 크기(`size2` = 24px)와 별도로 클릭 영역을 확보합니다.
padding으로 최소 44×44px 영역을 확보합니다.

---
_updated: 2026-04-01_
