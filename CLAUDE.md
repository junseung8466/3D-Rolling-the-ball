# ROLL RUSH — 작업 인계 노트

다른 컴퓨터에서 이어서 작업할 때 먼저 읽을 문서입니다. 게임 소개와 조작법은 README.md에 있습니다.

## 구조

- 게임 전체가 `index.html` 한 파일에 들어 있습니다 (HTML + CSS + JS). 빌드 과정은 없습니다.
- Three.js r158 UMD를 jsDelivr CDN에서 불러옵니다. r160부터는 `build/three.min.js`가 없으니 버전을 올리면 안 됩니다.
- 사용자 대화와 UI 문구는 한국어입니다.

## 코드 구성 (index.html의 `<script>` 안, 위에서 아래 순서)

1. utils / save(localStorage 키 `rollrush3d.save.v1`) / audio(WebAudio로 합성한 효과음)
2. renderer, 하늘 셰이더(`SKY_FS`), PMREM 환경광, 조명
3. 캔버스 텍스처(`TEX`), 공 스킨(`SKINS`, `skinMat`)
4. 테마 5개(`THEMES`), 재질(`getMats`), 파티클, 주변 입자
5. 레벨: `buildStage(n)`이 seed RNG(`n*7919+17`)로 스테이지를 결정적으로 생성합니다
   - `UNLOCK` 표: 장애물이 처음 등장하는 스테이지
   - `OB` 객체: 장애물 생성 함수(gap, narrow, ramp, ferry, shuttle, elevator, sweeper, stones, pusher, hammer, crumble, spinner, conveyor)
   - 경로 노드 `L.nodes`: 진행도, 카메라 자동 회전, 테스트 봇이 사용합니다
6. 물리: 자체 구현입니다. 공과 회전된 박스 사이의 충돌을 처리합니다(`collide`). 120Hz 고정 스텝(`stepPhys`)으로 돌고, 움직이는 발판의 표면 속도는 이전/현재 행렬 차이로 계산합니다
7. 게임 흐름: `startStage`, `die`, `respawn`, `finish`, `toMenu`. 상태는 `G.state`이고 값은 menu / play / dead / pause / clear입니다
8. UI 이벤트, 입력(키보드, 마우스 드래그, 터치 조이스틱), 메인 루프 `tick`

## 테스트 방법

헤드리스 Chrome으로 실행합니다. 아래 쿼리 파라미터는 로컬 테스트 전용이고, 일반 실행에는 영향이 없습니다.

- `index.html?selftest`: 20개 스테이지 생성, 봇 주행(1~4스테이지 자동 클리어), 움직이는 발판 운반 테스트를 돌리고 결과를 `#testout`에 JSON으로 출력합니다
  ```
  chrome --headless=new --enable-unsafe-swiftshader --use-angle=swiftshader --no-sandbox --user-data-dir=<임시폴더> --virtual-time-budget=120000 --dump-dom "file:///<경로>/index.html?selftest"
  ```
- `?shot=N&s=M`: N스테이지를 경로상 M미터 지점에서 연 화면입니다. `&side`를 붙이면 측면 시점으로 봅니다
- `?ui=stages`, `?ui=skins`, `?ui=clear`: UI 화면 미리보기입니다. `ui=clear`는 저장 데이터를 바꾸니 별도의 프로필로 실행하세요
- 스크린샷: `--screenshot=<파일.png> --window-size=1280,800`

## 배포

- GitHub: https://github.com/junseung8466/3D-Rolling-the-ball (`main` 브랜치)
- claude.ai 아티팩트: https://claude.ai/artifact/DQfNB4n9aHo54be4NcPLqs (slug `647b69f7-e3f9-40e1-aed8-e34e5adf5abe`)
  - 아티팩트를 갱신할 때는 `publish_files`에 slug와 최신 base_version을 넘깁니다. 버전은 `get_artifact`로 확인합니다. 아티팩트 소유 계정으로 접속한 경우에만 갱신할 수 있습니다

## 알려진 한계와 다음 할 일 후보

- 테스트 봇은 단순해서 5스테이지 이후는 처음부터 끝까지 자동 검증되지 않았습니다. 장애물 단위 물리 테스트는 통과했습니다
- 폭 390px 모바일 HUD는 헤드리스에서 정확히 확인하지 못했으니 실제 폰으로 확인이 필요합니다
- 세이브 데이터는 브라우저 localStorage라서 기기 간에 동기화되지 않습니다
