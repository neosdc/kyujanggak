# 규장각 (kyujanggak)

내가 나중에 다시 찾아볼 기술 자료를 모아 두는 저장소입니다.

이름은 조선 정조가 1776년에 세운 왕실 도서관 규장각(奎章閣)에서 따왔습니다. 규장각이 중요한 서적과 문서를 모아 보관하고 필요할 때 꺼내 보는 곳이었던 것처럼, 이 저장소도 참고할 만한 자료를 한곳에 쌓아 두고 다시 찾아보는 서가 역할을 합니다.

## 웹에서 보기

GitHub Pages로 배포하면 별도 설치 없이 브라우저에서 바로 읽을 수 있습니다.

- 주소: <https://neosdc.github.io/kyujanggak/>
- 루트의 `index.html`이 전체 자료의 목차 페이지입니다. 문서끼리의 상대 링크도 그대로 동작합니다.
- `index.html`은 Three.js로 그린 3D 서고로 열립니다. 분류마다 책장 하나, 문서마다 책 한 권이 놓이고, 책을 고르면 책상 위에 펼쳐진 뒤 문서가 열립니다. 책장과 책은 페이지 안의 목차 카드(섹션과 카드)를 읽어 만들므로 카드를 추가하면 책도 늘어납니다. WebGL을 쓸 수 없거나 '목록으로 보기'를 누르면 같은 카드 목록이 2D로 보입니다. 문서를 펼친 상태는 `#read=<경로>` 주소로 바로 열 수 있습니다.
- Markdown 기획서는 Pages에서 렌더링되지 않으므로 목차의 링크가 GitHub의 파일 보기로 연결됩니다.
- 새 HTML을 추가하면 `index.html`의 카드 목록에도 항목을 추가해야 합니다.

## 폴더 구조

| 경로 | 내용 |
| --- | --- |
| `ai/` | AI 도구와 모델: 코딩 에이전트, 로컬 AI 모델 선택, 오프라인 음성 인식(STT)·합성(TTS) |
| `computer_science/` | 소프트웨어 아키텍처, 네트워크·인프라, 관측성, 로그 레벨, 병렬 처리 성능 모델, Rust |
| `algorithm/` | 알고리즘 시각 해설 219개와 검색 목차·검증 기록; `topics/`는 주제별 비교 42개, `_sources/`는 편집용 원본 |
| `hardware/` | 보드·카메라 등 하드웨어 선택과 구성(CCTV), 제어의 기초(PID) |
| `system_engineering/` | 시스템 엔지니어링 운영: 장애 등급, 시스템 모니터링 |
| `index.html` | GitHub Pages 목차 페이지 (루트에 유지) |
| 루트의 `.md` | HTML이 아닌 기획서 |

새 HTML은 주제에 맞는 폴더에 넣습니다. 폴더 안의 HTML끼리는 같은 폴더의 상대 경로로 서로 링크합니다.

## 저장소의 성격

- 기술 참고 자료, 학습 가이드와 기획 문서를 모아 두는 저장소입니다. 문서에는 구조도, 비교표, 명령어·설정·의사 코드 예제가 포함됩니다.
- 현재 자료는 한국어로 작성된 **HTML 가이드 286개와 Markdown 기획서 1개**입니다. 이 README는 전체 자료의 목차를 제공합니다.
- HTML의 스타일, 스크립트와 SVG 도식은 각 파일 안에 포함되어 있습니다. 글꼴은 외부 Google Fonts를 사용하며, 일부 문서에는 단계별 도식 재생·검색·복사 같은 상호작용이 있습니다.
- 문서를 열기 위한 빌드나 서버는 필요하지 않습니다. 별도의 빌드 설정, 자동 테스트나 배포 스크립트는 없습니다.

## 자료 목록

| 파일 | 주제 | 한 줄 요약 |
| --- | --- | --- |
| [ai/Pi-코딩-에이전트-가이드.html](./ai/Pi-코딩-에이전트-가이드.html) | Pi 코딩 에이전트 | 터미널에서 파일을 읽고 코드를 수정하고 명령을 실행하는 코딩 에이전트 Pi의 구조부터 첫 실행까지 정리한 사용 가이드 |
| [ai/offline-stt-guide.html](./ai/offline-stt-guide.html) | 오프라인 STT 선택 | 저사양 보드에서 한국어·영어 짧은 명령을 인식하기 위한 음성 인식(STT) 모델 비교 노트 |
| [ai/offline-tts-guide.html](./ai/offline-tts-guide.html) | 오프라인 TTS 선택 | 작은 보드에서 네트워크 없이 한국어·영어 음성을 출력하기 위한 음성 합성(TTS) 모델 선택 노트 |
| [ai/local-ai-guide.html](./ai/local-ai-guide.html) | 로컬 AI 모델 선택 | Ollama·ComfyUI·Qwen3-TTS의 역할, 로컬 테스트에서 응답을 확인한 모델과 확장 후보, 공개 평가 3종·벤치마크 15개 점수 비교를 RAM 64GB·RTX 5070 Laptop 8GB 노트북 기준으로 정리한 가이드 |
| [hardware/cctv-camera-guide.html](./hardware/cctv-camera-guide.html) | CCTV 카메라 선택 | ESP32-S3와 라즈베리파이 Zero 2 W를 후보로, NAS 녹화·실시간 시청·동작/물체 감지가 되는 저가 CCTV를 구성하는 방법을 비교한 노트 |
| [hardware/pid-control.html](./hardware/pid-control.html) | PID 제어 | 목표와 현재의 차이를 보고 조작을 고치는 PID 제어에서 P·I·D의 역할과 오차·적분·미분의 계산 방법을 자동차 정속 주행 비유와 계수 조절 모형(프리셋 포함)으로 설명하고 미분 킥·샘플링 주기·튜닝을 다룬 입문 가이드 |
| [computer_science/architecture-guide.html](./computer_science/architecture-guide.html) | Monolith + 2-Tier + MVC | 화면과 업무 기능을 담은 하나의 클라이언트 프로그램이 별도 DB 서버에 직접 연결하는 구성을 설명한 학습 가이드 |
| [computer_science/monolith-3-tier-spa-api.html](./computer_science/monolith-3-tier-spa-api.html) | Monolith + 3-Tier · SPA + API | 브라우저 SPA, 모놀리식 API 백엔드, DB의 책임과 요청 흐름을 설명한 학습 가이드 |
| [computer_science/modular-monolith.html](./computer_science/modular-monolith.html) | Modular Monolith | 업무 모듈의 공개 계약·데이터 소유권·의존성 경계를 유지하면서 하나의 애플리케이션으로 배포하는 구조 |
| [computer_science/microservices.html](./computer_science/microservices.html) | Microservices | 독립 배포하는 업무 서비스의 계약, 데이터 소유권, 분산 트랜잭션과 장애 대응을 설명한 가이드 |
| [computer_science/micro-frontends.html](./computer_science/micro-frontends.html) | Micro-frontends | 업무별 프런트엔드를 Shell과 조합하고 팀별 배포·라우팅·상태·스타일의 경계를 관리하는 방법 |
| [computer_science/event-driven-architecture.html](./computer_science/event-driven-architecture.html) | 이벤트 기반 아키텍처(EDA) | 이벤트 발행·구독, Outbox, 중복·순서·실패 처리와 업무 완료 기준을 설명한 가이드 |
| [computer_science/hexagonal-architecture.html](./computer_science/hexagonal-architecture.html) | Hexagonal Architecture | Port와 Adapter로 업무 핵심을 UI·DB·메시지 등 외부 기술과 연결하는 구조 |
| [computer_science/onion-architecture.html](./computer_science/onion-architecture.html) | Onion Architecture | 도메인 모델을 중심에 두고 바깥 기술이 안쪽 정책에 의존하도록 설계하는 구조 |
| [computer_science/clean-architecture.html](./computer_science/clean-architecture.html) | Clean Architecture | Dependency Rule과 Use Case 경계로 핵심 업무 규칙을 외부 기술에서 보호하는 구조 |
| [computer_science/cqrs.html](./computer_science/cqrs.html) | CQRS | 명령과 조회의 모델·책임을 분리하고 읽기 모델의 갱신·지연·복구를 설계하는 패턴 |
| [computer_science/reverse-tunnel.html](./computer_science/reverse-tunnel.html) | SSH 역방향 터널 | 내부 웹 서비스를 클라우드 VM의 Nginx와 SSH 역방향 터널로 공개하는 구성·보안·운영 노트 |
| [computer_science/cloud-internal-vpn.html](./computer_science/cloud-internal-vpn.html) | 클라우드 ↔ 내부망 VPN | WireGuard로 클라우드 VM과 내부망을 연결하고 Nginx가 내부 웹에 접근하도록 하는 구성 노트 |
| [computer_science/opentelemetry-jaeger.html](./computer_science/opentelemetry-jaeger.html) | OpenTelemetry + Jaeger | 계측·문맥 전파·OTLP 수집과 Jaeger의 Trace 저장·조회, 샘플링·운영을 설명한 가이드 |
| [computer_science/amdahl-and-gustafson-laws.html](./computer_science/amdahl-and-gustafson-laws.html) | 암달·구스타프손의 법칙 | 작업량을 고정하는 암달의 법칙과 실행 시간을 고정하는 구스타프손의 법칙을 식 유도, 100분 기준 예시, 계산 모형으로 비교한 학습 가이드 |
| [computer_science/software-log-levels.html](./computer_science/software-log-levels.html) | 소프트웨어 로그 레벨 | TRACE부터 FATAL까지 로그 레벨의 의미와 출력 설정, 로그 작성·수집·조회, 운영 정책과의 연결을 개발자·System Engineer·SRE용으로 설명한 안내서 |
| [computer_science/rust-learning-guide.html](./computer_science/rust-learning-guide.html) | Rust 학습 가이드 | 소유권·빌림·타입과 오류 처리부터 Cargo와 첫 프로젝트까지 익히는 Rust 입문 가이드 |
| [system_engineering/system-engineering-incident-priority.html](./system_engineering/system-engineering-incident-priority.html) | P0–P4 장애 등급과 모니터링 | 사용자 영향에서 출발해 P0–P4 등급을 정하는 방법과 알림 설계, 대응·에스컬레이션, SLO와의 연결을 System Engineer 입문자용으로 정리한 교육용 안내서 |
| [linux-command-game-experience-plan.ko.md](./linux-command-game-experience-plan.ko.md) | 리눅스 명령어 학습 게임 기획 | 기록 정거장 복구를 통해 파일·경로·명령 선택과 결과 확인을 배우는 게임의 경험 기획서 |
| [algorithm/index.html](./algorithm/index.html) | 알고리즘 시각 해설 목차 | 알고리즘 극장의 219개 구현을 문제별로 찾고 단계별 다크 테마 도식으로 읽는 입문 해설 목차 |
| [algorithm/verification.html](./algorithm/verification.html) | 알고리즘 서술·다크 테마 검증 기록 | 219개 해설의 외부 대조 자료와 구현 차이 보완, 다크 테마 글자 대비 검사 결과를 모은 기록 |
| [algorithm/bubble.html](./algorithm/bubble.html) | 정렬 · 버블 정렬 | 이웃한 두 값을 비교해 큰 값을 뒤로 밀어 보냅니다. |
| [algorithm/selection.html](./algorithm/selection.html) | 정렬 · 선택 정렬 | 남은 구간에서 가장 작은 값을 찾아 맨 앞과 바꿉니다. |
| [algorithm/insertion.html](./algorithm/insertion.html) | 정렬 · 삽입 정렬 | 한 값씩 꺼내 앞쪽의 이미 정렬된 구간에서 알맞은 자리를 찾아 끼워 넣습니다. |
| [algorithm/shell.html](./algorithm/shell.html) | 정렬 · 셸 정렬 | 멀리 떨어진 값끼리 먼저 삽입 정렬하고, 간격(gap)을 줄여 가며 되풀이해 마지막에 1칸 간격으로 마무리합니다. |
| [algorithm/quick.html](./algorithm/quick.html) | 정렬 · 퀵 정렬 | 기준값(pivot)을 정해 작은 값은 왼쪽, 큰 값은 오른쪽으로 나눈 뒤 양쪽을 각각 다시 정렬합니다. |
| [algorithm/merge.html](./algorithm/merge.html) | 정렬 · 병합 정렬 | 절반씩 나눠 각각 정렬한 뒤, 정렬된 두 구간의 앞 값끼리 비교하며 하나로 합칩니다. |
| [algorithm/heap.html](./algorithm/heap.html) | 정렬 · 힙 정렬 | 배열을 최대 힙(부모가 자식보다 큰 트리)으로 만든 뒤, 맨 위의 최댓값을 뒤로 하나씩 보냅니다. |
| [algorithm/radix.html](./algorithm/radix.html) | 정렬 · 기수 정렬 | 값을 비교하지 않고, 낮은 자릿수부터 0~9 통에 안정적으로 나눠 담기를 자릿수만큼 되풀이합니다. |
| [algorithm/cocktail.html](./algorithm/cocktail.html) | 정렬 · 칵테일 셰이커 정렬 | 버블 정렬을 오른쪽으로 한 번, 왼쪽으로 한 번 번갈아 합니다. |
| [algorithm/comb.html](./algorithm/comb.html) | 정렬 · 콤 정렬 | 버블 정렬처럼 비교하되 멀리 떨어진 값끼리 먼저 비교하고, 간격을 1.3배씩 줄여 갑니다. |
| [algorithm/gnome.html](./algorithm/gnome.html) | 정렬 · 노움 정렬 | 정원사 난쟁이처럼 한 칸씩 걷다가 순서가 틀린 이웃을 만나면 바꾸고 한 칸 뒤로 물러섭니다. |
| [algorithm/cycle.html](./algorithm/cycle.html) | 정렬 · 사이클 정렬 | 각 값보다 작은 값의 개수로 제자리를 찾아 순환 이동하며 배열 쓰기를 줄입니다. |
| [algorithm/counting.html](./algorithm/counting.html) | 정렬 · 계수 정렬 | 값을 비교하지 않고 각 값이 몇 번 나오는지 센 뒤, 누적 개수로 자리를 계산해 순서대로 놓습니다. |
| [algorithm/backtrack.html](./algorithm/backtrack.html) | 미로 만들기 · 재귀 백트래커(깊이 우선) | 아직 방문하지 않은 방으로 깊이 들어가고 막히면 되돌아와 미로를 만듭니다. |
| [algorithm/prim.html](./algorithm/prim.html) | 미로 만들기 · 무작위 프림 | 판 영역의 경계에 있는 벽 가운데 하나를 무작위로 골라, 건너편이 안 판 방이면 뚫습니다. |
| [algorithm/kruskal.html](./algorithm/kruskal.html) | 미로 만들기 · 무작위 크러스칼 | 모든 벽을 무작위 순서로 훑으며, 양쪽 방이 아직 이어져 있지 않을 때만 벽을 허뭅니다(분리 집합 사용). |
| [algorithm/wilson.html](./algorithm/wilson.html) | 미로 만들기 · 윌슨(루프 제거 무작위 걷기) | 안 판 방에서 출발해 미로에 닿을 때까지 무작위로 걷고, 생긴 고리는 지운 뒤 그 길을 뚫습니다. |
| [algorithm/sidewinder.html](./algorithm/sidewinder.html) | 미로 만들기 · 사이드와인더 | 한 줄씩 내려가며 오른쪽으로 이어 붙이다가, 무작위로 끊고 그 구간의 한 칸에서 위로 길을 냅니다. |
| [algorithm/q-naive.html](./algorithm/q-naive.html) | N-퀸 · 단순 백트래킹 | 위 줄부터 한 줄에 퀸 하나씩 놓으며, 놓을 자리마다 이미 놓인 퀸과 부딪히는지 일일이 검사합니다. |
| [algorithm/q-fc.html](./algorithm/q-fc.html) | N-퀸 · 전방 검사(앞서 가지치기) | 퀸을 놓을 때마다 아래 줄의 공격받는 칸을 갱신하고, 어느 줄이 전부 막히면 더 내려가 보지 않고 바로 포기합니다. |
| [algorithm/q-bits.html](./algorithm/q-bits.html) | N-퀸 · 비트마스크 백트래킹 | 열과 두 대각선의 점유 상태를 비트 하나씩으로 들고 다녀, 놓을 수 있는 칸만 한 번에 골라냅니다. |
| [algorithm/q-sym.html](./algorithm/q-sym.html) | N-퀸 · 대칭 가지치기 | 첫 줄에서 왼쪽 절반만 탐색하고, 찾은 해의 좌우 반전 해는 공짜로 함께 셉니다. |
| [algorithm/q-mrv.html](./algorithm/q-mrv.html) | N-퀸 · 선택지 적은 줄부터(MRV) | 위에서 아래로 가지 않고, 놓을 수 있는 칸이 가장 적게 남은 줄부터 채웁니다. |
| [algorithm/s-naive.html](./algorithm/s-naive.html) | 스도쿠 · 단순 백트래킹 | 왼쪽 위부터 빈칸을 차례로 채웁니다. |
| [algorithm/s-mrv.html](./algorithm/s-mrv.html) | 스도쿠 · 최소 후보 우선(MRV) | 후보 숫자가 가장 적은 빈칸부터 채웁니다. |
| [algorithm/s-prop.html](./algorithm/s-prop.html) | 스도쿠 · 제약 전파 + 백트래킹 | 후보가 하나뿐인 칸은 고민 없이 먼저 채우고, 그래도 안 풀릴 때만 가장 좁은 칸에서 갈라집니다. |
| [algorithm/s-hidden.html](./algorithm/s-hidden.html) | 스도쿠 · 숨은 유일 후보 전파 | 후보가 하나뿐인 칸에 더해, "이 줄에서 숫자 7이 들어갈 수 있는 칸이 한 곳뿐"인 경우도 먼저 채웁니다. |
| [algorithm/s-dlx.html](./algorithm/s-dlx.html) | 스도쿠 · 춤추는 연결(DLX, 정확 덮개) | 스도쿠의 배치 후보가 네 제약을 덮도록 고르고 연결을 제거·복원하며 탐색합니다. |
| [algorithm/k-greedy.html](./algorithm/k-greedy.html) | 배낭 채우기 · 탐욕(가치/무게 비율순) | 가치 대비 무게가 좋은 물건부터 차례로 보고, 들어가면 담고 안 들어가면 넘깁니다. |
| [algorithm/k-dp2d.html](./algorithm/k-dp2d.html) | 배낭 채우기 · 동적 계획법(2차원 표) | "앞 i개 물건, 용량 w"일 때의 최대 가치를 표로 채웁니다. |
| [algorithm/k-dp1d.html](./algorithm/k-dp1d.html) | 배낭 채우기 · 동적 계획법(1차원 배열) | 표 전체 대신 길이 W+1 배열 하나만 쓰고, 용량을 큰 쪽부터 갱신해 같은 물건이 두 번 쓰이지 않게 합니다. |
| [algorithm/k-memo.html](./algorithm/k-memo.html) | 배낭 채우기 · 메모이제이션(하향식 DP) | "마지막 물건을 담을까 말까"를 재귀로 풀고 한 번 푼 (물건 수, 용량) 상태는 표에 적어 둡니다. |
| [algorithm/k-bnb.html](./algorithm/k-bnb.html) | 배낭 채우기 · 분기 한정(가지치기 탐색) | 물건을 담는다/안 담는다로 가지를 치며 탐색하되, 남은 물건을 쪼갤 수 있다고 가정한 상한이 지금까지 최고 가치 이하면 그 가지를 통째로 버립니다. |
| [algorithm/c-greedy.html](./algorithm/c-greedy.html) | 최소 동전 거스름돈 · 탐욕(큰 동전부터) | 가장 큰 동전부터 넣을 수 있는 만큼 넣고 다음 동전으로 넘어갑니다. |
| [algorithm/c-dp.html](./algorithm/c-dp.html) | 최소 동전 거스름돈 · 동적 계획법(상향식 표) | 금액 1원부터 A원까지 차례로 "마지막에 동전 하나를 쓰면 이전 금액의 최소 개수 + 1"을 비교해 표를 채웁니다. |
| [algorithm/c-memo.html](./algorithm/c-memo.html) | 최소 동전 거스름돈 · 메모이제이션(하향식 DP) | "금액 a의 최소 개수 = 동전 하나를 뺀 금액의 최소 개수 + 1"을 재귀로 풀되, 한 번 구한 금액은 표에 적어 두고 다시 계산하지 않습니다. |
| [algorithm/c-bfs.html](./algorithm/c-bfs.html) | 최소 동전 거스름돈 · 너비 우선 탐색(최단 경로로 보기) | 금액을 칸, 동전 하나를 쓰는 것을 한 걸음으로 보고 A원에서 0원까지 가장 적은 걸음 수로 가는 길을 찾습니다. |
| [algorithm/b-nf.html](./algorithm/b-nf.html) | 상자 채우기 · 다음 맞춤 | 가장 최근에 연 상자 하나만 봅니다. |
| [algorithm/b-ff.html](./algorithm/b-ff.html) | 상자 채우기 · 처음 맞춤 | 열려 있는 상자를 처음부터 차례로 보며 들어가는 첫 상자에 넣습니다. |
| [algorithm/b-bf.html](./algorithm/b-bf.html) | 상자 채우기 · 가장 알맞은 맞춤 | 열려 있는 상자를 모두 살펴, 넣고 나서 남는 공간이 가장 작은 상자에 넣습니다. |
| [algorithm/b-ffd.html](./algorithm/b-ffd.html) | 상자 채우기 · 큰 것부터 처음 맞춤 | 물건을 큰 것부터 정렬한 뒤 처음 맞춤으로 넣습니다. |
| [algorithm/b-bfd.html](./algorithm/b-bfd.html) | 상자 채우기 · 큰 것부터 가장 알맞은 맞춤 | 물건을 큰 것부터 정렬한 뒤 가장 알맞은 맞춤으로 넣습니다. |
| [algorithm/dfs.html](./algorithm/dfs.html) | 길 찾기 · 깊이 우선 탐색 | 한 방향으로 갈 수 있는 데까지 깊이 들어갔다가 막히면 되돌아옵니다. |
| [algorithm/bfs.html](./algorithm/bfs.html) | 길 찾기 · 너비 우선 탐색 | 시작점에서 가까운 칸부터 한 겹씩 넓혀 갑니다. |
| [algorithm/dijkstra.html](./algorithm/dijkstra.html) | 길 찾기 · 다익스트라 | 시작점에서 누적 비용이 가장 작은 칸부터 확장합니다. |
| [algorithm/astar.html](./algorithm/astar.html) | 길 찾기 · A* 탐색 | 지금까지의 비용 g에 목표까지의 추정 거리 h(맨해튼 거리)를 더한 f가 가장 작은 칸부터 확장해, 최적 경로를 더 적은 탐색으로 찾습니다. |
| [algorithm/greedy.html](./algorithm/greedy.html) | 길 찾기 · 탐욕 최선 우선 탐색 | 목표까지의 추정 거리 h만 보고 가장 가까워 보이는 칸부터 확장합니다. |
| [algorithm/bin-insertion.html](./algorithm/bin-insertion.html) | 정렬 · 이진 삽입 정렬 | 삽입 정렬과 같지만, 끼워 넣을 자리를 앞쪽 정렬 구간에서 이진 탐색으로 찾습니다. |
| [algorithm/odd-even.html](./algorithm/odd-even.html) | 정렬 · 홀짝 정렬(벽돌 정렬) | 홀수 번째 이웃 쌍과 짝수 번째 이웃 쌍을 번갈아 비교·교환합니다. |
| [algorithm/pancake.html](./algorithm/pancake.html) | 정렬 · 팬케이크 정렬 | "앞에서부터 k개를 통째로 뒤집기"만 쓸 수 있을 때의 정렬입니다. |
| [algorithm/bucket.html](./algorithm/bucket.html) | 정렬 · 버킷 정렬 | 값의 범위를 √n개 통으로 나눠 각 값을 맞는 통에 담고, 통을 순서대로 이어 붙인 뒤 통 안에서만 삽입 정렬합니다. |
| [algorithm/bitonic.html](./algorithm/bitonic.html) | 정렬 · 바이토닉 정렬 | 앞 절반은 오름차순, 뒤 절반은 내림차순으로 만든 "바이토닉 수열"을 비교망으로 반씩 합쳐 나갑니다. |
| [algorithm/merge-bu.html](./algorithm/merge-bu.html) | 정렬 · 상향식 병합 정렬 | 재귀 없이 길이 1짜리 구간끼리, 다음엔 2, 4, 8…짜리 구간끼리 이웃을 차례로 병합합니다. |
| [algorithm/quick3.html](./algorithm/quick3.html) | 정렬 · 3분할 퀵 정렬 | 기준값보다 작은 값·같은 값·큰 값의 세 구간으로 나눕니다(다익스트라의 네덜란드 국기 분할). |
| [algorithm/intro.html](./algorithm/intro.html) | 정렬 · 인트로 정렬 | 퀵 정렬로 시작하되 재귀가 2·log n보다 깊어지면 그 구간은 힙 정렬로 바꾸고, 16개 이하의 작은 구간은 마지막에 삽입 정렬로 마무리합니다. |
| [algorithm/tim.html](./algorithm/tim.html) | 정렬 · 팀 정렬(간략형) | 이미 정렬된 런을 찾아 병합하는 간략형 팀 정렬의 절차와 구현 범위를 설명합니다. |
| [algorithm/smooth.html](./algorithm/smooth.html) | 정렬 · 스무스 정렬 | 힙 정렬의 변형으로, 크기가 레오나르도 수(1, 1, 3, 5, 9, 15…)인 힙 여러 개를 줄지어 씁니다. |
| [algorithm/tournament.html](./algorithm/tournament.html) | 정렬 · 토너먼트 정렬 | 값들을 토너먼트 대진표의 선수로 놓고 두 명씩 겨뤄 가장 작은 값을 우승자로 뽑습니다. |
| [algorithm/binary-tree.html](./algorithm/binary-tree.html) | 미로 만들기 · 이진 트리 | 방마다 동전을 던져 위쪽이나 오른쪽 벽 중 하나만 허뭅니다. |
| [algorithm/hunt-kill.html](./algorithm/hunt-kill.html) | 미로 만들기 · 사냥-죽이기 | 재귀 백트래커처럼 무작위로 파고들다가 막히면, 되돌아가는 대신 위 줄부터 훑어 "판 방 옆의 안 판 방"을 찾아 거기서 다시 걷습니다. |
| [algorithm/division.html](./algorithm/division.html) | 미로 만들기 · 재귀 분할 | 다른 방법과 반대로 벽 없는 빈 방에서 시작해, 방을 가로지르는 벽을 세우고 문 하나만 남긴 뒤 양쪽을 다시 나눕니다. |
| [algorithm/growing-tree.html](./algorithm/growing-tree.html) | 미로 만들기 · 성장 트리 | 활성 방 목록에서 방 하나를 골라 이웃으로 뻗습니다. |
| [algorithm/eller.html](./algorithm/eller.html) | 미로 만들기 · 엘러 | 한 줄씩만 기억하며 미로를 만듭니다. |
| [algorithm/aldous-broder.html](./algorithm/aldous-broder.html) | 미로 만들기 · 알디우스-브로더 | 무작위로 걷다가 처음 방문한 방의 진입 통로만 열어 균등 신장 트리를 만듭니다. |
| [algorithm/bibfs.html](./algorithm/bibfs.html) | 길 찾기 · 양방향 너비 우선 탐색 | 시작점과 목표에서 동시에 너비 우선 탐색을 하고, 두 물결이 만나면 멈춥니다. |
| [algorithm/wastar.html](./algorithm/wastar.html) | 길 찾기 · 가중 A* (w = 2) | 목표까지 예상 비용에 가중치 2를 주는 탐색의 선택 규칙과 최적성 조건을 설명합니다. |
| [algorithm/iddfs.html](./algorithm/iddfs.html) | 길 찾기 · 반복 심화 깊이 우선 탐색 | 깊이 제한을 두고 깊이 우선 탐색을 하다가, 목표를 못 찾으면 제한을 늘려 처음부터 다시 합니다. |
| [algorithm/idastar.html](./algorithm/idastar.html) | 길 찾기 · IDA* (반복 심화 A*) | A*의 f = g + h를 깊이 제한처럼 써서, 문턱을 넘는 가지는 잘라 내는 깊이 우선 탐색을 되풀이합니다. |
| [algorithm/jps.html](./algorithm/jps.html) | 길 찾기 · 점프 포인트 탐색(JPS) | 복도의 중간 칸을 건너뛰고 갈림길을 후보로 삼는 원리와 원본의 4방향 격자 조건을 설명합니다. |
| [algorithm/theta.html](./algorithm/theta.html) | 길 찾기 · 세타* (자유 각도 경로) | A*와 같지만 이웃을 열 때 "부모의 부모"에서 그 이웃이 곧게 보이면(시야가 트이면) 부모를 건너뛰고 바로 잇습니다. |
| [algorithm/wall-follow.html](./algorithm/wall-follow.html) | 길 찾기 · 벽 따라가기(오른손 법칙) | 오른손 벽 따라가기의 이동 규칙과 도착을 보장할 수 있는 미로 조건을 설명합니다. |
| [algorithm/dead-end.html](./algorithm/dead-end.html) | 길 찾기 · 막다른 길 채우기 | 출구가 하나뿐인 칸(막다른 길)을 찾아 메우고, 메운 탓에 새로 막다른 길이 된 칸도 계속 메웁니다. |
| [algorithm/bellman.html](./algorithm/bellman.html) | 길 찾기 · 벨만-포드 | 모든 칸을 차례로 돌며 이웃의 거리를 고치는 일을, 더 고칠 것이 없을 때까지 되풀이합니다. |
| [algorithm/q-minconf.html](./algorithm/q-minconf.html) | N-퀸 · 최소 충돌(무작위 재시작) | 줄마다 퀸을 아무 데나 놓은 뒤, 충돌하는 퀸 하나를 골라 충돌이 가장 적은 칸으로 옮기기를 되풀이하는 지역 탐색입니다. |
| [algorithm/q-dlx.html](./algorithm/q-dlx.html) | N-퀸 · 춤추는 연결(DLX, 정확 덮개) | N-퀸을 줄·열의 정확 덮개와 대각선의 중복 금지로 바꾸고 연결을 복원하며 탐색합니다. |
| [algorithm/s-bits.html](./algorithm/s-bits.html) | 스도쿠 · 비트마스크 순차 탐색 | 단순 백트래킹처럼 왼쪽 위부터 채우지만, 줄·열·상자에 쓰인 숫자를 비트로 들고 다녀 들어갈 수 있는 숫자만 바로 골라 넣어 봅니다. |
| [algorithm/s-pairs.html](./algorithm/s-pairs.html) | 스도쿠 · 쌍 후보(naked pairs) 전파 | 같은 줄·열·상자에서 두 칸의 후보가 똑같이 두 숫자뿐이면, 그 두 숫자는 그 두 칸이 나눠 가지므로 같은 단위의 다른 칸 후보에서 지웁니다. |
| [algorithm/s-restart.html](./algorithm/s-restart.html) | 스도쿠 · 확률적 재시작 | 후보가 적은 칸부터 채우되 숫자를 무작위 순서로 넣어 봅니다. |
| [algorithm/s-anneal.html](./algorithm/s-anneal.html) | 스도쿠 · 시뮬레이티드 어닐링 | 상자마다 빠진 숫자를 아무렇게나 채운 뒤, 한 상자 안의 두 칸을 맞바꿔 줄·열 충돌 수를 줄여 갑니다. |
| [algorithm/k-vdp.html](./algorithm/k-vdp.html) | 배낭 채우기 · 가치 기준 동적 계획법 | 용량 대신 가치를 축으로 "가치 v를 만드는 최소 무게"를 표로 채웁니다. |
| [algorithm/k-mitm.html](./algorithm/k-mitm.html) | 배낭 채우기 · 반으로 나눠 탐색 | 물건을 앞뒤 두 무리로 나눠 각 무리의 부분집합을 모두 만듭니다. |
| [algorithm/k-bestfirst.html](./algorithm/k-bestfirst.html) | 배낭 채우기 · 최선 우선 분기 한정 | 분기 한정과 같은 상한을 쓰지만, 깊이 우선 대신 상한이 가장 높은 노드부터 우선순위 큐에서 꺼내 펼칩니다. |
| [algorithm/k-wordpar.html](./algorithm/k-wordpar.html) | 배낭 채우기 · 비트 병렬 DP(32칸 묶음) | 1차원 배낭 DP의 용량 32칸을 한 시각화 단계로 묶으며 실제 병렬 연산과의 차이를 설명합니다. |
| [algorithm/k-fptas.html](./algorithm/k-fptas.html) | 배낭 채우기 · 근사 스킴(FPTAS, ε = 0.25) | 가치를 K = ε·최대가치/n으로 나눠 내림한 작은 정수로 바꾼 뒤 가치 기준 DP로 풉니다. |
| [algorithm/k-frac.html](./algorithm/k-frac.html) | 배낭 채우기 · 분수 배낭(탐욕) | 분수 배낭의 비율순 탐욕과 원본의 조각 제거 뒤 0/1 출력이 갖는 차이를 설명합니다. |
| [algorithm/c-astar.html](./algorithm/c-astar.html) | 최소 동전 거스름돈 · A* 탐색 | 금액을 칸으로 보는 너비 우선 탐색에 "남은 금액 ÷ 가장 큰 동전(올림)"이라는 추정치를 더해, 0원에 가까워 보이는 금액부터 확장합니다. |
| [algorithm/c-greedybt.html](./algorithm/c-greedybt.html) | 최소 동전 거스름돈 · 되돌리기 있는 탐욕 | 탐욕처럼 큰 동전을 최대한 많이 쓰는 쪽부터 시도하되, 막히거나 더 나은 답이 불가능해지면 큰 동전을 하나씩 덜 쓰는 쪽으로 되돌아가 봅니다. |
| [algorithm/b-wf.html](./algorithm/b-wf.html) | 상자 채우기 · 최악 맞춤 | 들어갈 수 있는 상자 가운데 가장 많이 비어 있는 상자에 넣습니다. |
| [algorithm/b-awf.html](./algorithm/b-awf.html) | 상자 채우기 · 거의 최악 맞춤 | 들어갈 수 있는 상자 가운데 두 번째로 많이 비어 있는 상자에 넣습니다(하나뿐이면 그 상자). |
| [algorithm/b-harmonic.html](./algorithm/b-harmonic.html) | 상자 채우기 · 하모닉(k = 4) | 물건을 크기에 따라 (C/2, C], (C/3, C/2], (C/4, C/3], 그 이하의 네 부류로 나누고, 부류마다 따로 상자를 열어 다음 맞춤으로 채웁니다. |
| [algorithm/b-mffd.html](./algorithm/b-mffd.html) | 상자 채우기 · 수정 FFD(간략형) | 큰 물건(C/2 초과)마다 상자를 먼저 열고, 그 상자들을 덜 찬 쪽부터 보며 남은 물건 가운데 작은 두 개를 짝지어 넣을 수 있으면 넣습니다. |
| [algorithm/b-exact.html](./algorithm/b-exact.html) | 상자 채우기 · 정확 해(분기 한정) | 큰 것부터 처음 맞춤(FFD)의 결과를 첫 기록으로 두고, 물건을 큰 것부터 "이미 연 상자 중 하나 또는 새 상자"에 넣는 모든 경우를 탐색합니다. |
| [algorithm/lis-dp.html](./algorithm/lis-dp.html) | 최장 증가 부분 수열 · O(n²) 동적 계획법 | "i번째 값에서 끝나는 최장 증가 부분 수열의 길이"를 왼쪽부터 채웁니다. |
| [algorithm/lis-bin.html](./algorithm/lis-bin.html) | 최장 증가 부분 수열 · 이분 탐색(페이션스 정렬) | "길이 k인 증가 부분 수열의 가장 작은 끝값"을 tails 배열에 유지합니다. |
| [algorithm/lis-bit.html](./algorithm/lis-bit.html) | 최장 증가 부분 수열 · 펜윅 트리(값 기준) | 값을 순위로 바꿔 펜윅 트리에 "그 값 이하에서 끝나는 최장 길이"를 담습니다. |
| [algorithm/lcs-tab.html](./algorithm/lcs-tab.html) | 최장 공통 부분 수열 · 표 동적 계획법(상향식) | 두 문자열의 앞부분끼리 최장 공통 부분 수열 길이를 표의 왼쪽 위부터 채웁니다. |
| [algorithm/lcs-memo.html](./algorithm/lcs-memo.html) | 최장 공통 부분 수열 · 메모이제이션(하향식) | 맨 끝 (m, n)에서 시작해 필요한 칸만 재귀로 묻고, 한 번 구한 칸은 표에 적어 두어 다시 계산하지 않습니다. |
| [algorithm/lcs-2row.html](./algorithm/lcs-2row.html) | 최장 공통 부분 수열 · 두 줄 DP(공간 절약) | 표 전체 대신 바로 윗줄과 지금 줄 두 줄만 들고 같은 계산을 합니다. |
| [algorithm/ed-tab.html](./algorithm/ed-tab.html) | 편집 거리 · 표 동적 계획법(상향식) | 두 문자열의 앞부분끼리 편집 거리를 표의 왼쪽 위부터 채웁니다. |
| [algorithm/ed-memo.html](./algorithm/ed-memo.html) | 편집 거리 · 메모이제이션(하향식) | 맨 끝 (m, n)에서 시작해 필요한 칸만 재귀로 묻고, 한 번 구한 칸은 표에 적어 두어 다시 계산하지 않습니다. |
| [algorithm/ed-2row.html](./algorithm/ed-2row.html) | 편집 거리 · 두 줄 DP(공간 절약) | 표 전체 대신 바로 윗줄과 지금 줄 두 줄만 들고 같은 계산을 합니다. |
| [algorithm/rod-greedy.html](./algorithm/rod-greedy.html) | 막대 자르기 · 탐욕(길이당 가격순) | 남은 길이 안에서 "가격 ÷ 길이"가 가장 높은 조각을 잘라 내기를 되풀이합니다. |
| [algorithm/rod-memo.html](./algorithm/rod-memo.html) | 막대 자르기 · 메모이제이션(하향식) | "길이 n의 최고 수익 = 첫 조각 k의 가격 + 나머지 n−k의 최고 수익" 중 최댓값을 재귀로 풀고, 구한 길이는 표에 적어 둡니다. |
| [algorithm/rod-tab.html](./algorithm/rod-tab.html) | 막대 자르기 · 표 동적 계획법(상향식) | 길이 1부터 N까지 차례로, 첫 조각 길이 k를 모두 시험해 최고 수익을 표에 채웁니다. |
| [algorithm/mcm-greedy.html](./algorithm/mcm-greedy.html) | 행렬 곱셈 순서 · 탐욕(지금 가장 싼 곱부터) | 이웃한 두 행렬을 곱하는 비용이 가장 작은 쌍부터 먼저 곱해 하나로 합칩니다. |
| [algorithm/mcm-memo.html](./algorithm/mcm-memo.html) | 행렬 곱셈 순서 · 메모이제이션(하향식) | "A_i…A_j의 최소 비용 = 어디서 나눌지(k)를 모두 시험한 최솟값"을 재귀로 풀고, 구한 구간은 표에 적어 둡니다. |
| [algorithm/mcm-tab.html](./algorithm/mcm-tab.html) | 행렬 곱셈 순서 · 표 동적 계획법(구간 길이순) | 길이 2인 구간부터 시작해 구간을 한 칸씩 늘리며 표의 대각선을 채워 나갑니다. |
| [algorithm/bud-equal.html](./algorithm/bud-equal.html) | 예산 배분 · 균등 분배 | 예산을 사업 수로 똑같이 나누고 남는 단위는 앞 사업부터 하나씩 줍니다. |
| [algorithm/bud-greedy.html](./algorithm/bud-greedy.html) | 예산 배분 · 한계 이익 탐욕 | 예산을 한 단위씩 나눠 주며, 매번 "한 단위를 더 주면 수익이 가장 많이 느는" 사업에 줍니다. |
| [algorithm/bud-dp.html](./algorithm/bud-dp.html) | 예산 배분 · 다단계 동적 계획법 | 사업을 하나씩 더해 가며 "앞 j개 사업에 예산 b를 줄 때의 최고 수익"을 표로 채웁니다. |
| [algorithm/int-end.html](./algorithm/int-end.html) | 겹치지 않는 작업 선택 · 탐욕(일찍 끝나는 순) | 끝나는 시각이 이른 작업부터 보며, 이미 고른 마지막 작업과 겹치지 않으면 고릅니다. |
| [algorithm/int-start.html](./algorithm/int-start.html) | 겹치지 않는 작업 선택 · 탐욕(일찍 시작하는 순) | 시작이 이른 작업부터 보며 이미 고른 것들과 겹치지 않으면 고릅니다. |
| [algorithm/int-short.html](./algorithm/int-short.html) | 겹치지 않는 작업 선택 · 탐욕(짧은 작업 순) | 짧은 작업부터 보며 이미 고른 것들과 겹치지 않으면 고릅니다. |
| [algorithm/int-dp.html](./algorithm/int-dp.html) | 겹치지 않는 작업 선택 · 동적 계획법 + 이분 탐색 | 끝나는 순으로 정렬한 뒤 "앞 i개 작업에서 고를 수 있는 최대 개수"를 채웁니다. |
| [algorithm/mst-kruskal.html](./algorithm/mst-kruskal.html) | 최소 신장 트리 · 크러스칼 | 간선을 가벼운 것부터 하나씩 보며, 양 끝이 아직 다른 덩어리에 있으면(분리 집합으로 확인) 트리에 넣습니다. |
| [algorithm/mst-prim.html](./algorithm/mst-prim.html) | 최소 신장 트리 · 프림 | 정점 하나에서 시작해, 트리와 바깥을 잇는 간선 가운데 가장 가벼운 것을 우선순위 큐에서 꺼내 트리를 한 정점씩 키웁니다. |
| [algorithm/mst-boruvka.html](./algorithm/mst-boruvka.html) | 최소 신장 트리 · 보루프카 | 덩어리마다 바깥으로 나가는 가장 가벼운 간선을 동시에 하나씩 골라 한꺼번에 붙입니다. |
| [algorithm/mst-revdel.html](./algorithm/mst-revdel.html) | 최소 신장 트리 · 역삭제 | 크러스칼을 거꾸로 합니다. |
| [algorithm/apsp-floyd.html](./algorithm/apsp-floyd.html) | 모든 쌍 최단 거리 · 플로이드-워셜 | 경유할 수 있는 정점을 0번부터 하나씩 늘려 가며, 모든 (i, j) 쌍에 대해 "k를 거쳐 가는 길이 더 짧은가"를 확인합니다. |
| [algorithm/apsp-dijkstra.html](./algorithm/apsp-dijkstra.html) | 모든 쌍 최단 거리 · 모든 정점에서 다익스트라 | 정점마다 한 번씩 다익스트라를 돌려 그 정점에서 다른 모든 정점까지의 거리 한 줄을 채웁니다. |
| [algorithm/apsp-bellman.html](./algorithm/apsp-bellman.html) | 모든 쌍 최단 거리 · 모든 정점에서 벨만-포드 | 정점마다 모든 간선을 차례로 완화하는 일을, 더 바뀌는 거리가 없을 때까지 되풀이합니다. |
| [algorithm/apsp-spfa.html](./algorithm/apsp-spfa.html) | 모든 쌍 최단 거리 · 모든 정점에서 SPFA(대기열 벨만-포드) | 벨만-포드처럼 거리를 고치되, 거리가 바뀐 정점만 대기열에 넣어 그 이웃만 다시 봅니다. |
| [algorithm/topo-kahn.html](./algorithm/topo-kahn.html) | 위상 정렬 · 칸(진입 차수 대기열) | 들어오는 간선이 없는(선행 작업이 끝난) 정점을 대기열에 넣고, 하나씩 꺼내 순서에 붙인 뒤 그 정점에서 나가는 간선을 지웁니다. |
| [algorithm/topo-dfs.html](./algorithm/topo-dfs.html) | 위상 정렬 · 깊이 우선 탐색(끝나는 순서 뒤집기) | 깊이 우선 탐색으로 정점을 끝까지 따라가고, 더 갈 곳이 없어 "끝난" 정점을 차례로 모읍니다. |
| [algorithm/topo-naive.html](./algorithm/topo-naive.html) | 위상 정렬 · 반복 훑기(단순) | 남은 정점 전체를 처음부터 훑어 "아직 처리 안 된 선행 작업이 없는" 정점을 하나 찾을 때마다 순서에 붙입니다. |
| [algorithm/scc-tarjan.html](./algorithm/scc-tarjan.html) | 강연결 요소 · 타잔 | 깊이 우선 탐색 한 번으로 끝냅니다. |
| [algorithm/scc-kosaraju.html](./algorithm/scc-kosaraju.html) | 강연결 요소 · 코사라주 | 깊이 우선 탐색을 두 번 합니다. |
| [algorithm/scc-gabow.html](./algorithm/scc-gabow.html) | 강연결 요소 · 경로 기반(가보우) | 타잔과 같이 탐색 한 번으로 끝나지만 low 값 대신 스택 두 개를 씁니다. |
| [algorithm/asg-greedy.html](./algorithm/asg-greedy.html) | 최소 비용 배정 · 탐욕(가장 싼 칸부터) | 아직 짝이 없는 사람과 일 가운데 비용이 가장 싼 칸을 골라 짝지어 주기를 되풀이합니다. |
| [algorithm/asg-hungarian.html](./algorithm/asg-hungarian.html) | 최소 비용 배정 · 헝가리안 | 사람과 일마다 "잠재값"을 두고, 잠재값으로 줄인 비용이 0인 칸만으로 증가 경로를 찾아 짝을 하나씩 늘립니다. |
| [algorithm/asg-ssp.html](./algorithm/asg-ssp.html) | 최소 비용 배정 · 최단 증가 경로(최소 비용 유량) | 배정을 유량 문제로 봅니다. |
| [algorithm/mf-ff.html](./algorithm/mf-ff.html) | 최대 유량 · 포드-풀커슨(깊이 우선) | 잔여 용량이 남은 간선만 따라 출발점에서 도착점까지 아무 경로나 깊이 우선으로 찾아, 그 경로의 가장 좁은 곳만큼 흘리기를 되풀이합니다. |
| [algorithm/mf-ek.html](./algorithm/mf-ek.html) | 최대 유량 · 에드먼즈-카프(너비 우선) | 포드-풀커슨과 같지만 증가 경로를 너비 우선 탐색으로 찾아 늘 간선 수가 가장 적은 경로를 씁니다. |
| [algorithm/mf-dinic.html](./algorithm/mf-dinic.html) | 최대 유량 · 디닉 | 너비 우선 탐색으로 출발점에서의 거리(층)를 매기고, 층이 하나씩 늘어나는 간선만 써서 막힐 때까지 여러 경로로 한꺼번에 흘립니다(막힌 간선은 다시 보지 않음). |
| [algorithm/mf-scale.html](./algorithm/mf-scale.html) | 최대 유량 · 용량 스케일링 | 처음에는 잔여 용량이 큰(Δ 이상) 간선만으로 경로를 찾아 굵은 흐름부터 흘리고, 더 없으면 Δ를 절반으로 줄여 가늘게 다듬습니다. |
| [algorithm/kt-naive.html](./algorithm/kt-naive.html) | 기사의 여행 · 단순 백트래킹 | 기사가 갈 수 있는 여덟 방향을 늘 같은 순서로 시도하고, 막히면 한 수 물러나 다음 방향을 시도합니다. |
| [algorithm/kt-warnsdorff.html](./algorithm/kt-warnsdorff.html) | 기사의 여행 · 바른스도르프 규칙 + 되돌림 | 다음 칸 가운데 "그 칸에서 또 갈 수 있는 칸이 가장 적은" 곳부터 갑니다. |
| [algorithm/kt-warn-center.html](./algorithm/kt-warn-center.html) | 기사의 여행 · 바른스도르프 + 가장자리 우선 | 바른스도르프 규칙에서 갈 곳의 수가 같으면 판 가운데에서 먼 칸부터 갑니다. |
| [algorithm/kt-greedy.html](./algorithm/kt-greedy.html) | 기사의 여행 · 순수 탐욕(되돌림 없음) | 바른스도르프 규칙으로 한 칸씩 나아가기만 하고 되돌리지 않습니다. |
| [algorithm/col-greedy.html](./algorithm/col-greedy.html) | 그래프 색칠 · 탐욕(번호 순서) | 정점을 번호 순서대로 보며, 이웃이 아직 안 쓴 가장 작은 번호의 색을 칠합니다. |
| [algorithm/col-wp.html](./algorithm/col-wp.html) | 그래프 색칠 · 웰시-파월(차수 큰 정점부터) | 이웃이 많은 정점부터 칠하는 탐욕입니다. |
| [algorithm/col-dsatur.html](./algorithm/col-dsatur.html) | 그래프 색칠 · DSATUR(포화도 우선) | 이웃에 이미 쓰인 서로 다른 색이 가장 많은(포화도가 높은) 정점을 매번 골라 칠합니다. |
| [algorithm/col-bt.html](./algorithm/col-bt.html) | 그래프 색칠 · 백트래킹(색 수를 늘려 가며) | "색 k개로 칠할 수 있는가"를 번호 순서 백트래킹으로 확인하고, 안 되면 k를 하나 늘려 처음부터 다시 합니다. |
| [algorithm/col-bnb.html](./algorithm/col-bnb.html) | 그래프 색칠 · DSATUR 분기 한정 | 포화도가 가장 높은 정점부터 칠하는 백트래킹으로, 지금까지 찾은 최소 색 수 이상이 될 가지는 바로 자릅니다. |
| [algorithm/ham-naive.html](./algorithm/ham-naive.html) | 해밀턴 경로 · 단순 백트래킹 | 시작점에서 이웃을 번호 순서대로 하나씩 이어 가다가, 더 갈 곳이 없으면 한 칸 물러나 다른 이웃을 시도합니다. |
| [algorithm/ham-warn.html](./algorithm/ham-warn.html) | 해밀턴 경로 · 출구 적은 이웃부터(바른스도르프식) | 다음 정점 후보 가운데 "아직 안 간 이웃이 가장 적은" 정점부터 갑니다. |
| [algorithm/ham-prune.html](./algorithm/ham-prune.html) | 해밀턴 경로 · 연결성 가지치기 백트래킹 | 번호 순서로 이어 가되, 한 칸 갈 때마다 "남은 정점이 모두 이어져 있는가, 막다른 정점이 둘 이상 생기지 않았는가"를 확인해 가망 없는 가지를 미리 자릅니다. |
| [algorithm/ham-dp.html](./algorithm/ham-dp.html) | 해밀턴 경로 · 비트마스크 동적 계획법(헬드-카프) | "방문한 정점 집합 S와 마지막 정점 v"마다 시작점에서 거기까지 가는 경로가 있는지를 표로 채웁니다. |
| [algorithm/ss-bt.html](./algorithm/ss-bt.html) | 부분집합 합 · 경계 가지치기 백트래킹 | 큰 수부터 넣어 보되, 넣으면 목표를 넘는 수는 건너뛰고, 남은 수를 다 넣어도 목표에 못 미치면 그 가지를 통째로 버립니다. |
| [algorithm/ss-dp.html](./algorithm/ss-dp.html) | 부분집합 합 · 도달 가능 표(동적 계획법) | "앞 i개 수로 합 s를 만들 수 있는가"를 표로 채웁니다. |
| [algorithm/ss-mitm.html](./algorithm/ss-mitm.html) | 부분집합 합 · 반으로 나눠 탐색 | 수를 두 무리로 나눠 각각의 모든 부분집합 합을 만들고(2^(n/2)씩), 뒤 무리의 합을 정렬해 둔 뒤 앞 무리의 합마다 "목표 − 합"이 있는지 이분 탐색합니다. |
| [algorithm/perm-heap.html](./algorithm/perm-heap.html) | 순열 생성 · 힙 알고리즘 | 매번 원소 두 개만 맞바꿔 다음 순열을 만듭니다. |
| [algorithm/perm-lex.html](./algorithm/perm-lex.html) | 순열 생성 · 사전순 다음 순열 | 오른쪽에서부터 처음으로 작아지는 자리 i를 찾고, 그보다 큰 수 중 가장 오른쪽 것과 바꾼 뒤 i 뒤를 뒤집습니다. |
| [algorithm/perm-sjt.html](./algorithm/perm-sjt.html) | 순열 생성 · 스타인하우스-존슨-트로터(이웃 교환) | 수마다 왼쪽·오른쪽 방향을 두고, 움직일 수 있는 가장 큰 수를 그 방향의 이웃과 맞바꿉니다. |
| [algorithm/perm-bt.html](./algorithm/perm-bt.html) | 순열 생성 · 백트래킹(사용 표시) | 자리를 왼쪽부터 채우며, 아직 안 쓴 수를 작은 것부터 하나씩 놓아 보고 끝까지 채우면 출력한 뒤 되돌아갑니다. |
| [algorithm/comb-bt.html](./algorithm/comb-bt.html) | 조합 생성 · 재귀 백트래킹 | 다음에 고를 수를 직전에 고른 수보다 큰 것 중에서 차례로 고르고, 남은 수로는 k개를 못 채우면 그 가지를 바로 끝냅니다. |
| [algorithm/comb-lex.html](./algorithm/comb-lex.html) | 조합 생성 · 사전순 다음 조합(반복) | 고른 자리 목록 c[0…k−1]에서 오른쪽부터 더 늘릴 수 있는 자리를 찾아 1 늘리고, 그 뒤 자리들은 바로 다음 수부터 차례로 다시 채웁니다. |
| [algorithm/comb-gray.html](./algorithm/comb-gray.html) | 조합 생성 · 회전문 순서(그레이 순서) | 다음 조합이 이전 조합과 "하나 빼고 하나 넣기"만 다르도록 차례를 정합니다. |
| [algorithm/p8-bfs.html](./algorithm/p8-bfs.html) | 8퍼즐 · 너비 우선 탐색 | 시작 상태에서 한 번 밀어 닿는 상태, 두 번 밀어 닿는 상태… 순서로 겹겹이 넓혀 갑니다. |
| [algorithm/p8-astar-man.html](./algorithm/p8-astar-man.html) | 8퍼즐 · A* (맨해튼 거리) | "지금까지 민 수 g + 각 조각이 제자리까지 가로·세로로 떨어진 거리의 합 h"가 가장 작은 상태부터 펼칩니다. |
| [algorithm/p8-astar-mis.html](./algorithm/p8-astar-mis.html) | 8퍼즐 · A* (제자리 아닌 조각 수) | A*와 같지만 h로 "제자리에 있지 않은 조각의 개수"만 씁니다. |
| [algorithm/p8-greedy.html](./algorithm/p8-greedy.html) | 8퍼즐 · 탐욕 최선 우선(맨해튼) | 지금까지 민 수는 무시하고 맨해튼 거리 h만 가장 작은 상태부터 펼칩니다. |
| [algorithm/p8-ida.html](./algorithm/p8-ida.html) | 8퍼즐 · IDA* (맨해튼) | f = g + h가 한계를 넘는 가지는 자르는 깊이 우선 탐색을, 한계를 넘었던 f의 최솟값으로 올려 가며 되풀이합니다. |
| [algorithm/bs-linear.html](./algorithm/bs-linear.html) | 정렬된 배열 검색 · 선형 탐색 | 처음부터 하나씩 차례로 봅니다. |
| [algorithm/bs-binary.html](./algorithm/bs-binary.html) | 정렬된 배열 검색 · 이진 탐색 | 구간 한가운데 값과 비교해 찾는 값이 있을 수 없는 절반을 버리기를 되풀이합니다. |
| [algorithm/bs-interp.html](./algorithm/bs-interp.html) | 정렬된 배열 검색 · 보간 탐색 | 사전에서 "ㅎ"을 뒤쪽부터 펴듯, 값의 크기에 비례한 위치를 짐작해 들여다봅니다. |
| [algorithm/bs-exp.html](./algorithm/bs-exp.html) | 정렬된 배열 검색 · 지수 탐색(달리기) | 1, 2, 4, 8…칸씩 두 배로 뛰며 찾는 값을 넘는 지점을 찾은 뒤, 마지막 구간만 이진 탐색합니다. |
| [algorithm/bs-jump.html](./algorithm/bs-jump.html) | 정렬된 배열 검색 · 점프 탐색 | √n칸씩 건너뛰며 찾는 값을 넘는 블록을 찾고, 그 블록 안에서만 하나씩 봅니다. |
| [algorithm/str-kmp.html](./algorithm/str-kmp.html) | 문자열 검색 · KMP(크누스-모리스-프랫) | 찾을 말에서 "앞부분이 곧 뒷부분이기도 한 길이"를 미리 표(실패 함수)로 만들어 둡니다. |
| [algorithm/str-bm.html](./algorithm/str-bm.html) | 문자열 검색 · 보이어-무어 | 찾을 말의 끝 글자부터 거꾸로 비교합니다. |
| [algorithm/str-rk.html](./algorithm/str-rk.html) | 문자열 검색 · 라빈-카프(굴러가는 해시) | 찾을 말의 해시값과 본문 창의 해시값을 비교하고, 같을 때만 글자를 직접 확인합니다. |
| [algorithm/hull-jarvis.html](./algorithm/hull-jarvis.html) | 볼록 껍질 · 자비스 행진(선물 포장) | 가장 왼쪽 점에서 시작해, 다른 모든 점이 한쪽에 오도록 하는 다음 점을 매번 전체를 훑어 찾습니다. |
| [algorithm/hull-graham.html](./algorithm/hull-graham.html) | 볼록 껍질 · 그레이엄 스캔 | 가장 아래 점을 기준으로 나머지를 각도순으로 정렬한 뒤, 차례로 껍질 스택에 넣습니다. |
| [algorithm/hull-monotone.html](./algorithm/hull-monotone.html) | 볼록 껍질 · 단조 사슬(앤드루) | 점을 x좌표순으로 정렬하고 왼쪽에서 오른쪽으로 아래 껍질을, 오른쪽에서 왼쪽으로 위 껍질을 그레이엄 스캔처럼 쌓습니다. |
| [algorithm/hull-quick.html](./algorithm/hull-quick.html) | 볼록 껍질 · 퀵헐 | 가장 왼쪽·오른쪽 점을 잇는 선을 기준으로 양쪽에서 가장 먼 점을 찾아 삼각형을 만들고, 그 안의 점은 모두 버린 뒤 남은 바깥 부분에서 같은 일을 되풀이합니다(퀵 정렬과 닮은 분할 정복). |
| [algorithm/cp-dc.html](./algorithm/cp-dc.html) | 가장 가까운 두 점 · 분할 정복 | x좌표로 반씩 나눠 양쪽의 최소 거리 d를 재귀로 구한 뒤, 가운데 선에서 d 이내의 띠 안 점들만 y순으로 보며 바로 다음 몇 개(최대 7개)와만 거리를 잽니다. |
| [algorithm/cp-sweep.html](./algorithm/cp-sweep.html) | 가장 가까운 두 점 · 스윕 라인(훑는 선) | 세로선을 왼쪽에서 오른쪽으로 훑으며, 선에서 최소 거리 d 이내의 점들만 y순 목록에 들고 다닙니다. |
| [algorithm/cp-grid.html](./algorithm/cp-grid.html) | 가장 가까운 두 점 · 격자 해시(점진적) | 지금까지의 최소 거리 d를 칸 크기로 하는 격자에 점을 하나씩 넣으며, 새 점과 같은 칸·이웃 칸의 점들만 잽니다. |
| [algorithm/pr-trial.html](./algorithm/pr-trial.html) | 소수 구하기 · 시행 나눗셈 | 수 k마다 2부터 √k까지 모든 수로 나눠 봅니다. |
| [algorithm/pr-trial-p.html](./algorithm/pr-trial-p.html) | 소수 구하기 · 소수로만 시행 나눗셈 | 지금까지 찾은 소수만으로, 그것도 √k 이하까지만 나눠 봅니다. |
| [algorithm/pr-erat.html](./algorithm/pr-erat.html) | 소수 구하기 · 에라토스테네스의 체 | 2부터 올라가며, 아직 지워지지 않은 수를 소수로 확정하고 그 배수를 p²부터 모두 지웁니다. |
| [algorithm/pr-linear.html](./algorithm/pr-linear.html) | 소수 구하기 · 선형 체(오일러) | 합성수를 "가장 작은 소인수 × 나머지"로 딱 한 번만 지웁니다. |
| [algorithm/pow-naive.html](./algorithm/pow-naive.html) | 나머지 거듭제곱 · 반복 곱셈 | a를 e번 곱합니다. |
| [algorithm/pow-rec.html](./algorithm/pow-rec.html) | 나머지 거듭제곱 · 분할 정복(재귀 제곱) | a^e = (a^(e/2))²이고, e가 홀수면 a를 한 번 더 곱합니다. |
| [algorithm/pow-r2l.html](./algorithm/pow-r2l.html) | 나머지 거듭제곱 · 이진 거듭제곱(오른쪽부터) | 지수를 2진수로 보고 낮은 자리부터 읽습니다. |
| [algorithm/pow-l2r.html](./algorithm/pow-l2r.html) | 나머지 거듭제곱 · 이진 거듭제곱(왼쪽부터) | 지수의 높은 자리부터 읽으며 결과를 매번 제곱하고, 1인 자리에서는 a를 한 번 더 곱합니다. |
| [algorithm/pow-window.html](./algorithm/pow-window.html) | 나머지 거듭제곱 · 슬라이딩 윈도(k = 3) | 지수의 비트 묶음을 미리 계산한 홀수 거듭제곱과 결합하는 방법을 설명합니다. |
| [algorithm/fib-memo.html](./algorithm/fib-memo.html) | 피보나치 수 · 메모이제이션 | 재귀는 그대로 두고, 한 번 구한 F(k)는 표에 적어 두었다가 다시 쓰입니다. |
| [algorithm/fib-iter.html](./algorithm/fib-iter.html) | 피보나치 수 · 반복(변수 두 개) | 앞의 두 값만 들고 F(0), F(1), F(2)…를 차례로 계산합니다. |
| [algorithm/fib-matrix.html](./algorithm/fib-matrix.html) | 피보나치 수 · 행렬 거듭제곱 | [[1,1],[1,0]]을 n제곱하면 오른쪽 위에 F(n)이 나옵니다. |
| [algorithm/fib-double.html](./algorithm/fib-double.html) | 피보나치 수 · 빠른 배증 | F(2k) = F(k)·(2F(k+1) − F(k)), F(2k+1) = F(k)² + F(k+1)² 공식으로 n의 2진수 자리를 위에서부터 읽으며 k를 두 배씩 키웁니다. |
| [algorithm/h-chain.html](./algorithm/h-chain.html) | 해시 충돌 해결 · 체이닝(연결 목록) | 칸마다 연결 목록을 두고, 같은 칸으로 오는 키는 그 목록에 이어 붙입니다. |
| [algorithm/h-linear.html](./algorithm/h-linear.html) | 해시 충돌 해결 · 선형 조사 | 칸이 차 있으면 바로 다음 칸, 그다음 칸…을 차례로 봅니다. |
| [algorithm/h-quad.html](./algorithm/h-quad.html) | 해시 충돌 해결 · 이차 조사 | 1, 3, 6, 10…(삼각수)칸씩 점점 멀리 뛰어 봅니다. |
| [algorithm/h-double.html](./algorithm/h-double.html) | 해시 충돌 해결 · 이중 해싱 | 두 번째 해시 함수로 키마다 다른 보폭을 정해 그만큼씩 건너뜁니다. |
| [algorithm/h-robin.html](./algorithm/h-robin.html) | 해시 충돌 해결 · 로빈 후드 해싱 | 선형 조사와 같지만, 칸에 있는 키보다 지금 키가 원래 자리에서 더 멀리 밀려왔으면 자리를 뺏고 원래 키를 대신 밀어냅니다. |
| [algorithm/hf-heap.html](./algorithm/hf-heap.html) | 기호 부호화 · 허프만(우선순위 큐) | 빈도가 가장 작은 두 덩어리를 꺼내 하나로 묶고 다시 넣기를, 하나만 남을 때까지 되풀이합니다. |
| [algorithm/hf-twoq.html](./algorithm/hf-twoq.html) | 기호 부호화 · 허프만(대기열 두 개) | 기호를 빈도순으로 한 번 정렬한 뒤, 기호 대기열과 묶음 대기열 두 줄의 맨 앞만 비교해 가장 작은 둘을 꺼냅니다. |
| [algorithm/hf-sf.html](./algorithm/hf-sf.html) | 기호 부호화 · 섀넌-파노 | 빈도순으로 늘어놓은 기호를 빈도 합이 가장 비슷한 두 무리로 나눠 앞 무리에 0, 뒤 무리에 1을 붙이고, 각 무리를 다시 나눕니다. |
| [algorithm/hf-fixed.html](./algorithm/hf-fixed.html) | 기호 부호화 · 고정 길이 부호 | 빈도와 상관없이 모든 기호에 ⌈log₂ k⌉비트짜리 번호를 붙입니다. |
| [algorithm/lz77-naive.html](./algorithm/lz77-naive.html) | 반복을 이용한 압축 · LZ77(창 전체 훑기) | 지난 255글자(창)에서 앞으로 올 글자들과 가장 길게 일치하는 곳을 창 전체를 하나씩 비교해 찾고, (거리, 길이, 다음 글자)로 적습니다. |
| [algorithm/lz77-hash.html](./algorithm/lz77-hash.html) | 반복을 이용한 압축 · LZ77(해시 사슬) | deflate(zip)처럼 세 글자 조각마다 그 조각이 나왔던 위치들을 해시 사슬로 묶어 둡니다. |
| [algorithm/lz78.html](./algorithm/lz78.html) | 반복을 이용한 압축 · LZ78(자라는 사전) | 창 대신 지금까지 본 구절을 사전(트라이)에 쌓습니다. |
| [algorithm/lzw.html](./algorithm/lzw.html) | 반복을 이용한 압축 · LZW(GIF·옛 유닉스 compress) | LZ78과 같지만 사전을 모든 한 글자로 미리 채워 두고 사전 번호만 적습니다. |
| [algorithm/rle.html](./algorithm/rle.html) | 반복을 이용한 압축 · 런 길이 부호화(RLE) | 같은 글자가 이어지는 구간을 (글자, 개수)로 적습니다. |
| [algorithm/ttt-minimax.html](./algorithm/ttt-minimax.html) | 틱택토 수 읽기 · 미니맥스(전체 트리) | 내 차례에는 가장 좋은 수, 상대 차례에는 나에게 가장 나쁜 수를 고른다고 보고 게임 끝까지 모든 수를 읽습니다. |
| [algorithm/ttt-ab.html](./algorithm/ttt-ab.html) | 틱택토 수 읽기 · 알파-베타 가지치기 | 미니맥스와 같은 값을 내지만, "이 가지는 상대가 절대 허락하지 않는다"가 밝혀지는 순간(α ≥ β) 나머지 수를 읽지 않습니다. |
| [algorithm/ttt-ab-order.html](./algorithm/ttt-ab-order.html) | 틱택토 수 읽기 · 알파-베타 + 수 정렬 | 알파-베타에 "이기는 수 → 막는 수 → 가운데 → 귀 → 변" 순서를 더해 좋은 수를 먼저 읽습니다. |
| [algorithm/ttt-memo.html](./algorithm/ttt-memo.html) | 틱택토 수 읽기 · 미니맥스 + 국면 기억표 | 수 순서만 다르고 같은 판이 되는 국면(전치)이 많다는 점을 이용해, 한 번 값을 구한 판은 표에 적어 두고 다시 만나면 바로 씁니다. |
| [algorithm/ttt-mcts.html](./algorithm/ttt-mcts.html) | 틱택토 수 읽기 · 몬테카를로 트리 탐색(UCT) | 정해진 횟수만큼 "유망하거나 덜 가 본 수를 따라 내려가기 → 새 수 하나 펼치기 → 끝까지 무작위로 두기 → 결과를 거슬러 올려 보내기"를 되풀이하고, 가장 많이 가 본 수를 고릅니다. |
| [algorithm/life-naive.html](./algorithm/life-naive.html) | 생명 게임 계산 · 전체 훑기 | 세대마다 모든 칸의 이웃 8칸을 세어 다음 상태를 정합니다. |
| [algorithm/life-active.html](./algorithm/life-active.html) | 생명 게임 계산 · 바뀐 곳 주변만 | 지난 세대에 상태가 바뀐 칸과 그 이웃만 다음 세대에 다시 계산합니다. |
| [algorithm/life-bits.html](./algorithm/life-bits.html) | 생명 게임 계산 · 비트 병렬(32칸 묶음) | 한 줄을 32칸씩 기계어 한 단어의 비트로 묶고, 이웃 수 세기를 비트 연산(가산기 회로)으로 32칸에 동시에 합니다. |
| [algorithm/tr-fixed.html](./algorithm/tr-fixed.html) | 교차로 신호 제어 · 고정 주기 | 차가 있든 없든 남북 20초, 동서 20초를 번갈아 켭니다. |
| [algorithm/tr-actuated.html](./algorithm/tr-actuated.html) | 교차로 신호 제어 · 감응식(빈틈 감지) | 최소 6초 초록불을 준 뒤, 초록 쪽에 기다리는 차가 없어지면 바로 신호를 넘깁니다. |
| [algorithm/tr-longest.html](./algorithm/tr-longest.html) | 교차로 신호 제어 · 긴 줄 우선 | 최소 6초가 지나면 양쪽 대기 줄을 비교해, 빨간불 쪽 줄이 초록 쪽보다 3대 이상 길면 넘깁니다. |
| [algorithm/cw-memo.html](./algorithm/cw-memo.html) | 동전 조합 수 세기 · 메모이제이션 | 같은 점화식에서 (동전 번호, 금액)마다 한 번 센 값은 표에 적어 두고 다시 씁니다. |
| [algorithm/cw-dp2d.html](./algorithm/cw-dp2d.html) | 동전 조합 수 세기 · 표 동적 계획법(2차원) | 동전 종류를 하나씩 늘려 가며 "앞 i종류로 금액 a를 만드는 방법 수"를 표로 채웁니다. |
| [algorithm/cw-dp1d.html](./algorithm/cw-dp1d.html) | 동전 조합 수 세기 · 1차원 배열 동적 계획법 | 표 대신 금액 배열 하나만 두고, 동전마다 작은 금액부터 dp[a] += dp[a − 동전]을 더해 갑니다. |

### 알고리즘 주제별 비교

| 자료 | 분류 | 내용 |
| --- | --- | --- |
| [algorithm/topics/sort.html](./algorithm/topics/sort.html) | 정렬 비교 | 해설 24개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/maze.html](./algorithm/topics/maze.html) | 미로 만들기 비교 | 해설 11개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/queens.html](./algorithm/topics/queens.html) | N-퀸 비교 | 해설 7개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/sudoku.html](./algorithm/topics/sudoku.html) | 스도쿠 비교 | 해설 9개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/knap.html](./algorithm/topics/knap.html) | 배낭 채우기 비교 | 해설 11개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/coins.html](./algorithm/topics/coins.html) | 최소 동전 거스름돈 비교 | 해설 6개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/bins.html](./algorithm/topics/bins.html) | 상자 채우기 비교 | 해설 10개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/path.html](./algorithm/topics/path.html) | 길 찾기 비교 | 해설 14개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/lis.html](./algorithm/topics/lis.html) | 최장 증가 부분 수열 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/lcs.html](./algorithm/topics/lcs.html) | 최장 공통 부분 수열 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/edit.html](./algorithm/topics/edit.html) | 편집 거리 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/rod.html](./algorithm/topics/rod.html) | 막대 자르기 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/mcm.html](./algorithm/topics/mcm.html) | 행렬 곱셈 순서 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/budget.html](./algorithm/topics/budget.html) | 예산 배분 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/interval.html](./algorithm/topics/interval.html) | 겹치지 않는 작업 선택 비교 | 해설 4개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/mst.html](./algorithm/topics/mst.html) | 최소 신장 트리 비교 | 해설 4개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/apsp.html](./algorithm/topics/apsp.html) | 모든 쌍 최단 거리 비교 | 해설 4개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/topo.html](./algorithm/topics/topo.html) | 위상 정렬 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/scc.html](./algorithm/topics/scc.html) | 강연결 요소 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/assign.html](./algorithm/topics/assign.html) | 최소 비용 배정 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/maxflow.html](./algorithm/topics/maxflow.html) | 최대 유량 비교 | 해설 4개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/knight.html](./algorithm/topics/knight.html) | 기사의 여행 비교 | 해설 4개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/coloring.html](./algorithm/topics/coloring.html) | 그래프 색칠 비교 | 해설 5개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/hamilton.html](./algorithm/topics/hamilton.html) | 해밀턴 경로 비교 | 해설 4개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/subset.html](./algorithm/topics/subset.html) | 부분집합 합 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/perm.html](./algorithm/topics/perm.html) | 순열 생성 비교 | 해설 4개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/combo.html](./algorithm/topics/combo.html) | 조합 생성 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/puzzle8.html](./algorithm/topics/puzzle8.html) | 8퍼즐 비교 | 해설 5개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/bsearch.html](./algorithm/topics/bsearch.html) | 정렬된 배열 검색 비교 | 해설 5개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/strsearch.html](./algorithm/topics/strsearch.html) | 문자열 검색 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/hull.html](./algorithm/topics/hull.html) | 볼록 껍질 비교 | 해설 4개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/closest.html](./algorithm/topics/closest.html) | 가장 가까운 두 점 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/primes.html](./algorithm/topics/primes.html) | 소수 구하기 비교 | 해설 4개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/power.html](./algorithm/topics/power.html) | 나머지 거듭제곱 비교 | 해설 5개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/fib.html](./algorithm/topics/fib.html) | 피보나치 수 비교 | 해설 4개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/hash.html](./algorithm/topics/hash.html) | 해시 충돌 해결 비교 | 해설 5개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/huffman.html](./algorithm/topics/huffman.html) | 기호 부호화 비교 | 해설 4개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/lz.html](./algorithm/topics/lz.html) | 반복을 이용한 압축 비교 | 해설 5개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/ttt.html](./algorithm/topics/ttt.html) | 틱택토 수 읽기 비교 | 해설 5개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/life.html](./algorithm/topics/life.html) | 생명 게임 계산 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/traffic.html](./algorithm/topics/traffic.html) | 교차로 신호 제어 비교 | 해설 3개의 원리와 시간·공간 복잡도 |
| [algorithm/topics/coinways.html](./algorithm/topics/coinways.html) | 동전 조합 수 세기 비교 | 해설 3개의 원리와 시간·공간 복잡도 |

루트 서가의 알고리즘 분류에서는 42개 주제를 골라 각 알고리즘의 한 줄 설명과 시간·공간 복잡도를 비교할 수 있습니다. 알고리즘 해설의 편집용 HTML 원본 263개는 `algorithm/_sources/`에 있습니다. 원본과 출력 파일은 같은 설명의 두 형태이며 위 가이드 수에는 독자가 여는 출력 파일만 셉니다. 포함·제외 목록과 원본 지문은 `algorithm/catalog.json`에 있습니다.

## 참고

- 모델 크기·성능·라이선스, 도구 버전과 설정은 작성 시점 기준이며 변할 수 있습니다. 문서에 기재된 작성 기준과 출처·참고 링크를 확인하세요.
- STT·TTS 가이드는 공식 자료를 정리한 선택 노트이며 실제 보드의 실측 결과는 포함하지 않습니다. CCTV의 가격·속도·용량도 대략치입니다.
- 구조도와 명령어·설정·의사 코드 예제의 생략 사항과 검증 범위는 각 문서의 안내를 따릅니다. 실제 적용 시에는 사용하는 버전과 환경에서 확인하세요.
- 새 자료를 추가하거나 내용을 바꿀 때는 위 표와 `index.html`의 목차 카드도 함께 갱신합니다.
