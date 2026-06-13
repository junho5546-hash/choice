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

## 추가 결정 사항 - Firebase 실제 프로젝트 연결

- 사용자가 Firebase 프로젝트 "choice"(project ID: choice-ece24) 생성 및 Firestore 데이터베이스 생성 완료.
- 웹 앱 등록 후 받은 firebaseConfig 값을 index.html의 placeholder에 입력 → FIREBASE_READY = true로 전환됨.
- Firebase 호스팅은 설정하지 않음(체크 해제) - Firestore 연동에는 불필요, 필요 시 추후 별도 설정.
- 부가 발견: index.html 파일 끝에 `</script></body></html>` 닫는 태그가 누락되어 있던 기존 버그를 발견, 추가함 (JS 로직 자체는 정상이었으나 HTML 문서가 닫히지 않은 상태였음).
- TODO: Firestore 보안 규칙이 테스트 모드(`allow read, write: if true`)인지 확인 필요 - 사용자가 캡처 보내면 확인.
