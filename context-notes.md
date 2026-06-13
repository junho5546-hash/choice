# 컨텍스트 노트 - 선택의 길 보드게임

## 결정 사항
- 기존 앱 소스가 없어 새로 제작 (스크린샷 컨셉 참고).
- 이번 작업 핵심: ① 첫화면 "선생님" 버튼 → 비밀번호 1234 → 교사 화면, ② Firebase(Firestore)로 실시간 공유.
- 단일 HTML 파일(index.html)로 제작 (Firebase JS SDK는 CDN 모듈 방식 사용).
- 상황 카드 콘텐츠는 `selection_maze_game.html`(원본 프로토타입)의 4개 라운드(문구점/급식 데이/준비물/생일 선물)를 가져와 재구성. CARDS 배열에 포함.
- 선택지 가격은 양수로 표시(빼기 기호 없음), 0원이면 "변화 없음". 시간/마음은 선택 전 +?/-? 힌트만 노출.
- 가진 돈보다 비싼 선택지는 비활성화(클릭 불가, "돈이 부족해요" 표시).
- 캐릭터(스타일) 판정은 모둠원 간 상대 비교(최댓값) 방식으로 변경 - selection_maze_game.html의 styleFor() 로직 참고.

## 데이터 구조 (Firestore)
- 컬렉션 `groups`, 문서ID = 모둠 번호(예: "1")
  - groupSize: 모둠원 수
  - students: [{ name, money, time, mind, step, finished, character, choices: [] }]
  - updatedAt

## 교사 화면
- groups 컬렉션 전체를 onSnapshot으로 구독
- 모둠별 진행 단계(step) + 최종 결과(완료된 학생의 money/time/mind/character) 표시

## TODO (사용자 작업 필요)
- Firebase 콘솔에서 프로젝트 생성 → Firestore 데이터베이스 생성(테스트 모드)
- 웹 앱 등록 후 firebaseConfig 값을 index.html 상단 주석 부분에 입력
- Firestore 보안 규칙은 테스트 모드(누구나 읽기/쓰기) 기준으로 안내, 운영 시 규칙 강화 필요

## 추가 결정 사항 - 모둠원 개별 진행 (각자 패드)

- 요청: 모둠 학생들이 각자 자기 패드에서 실행하고, 다 끝나면 모둠 친구들의 결과를 볼 수 있게. 교사는 모둠을 선택하면 그 모둠 학생들의 결과를 봄.
- 기존 "한 기기 + 차례 돌리기(studentIdx)" 구조를 "기기 1대 = 학생 1명" 구조로 변경.
  - 시작화면에서 모둠 번호 + 모둠원 수 + "내 번호"(1~모둠원수)를 입력. 모둠원 수를 바꾸면 "내 번호" 선택지도 다시 채워짐.
  - `state`는 이제 학생 1명의 진행 상태만 가짐 (`cardIdx`, `money/time/mind`, `finished`).
- Firestore 구조 변경 (충돌 방지를 위해 학생별로 별도 문서 사용):
  - `groups/{모둠번호}`: `{ groupId, groupSize, updatedAt }` (모둠 메타데이터, 교사 화면의 모둠 목록용)
  - `groups/{모둠번호}/students/{내번호}`: `{ studentNum, name, money, time, mind, cardIdx, finished, updatedAt }` (학생별 진행상황, 본인 기기만 씀)
  - 여러 기기가 동시에 써도 서로 다른 문서/필드라 덮어쓸 위험 없음.
- 캐릭터(스타일) 판정: 기존에는 모둠 전체가 끝난 시점에 한 번 계산했지만, 이제는 학생마다 끝나는 시점이 다르므로 `computeCharacters()`를 "현재까지 완료(finished)한 학생들"만 모아 매번 재계산. 친구가 늦게 끝나면 onSnapshot으로 자동 갱신되어 캐릭터가 바뀔 수 있음.
- 결과화면(`screen-result`): 본인 결과 + 모둠 친구들 결과를 함께 카드로 표시. 아직 시작 안 한 학생은 "아직 시작하지 않았어요", 진행 중인 학생은 "진행 중 · 카드 X/4"로 표시. 내 카드는 `me-card` 스타일로 강조.
- 교사 대시보드: `groups` 컬렉션을 구독해 모둠 버튼 목록을 보여주고, 버튼 클릭 시 `groups/{groupId}/students` 서브컬렉션을 구독해 표 형태로 상세 표시(← 모둠 목록으로 돌아가기 가능).
- Firebase 미설정 상태(local-only)에서는 모둠 친구 결과를 볼 수 없으므로, 결과화면에 안내 문구(`notice-result`)를 표시하고 본인 결과만 카드로 보여줌.
- 알려진 한계: `groupSize`는 각 학생이 시작화면에서 직접 입력하므로, 모둠원끼리 다른 값을 입력하면 결과화면 표시 인원수가 서로 다를 수 있음 (교사 화면은 가장 최근에 저장된 `groups/{id}.groupSize` 기준). 학급에서 모둠원 수를 미리 통일해서 입력하도록 안내 필요.

## 추가 결정 사항 - 시작화면 입력 변경 (모둠 선택 + 이름)

- 요청: 시작화면에서 모둠 번호 입력 대신 1~5모둠 중 선택, 모둠원 수 질문 제거, "이름"을 직접 입력(예: 이창민).
- `select-group-id`(1~5 드롭다운) + `input-name`(텍스트) 으로 시작화면 변경. 이름이 비어 있으면 "이름을 입력해주세요." 안내 후 진행 차단.
- `state`에서 `groupSize`, `myNum`, `studentNum` 모두 제거. `initState(groupId, name)`으로 단순화.
- Firestore 구조 변경: `groups/{groupId}` 메타 문서 작성 중단, `groups/{groupId}/students/{이름}` 문서만 사용(문서ID = 학생 이름, "/"는 "_"로 치환).
- 결과화면/교사화면: 더 이상 정해진 모둠원 수가 없으므로 고정 인원 루프 대신 실제 존재하는 학생 문서를 모두 표시(이름 가나다순, 본인은 맨 위 + "(나)" 표시). `computeCharacters()`의 키도 `studentNum` → `name`으로 변경.
- 교사 대시보드: `groups` 컬렉션 구독 대신 "모둠 1"~"모둠 5" 고정 버튼 표시. 버튼 클릭 시 해당 모둠의 `students` 서브컬렉션 구독.
- 알려진 한계: 같은 모둠에서 이름이 같은 학생이 있으면 같은 문서를 공유(덮어씀). 학급에서 이름이 중복되지 않게 입력하도록 안내 필요(예: 이창민1, 이창민2 등).

## 추가 결정 사항 - Firebase 실제 프로젝트 연결

- 사용자가 Firebase 프로젝트 "choice"(project ID: choice-ece24) 생성 및 Firestore 데이터베이스 생성 완료.
- 웹 앱 등록 후 받은 firebaseConfig 값을 index.html의 placeholder에 입력 → FIREBASE_READY = true로 전환됨.
- Firebase 호스팅은 설정하지 않음(체크 해제) - Firestore 연동에는 불필요, 필요 시 추후 별도 설정.
- 부가 발견: index.html 파일 끝에 `</script></body></html>` 닫는 태그가 누락되어 있던 기존 버그를 발견, 추가함 (JS 로직 자체는 정상이었으나 HTML 문서가 닫히지 않은 상태였음).
- TODO: Firestore 보안 규칙이 테스트 모드(`allow read, write: if true`)인지 확인 필요 - 사용자가 캡처 보내면 확인.

## 추가 결정 사항 - 상황 카드 5종 교체 + 교사 카드 선택

- 요청: 새로 작성한 상황 카드 5종(문구점/주말 나들이/다음 주 준비/진로 체험/남은 용돈, 각 4개 선택지에 가격·시간·마음 명시)으로 교체. 처음 용돈 15,000원. 교사 화면에서 5개 카드 중 사용할 카드를 선택(기본 전체 선택), 저장하면 학생 화면에는 선택된 카드만 노출.
- `ALL_CARDS`(불변, 5개 전체)와 `let CARDS`(가변, 현재 세션에서 사용할 카드 목록)를 분리. 게임 시작(`btn-start`) 시 `getActiveCardFlags()`로 활성 카드 플래그를 받아 `CARDS = ALL_CARDS.filter(...)`로 교체. 모든 카드가 비활성화된 비정상 상태면 안전하게 `ALL_CARDS` 전체 사용.
- 새 카드에는 기존 `text`(선택 결과 설명) 필드를 의도적으로 생략 - 템플릿에서 `text`가 없어도 정상 동작하도록 처리.
- 카드 선택 설정은 Firestore `settings/cards` 문서에 `{ active: boolean[5], updatedAt }`로 저장. `getActiveCardFlags()`는 문서가 없거나 길이가 5가 아니면 기본값(전체 true)으로 폴백.
- 교사 대시보드 진입(`startTeacherDashboard`) 시 현재 설정을 불러와 체크박스에 반영(`renderCardCheckboxes`). 저장 버튼(`btn-save-cards`)은 1개 이상 선택을 강제하고, Firebase 미설정 시 저장 불가 안내.
- 알려진 동작: 교사가 설정을 바꿔도 이미 진행 중인 학생의 `CARDS`는 게임 시작 시점 값으로 고정됨(다음 시작부터 적용). 학생별로 사용한 카드 수가 다를 수 있으므로 학생 문서에 `cardCount`를 저장하고, 결과/교사 화면의 "카드 X/Y" 표시는 `s.cardCount || CARDS.length`를 사용.
- 부가 수정: 이전 세션에서 발견된 중복 `</script></body></html>` 블록(파일 끝부분에 두 번 적혀 있던 잔재)을 제거.

## 추가 결정 사항 - 결과 화면 탐구 질문 변경 + 선택 기록 표시

- 요청: 결과 화면(screen-result)의 탐구 질문을 새 3개 질문("왜 친구들마다 결과가 다를까요?", "돈을 가장 많이 아낀 선택이 항상 가장 좋은 선택일까요?", "돈, 시간, 마음을 함께 생각하는 것이 왜 더 좋은 선택이라고 할 수 있을까요?")으로 교체하고 기존 4번 질문 삭제. 또한 모둠원 간 토의를 위해 각 학생이 어떤 선택을 했는지 결과 화면에 표시.
- `state.choices`(배열)를 추가, `goNext()`에서 매 카드 선택 시 `{ cardTitle, emoji, label }`을 push. `initState`에서 `choices: []`로 초기화.
- `syncToFirebase()`와 `showResult()`의 Firebase 미설정 폴백 둘 다 `choices: state.choices`를 포함하도록 변경 → Firestore 학생 문서에 `choices` 필드 추가.
- `renderChoiceList(choices)` 헬퍼 추가: 선택 기록을 "이모지 카드제목 → 선택지 라벨" 목록(`<ul>`)으로 렌더링. 빈 배열이면 아무것도 출력하지 않음.
- `renderResultSummary()`에서 진행 중/완료 학생 카드 모두에 `renderChoiceList(s.choices)` 호출 추가 - 진행 중인 학생은 지금까지 고른 선택만, 완료한 학생은 전체 선택 기록이 표시됨.

## 추가 결정 사항 - 탐구 질문 재변경 + 답변 예시 추가

- 요청: 탐구 질문을 "(돈/시간/마음) 결과가 (높게/낮게) 나온 이유", "가장 (좋았던/아쉬웠던) 선택과 이유", "다시 고른다면 바꾸고 싶은 선택과 이유" 3개로 교체. 각 질문 아래에 학생이 채워 쓸 빈칸 형식의 답변 예시를 빨간색으로 표시.
- insight-box 안에 "✏️ 답변 예시" 소제목과 3개의 빈칸 채우기 문장(`color:#d33` 인라인 스타일)을 질문 아래에 추가. 별도 CSS 클래스 없이 인라인 색상으로 처리(기존 `.error-text`와 동일 색상 `#d33` 재사용).

## 추가 결정 사항 - 화면 레이아웃 정리 (다단 배치)

- 요청: 탐구 질문과 답변 예시를 다단으로 나눠 표시, 시작화면에서 "이름" 입력을 "모둠 선택" 옆으로 배치.
- insight-box 내부를 `display:flex; gap:24px;`인 2열 구조로 변경 - 왼쪽 열에 질문 3개, 오른쪽 열에 답변 예시(빨간색) 3개. 새 CSS 클래스 추가 없이 인라인 스타일로 처리.
- 시작화면(`screen-start`)의 "모둠 선택"과 "이름" 영역을 각각 `flex:1` div로 감싸고 부모를 `display:flex; gap:16px;`로 묶어 가로 2열 배치. `select`/`input`의 `width:100%` 스타일은 그대로 유지되어 각 열을 채움.

## 추가 결정 사항 - 탐구질문/답변 정렬 + 교사 학생 결과 삭제

- 요청: insight-box의 질문/답변 예시 행 높이를 맞추고 굵은 폰트로 표시. 교사 화면에서 학생별 결과를 삭제할 수 있게 추가.
- insight-box를 `display:flex` 2열 구조에서 `display:grid; grid-template-columns:1fr 1fr; gap:8px 24px; align-items:start;` 구조로 변경 - 질문/답변 쌍을 같은 grid row에 배치해 행 높이가 자동으로 맞춰짐(더 긴 쪽 기준으로 양쪽 행 높이 동일). 각 `<p>`에 `font-weight:bold` 적용, 답변 예시는 기존 `color:#d33` 유지. 상단에 "탐구 질문"/"✏️ 답변 예시" 헤더 행 추가.
- Firestore `deleteDoc`을 import 및 `fb` 객체에 추가.
- `currentTeacherGroupId` 모듈 전역 변수 추가 - `showTeacherGroupDetail(groupId)`에서 설정, 삭제 시 어느 모둠의 학생 문서를 지울지 식별하는 용도.
- `renderTeacherDetail()`의 표를 6열로 확장(기존 5열 + "삭제" 열). 각 행에 `<button class="btn btn-gray btn-delete-student" data-name="${s.name}">삭제</button>` 추가, 진행 중/완료 학생 모두 동일하게 삭제 버튼 표시(`colspan` 조정).
- `deleteStudent(name)` 비동기 함수 추가: `confirm()`으로 1차 확인 후 `fb.deleteDoc(fb.doc(db, "groups", String(currentTeacherGroupId), "students", name))` 호출. Firebase 미설정(`FIREBASE_READY=false`) 또는 `currentTeacherGroupId`가 없으면 아무 동작 안 함. 삭제 후에는 `onSnapshot` 구독이 자동으로 표를 갱신하므로 별도 리렌더 불필요.
- 알려진 동작: 삭제는 영구적이며 되돌릴 수 없음(별도 확인 다이얼로그만 있음). 학생이 같은 이름으로 다시 시작하면 새 문서가 생성되어 처음부터 다시 진행됨.

## 추가 결정 사항 - 시작화면 꾸미기 + 인사이트 박스 정리

- 요청: 제목을 크게 하고 게임 소개 문구 추가, 이름 입력칸을 모둠 선택과 같은 테두리로, 첫화면을 전반적으로 예쁘게, 인사이트 박스의 "탐구 질문" 항목 제거하고 "답변 예시"만 남기기.
- `.title h1` font-size 24px → 34px, `.logo` font-size 28px → 40px로 확대(제목/로고 모두 키움). `.subtitle`도 13px → 14px로 소폭 키움.
- CSS `select, input[type=number], input[type=password]{...}` 규칙에 `input[type=text]`를 추가 - 기존에 `input[type=text]`(이름 입력)는 이 규칙에 포함되지 않아 기본 브라우저 테두리만 적용되던 문제. 이제 모둠 선택(select)과 동일한 2px 테두리/radius/padding 적용.
- 시작화면(`screen-start`) 상단에 이모지(🎲 💰 ⏰ 😊) + 게임 소개 문구(모둠 친구들과 패드로 진행하며 돈/시간/마음을 고려해 선택, 결과를 비교) 추가. "모둠 선택"/"이름" 라벨에 이모지(👥/✏️) 추가, "게임 시작" 버튼에 🚀 이모지 추가. 새 CSS 클래스 없이 인라인 스타일로 처리(기존 컨벤션 유지).
- insight-box: 처음에 "탐구 질문" 열의 3개 문항까지 전부 삭제했다가, 사용자가 "질문과 답변예시를 남겨줘야지"라고 정정 - 질문 3개·답변 예시 3개 내용은 모두 유지하고, 중복되던 "탐구 질문"/"✏️ 답변 예시" 헤더 라벨 행만 제거(이미 타이틀에 "탐구 질문"이 있어 중복이었음). 결과적으로 grid 2단(질문 | 답변 예시) 구조의 6개 행이 헤더 행 없이 한 줄 위로 당겨져 표시됨.

## 추가 결정 사항 - 교사 화면 결과 카드형 표시

- 요청: 선생님 화면에서 모둠을 선택하면 학생들이 보는 결과화면과 동일한 형태(카드 + 인사이트 박스)로 보이게 변경.
- 결과 카드 렌더링 로직을 `renderStudentCard(s, opts)` 공통 함수로 추출 - `opts.meName`(학생 결과화면에서 "나" 표시), `opts.characters`(캐릭터 판정 결과 맵), `opts.showDelete`(교사 화면에서 삭제 버튼 표시) 3가지 옵션으로 두 화면의 차이를 처리.
- `renderResultSummary`(학생 결과화면)는 `renderStudentCard(s, { meName: state.name, characters })`로 카드 생성.
- `renderTeacherDetail`(교사 화면)은 기존 `<table id="teacher-detail-table">`을 제거하고 `<div class="row" id="teacher-detail-cards">`로 교체, `renderStudentCard(s, { characters, showDelete: true })`로 카드 생성. 삭제 버튼은 카드 내부의 `.btn-delete-student`로 렌더링되며, 렌더 후 기존과 동일하게 `deleteStudent(name)`에 이벤트 연결.
- `#teacher-group-detail`에 학생 결과화면과 동일한 insight-box(탐구 질문/답변 예시 grid)를 복제 추가 - 교사도 모둠 선택 시 학생들이 보는 탐구 질문/답변 예시를 함께 볼 수 있음.
- 진행 중인 학생(미완료) 카드는 캐릭터/통계 없이 "진행 중 · 카드 X/Y" + 선택 기록만 표시(기존 표 로직과 동일한 분기 유지).

## 추가 결정 사항 - 교사 화면 "결과 삭제" 버튼 동작 안 함 버그 수정

- 증상: 교사 화면에서 "🗑 결과 삭제" 클릭 → 확인 팝업에서 확인 → 카드가 사라지지 않고 그대로 남음. 콘솔에 에러도 없음.
- 원인: `renderStudentCard`의 삭제 버튼이 `data-name="${s.name}"`(문서의 `name` 필드 값)을 키로 사용했는데, 과거(이름 기반 구조 변경 이전)에 생성된 일부 학생 문서는 문서ID와 `name` 필드 값이 다름(예: 문서ID="1", name="1번 학생"). `deleteDoc`은 존재하지 않는 문서ID("1번 학생")를 삭제 요청해도 에러 없이 조용히 성공 처리되므로, 실제 문서("1")는 삭제되지 않고 화면도 그대로 유지됨.
- 수정: `showTeacherGroupDetail`의 `onSnapshot` 콜백에서 `map[d.id] = { ...d.data(), id: d.id }`로 실제 Firestore 문서ID를 함께 보관. `renderStudentCard`의 삭제 버튼 `data-name`을 `s.id ?? s.name`으로 변경해 항상 실제 문서ID를 기준으로 삭제하도록 함.
- 추가: `deleteStudent`의 catch 블록에 `alert(...)` 추가 - 기존엔 `console.error`만 남아 교사가 실패를 알 수 없었음. 향후 권한 오류 등 발생 시 바로 화면에 표시됨.
- 참고: 새로 생성되는 학생 문서는 문서ID와 `name` 필드가 항상 동일(둘 다 `state.name`)하므로 이번 수정은 새 데이터에는 영향 없음.
