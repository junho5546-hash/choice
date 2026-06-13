# 체크리스트 - 선택의 길 보드게임 (선생님 로그인 + Firebase 연동)

- [x] 시작화면: 모둠 번호/모둠원 수 입력, "선생님" 버튼
- [x] 선생님 버튼 → 비밀번호(1234) 모달 → 통과 시 교사 화면
- [x] 학생 게임화면: 샘플 상황카드 3개, 선택 → 결과(돈/시간/마음 변화)
- [x] 결과 요약화면: 모둠원별 최종 점수 + 캐릭터
- [x] Firebase Firestore 연동: firebaseConfig 자리 표시 + 진행상황/결과 쓰기
- [x] 교사 대시보드: 모둠별 진행상황 + 결과 실시간(onSnapshot) 표시
- [x] 동작 확인 (node --check로 JS 문법 점검 완료)
- [x] Firebase 설정 방법 안내 (index.html 상단 주석 + 아래 설명)

## 추가 작업 - 모둠원 개별 진행 (각자 패드)

- [x] 시작화면에 "내 번호"(모둠 내 학생 번호) 선택 추가, 모둠원 수에 맞춰 선택지 갱신
- [x] 학생 진행을 1인 기준으로 재구성 (studentIdx/차례 제거, cardIdx만 사용)
- [x] Firestore 구조 변경: `groups/{모둠번호}` (메타) + `groups/{모둠번호}/students/{내번호}` (학생별 진행상황)
- [x] 결과화면: 내 결과 + 모둠 친구들 결과를 onSnapshot으로 실시간 표시 (친구가 끝나면 갱신)
- [x] 캐릭터 판정을 "현재까지 완료한 모둠원" 기준으로 재계산하도록 변경
- [x] 교사 대시보드: 모둠 목록 → 모둠 선택 시 해당 모둠 학생별 진행상황/결과 표 표시
- [x] node --check로 JS 문법 점검 완료
- [x] 실제 Firebase 프로젝트("choice-ece24") firebaseConfig 값 index.html에 입력
- [x] index.html 누락된 닫는 태그(`</script></body></html>`) 추가
- [ ] 실제 Firebase 프로젝트로 다인원 동시 접속 테스트 (사용자 작업)
- [ ] Firestore 보안 규칙이 테스트 모드(읽기/쓰기 허용)인지 확인 (사용자 작업)

## 추가 작업 - 시작화면 입력 변경 (모둠 선택 + 이름)

- [x] 시작화면: "모둠 번호" 입력 → 1~5모둠 선택 드롭다운으로 변경
- [x] 시작화면: "이름" 텍스트 입력 추가(예시 "이창민"), 빈 값일 때 안내 메시지
- [x] "모둠원 수"/"내 번호" 질문 및 관련 로직(updateMyNumOptions) 제거
- [x] state/initState/Firestore 구조에서 groupSize·myNum·studentNum 제거, 이름 기반으로 변경
- [x] 결과화면·교사화면을 고정 인원 루프 대신 실제 학생 문서 기준으로 동적 표시
- [x] node --check로 JS 문법 점검 완료
- [x] 사용자가 변경사항 git add/commit/push (통합 커밋 bcc2852로 푸시 완료)

## 추가 작업 - 상황 카드 5종 교체 + 교사 카드 선택

- [x] ALL_CARDS를 새 상황 카드 5종(문구점/주말 나들이/다음 주 준비/진로 체험/남은 용돈)으로 교체, 처음 용돈 START_MONEY = 15000원
- [x] 교사 대시보드에 카드 선택 체크박스(기본 전체 선택) + 저장 버튼 추가
- [x] `settings/cards` 문서에 `{ active: boolean[5], updatedAt }` 저장, getActiveCardFlags()로 조회
- [x] 게임 시작 시 활성 카드만 CARDS에 반영(필터), 진행 중인 학생은 시작 시점의 카드 구성 유지
- [x] 결과/교사 화면 "카드 X/Y" 표시에 학생별 cardCount 사용하도록 변경
- [x] 누락된 `</script></body></html>` 중복 블록 제거 (기존 버그)
- [x] node --check로 JS 문법 점검 완료
- [x] 사용자가 변경사항 git add/commit/push (통합 커밋 bcc2852로 푸시 완료)

## 추가 작업 - 결과 화면 탐구 질문 변경 + 선택 기록 표시

- [x] 탐구 질문 3개로 교체("왜 친구들마다 결과가 다를까요?" 등), 기존 4번 질문 제거
- [x] 학생별 선택 기록(state.choices)을 추적해 Firestore에 저장(`choices` 필드)
- [x] 결과 화면에서 각 학생 카드별로 "선택 기록"(카드 → 고른 선택지) 목록 표시
- [x] 사용자가 변경사항 git add/commit/push (통합 커밋 bcc2852로 푸시 완료)

## 추가 작업 - 탐구 질문 재변경 + 답변 예시 추가

- [x] 탐구 질문 3개를 새 문항(돈/시간/마음 결과, 좋았던/아쉬웠던 선택, 다시 고른다면)으로 교체
- [x] 질문 아래에 빈칸 채우기 형식의 "답변 예시" 3개를 빨간색 텍스트로 추가
- [x] 사용자가 변경사항 git add/commit/push (통합 커밋 bcc2852로 푸시 완료)

## 추가 작업 - 화면 레이아웃 정리 (다단 배치)

- [x] 탐구 질문/답변 예시를 2단(좌: 질문, 우: 답변 예시) 레이아웃으로 변경
- [x] 시작화면: "모둠 선택"과 "이름" 입력을 가로로 나란히 배치
- [x] 사용자가 변경사항 git add/commit/push (통합 커밋 bcc2852로 푸시 완료)

## 추가 작업 - 탐구질문/답변 정렬 + 교사 학생 결과 삭제

- [x] 탐구 질문/답변 예시를 grid 2단(행별 자동 높이 맞춤)으로 재구성, 굵은 폰트 적용
- [x] Firestore deleteDoc import 추가
- [x] 교사 모둠 상세 표에 "삭제" 버튼 열 추가, 클릭 시 해당 학생 문서 삭제(`groups/{groupId}/students/{name}`)
- [x] node --check로 JS 문법 점검 완료
- [x] 사용자가 변경사항 git add/commit/push (통합 커밋 bcc2852로 푸시 완료)

## 추가 작업 - 시작화면 꾸미기 + 인사이트 박스 정리

- [x] 제목(h1) 폰트 크게, 로고 이모지 크게
- [x] 시작화면에 게임 소개 문구(이모지 + 설명) 추가
- [x] 이름 입력칸(input[type=text])에 모둠 선택(select)과 동일한 테두리 스타일 적용
- [x] 시작화면 라벨에 이모지 추가(👥 모둠 선택, ✏️ 이름), 버튼에 이모지 추가(🚀 게임 시작)
- [x] 인사이트 박스: "탐구 질문"/"✏️ 답변 예시" 헤더 행만 제거(질문 3개·답변 예시 3개 내용은 그대로 유지), 한 줄 위로 당김
- [x] 사용자가 변경사항 git add/commit/push (통합 커밋 bcc2852로 푸시 완료)

## 추가 작업 - 교사 화면 결과 카드형 표시

- [x] `renderStudentCard(s, opts)` 공통 함수 추출 (meName/characters/showDelete 옵션)
- [x] `renderResultSummary`(학생 결과화면)가 renderStudentCard 사용하도록 변경
- [x] `#teacher-group-detail`의 표(`#teacher-detail-table`)를 카드형(`.row#teacher-detail-cards`)으로 교체
- [x] 교사 화면에도 학생 결과화면과 동일한 인사이트 박스(탐구 질문/답변 예시) 추가
- [x] `renderTeacherDetail`이 renderStudentCard로 카드 렌더링 + 삭제 버튼(.btn-delete-student) 연결 유지
- [x] node --check로 JS 문법 점검 완료
- [x] 사용자가 변경사항 git add/commit/push (통합 커밋 bcc2852로 푸시 완료)

## 추가 작업 - 교사 화면 "결과 삭제" 버튼 동작 안 함 버그 수정

- [x] 삭제 버튼의 `data-name`을 `s.name`(이름 필드) 대신 `s.id`(실제 Firestore 문서 ID)로 변경 - 과거 데이터는 문서ID와 name 필드가 달라 삭제가 조용히 무시되던 문제
- [x] `showTeacherGroupDetail`의 onSnapshot에서 `map[d.id] = { ...d.data(), id: d.id }`로 문서ID 보존
- [x] `deleteStudent` 오류 시 `alert()`로 사용자에게 표시(기존엔 콘솔 로그만 남아 조용히 실패)
- [x] node --check로 JS 문법 점검 완료
- [ ] 사용자가 변경사항 git add/commit/push (커밋: 교사 화면 결과 삭제 버튼 버그 수정 - 문서ID 기준 삭제 + 오류 알림)
