# 진행 상황

2026-12-04 기준. 계획은 [report.md](report.md), 근거는 [research.md](research.md). 상태는 이 문서에만 적는다.

## 지금 단계

1단계 1~12번의 코드를 모두 작성하고 커밋해 푸시했다(2026-10-22). 2026-10-25에 첫 릴리스 v0.1.0을 macOS·Windows로 공개했다. 2026-11-02 저장소를 실수로 지워 다시 만들고, 서명 키를 새로 만들어 v0.1.0을 다시 공개했다(아래 "저장소 다시 만들기"). 2026-11-04 종합 검토를 하고, 그중 0.1.1 전에 고칠 항목을 고쳤다(아래 "0.1.1 전에 고친 것"). 같은 날 v0.1.1을 공개했다(설치 확인 없이, 사용자 요청). 2026-11-16 댓글·게시물 설명·e621 링크를 넣어 v0.1.2를 공개했다(설치 확인과 실제 앱 확인 없이, 사용자 요청). 2026-11-23 e621이 게시물 응답을 새 형식으로 바꿔(2026-11-13) v0.1.2에서 게시물을 불러오지 못하는 것을 확인하고, 새 형식으로 옮겨 같은 날 v0.1.3으로 공개했다(research.md 2절, 설치 확인과 개발 앱 화면 확인 없이, 사용자 요청). 2026-12-04 뷰어에 게시물 링크 복사를 넣어 v0.1.4로 공개했다(macOS 개발 앱에서 사용자가 확인, 설치 확인 없이, 사용자 요청). 남은 것은 설치본 확인과 첫 앱 안 업데이트(아래 "다음 할 일"), 사용자가 손으로 해 보는 확인(아래 "남은 일")이다.

- **1~8번**(공개 저장소 https://github.com/nyabi-gh/Tailgate 에 올림): 터널·킬 스위치·`media://`(동영상 블록 캐시), API 계층, 계정(로그인·키체인), 검색(태그 칩·자동완성·정렬·3:4 격자·가상/무한 스크롤), 블랙리스트(e621 사이트와 같은 규칙), 뷰어(전환 효과·줌·원본·GIF·동영상·정보 패널), 즐겨찾기·투표·다운로드와 즐겨찾기 화면.
- **9번 연결 설정**: 설정 화면의 계정·연결 칸, 직접 / WireGuard 파일 / Mullvad 로그인·위치 선택, 서버 목록 디스크 캐시, 실행 중 끊김 감지·자동 재연결, 라우트 전환 시 연결 끊기. 같은 날 검색 화면이 태그 없이 최신 게시물로 열리게 바꿨다(따로 홈 버튼 없음, report.md 3절).
- **터널 직후 `TtlExpired`**: 원인을 재현으로 확인했다(research.md 7절). 같은 Mullvad 기기 키로 터널이 둘 떠 있으면 먼저 연결한 쪽이 응답을 받지 못한다. 앱을 한 번에 하나만 실행되게 하고, WireGuard 파일 칸에 안내를 넣었다. 조사 중 `jp-tyo-wg-002`가 핸드셰이크에 전혀 답하지 않는 것을 찾아, 답하지 않은 서버는 실행 중 후보에서 빼고 바로 다른 서버로 다시 시도하게 했다. 터널 패킷 로그(`RUST_LOG=tunnel_packets=trace`)를 남겼다.
- **10번 설정**(report.md 12절의 네 단계): 10-1 설정 파일의 일반 칸·언어 선택·18세 확인, 10-2 칸 폭 기억·최근 검색어·블랙리스트 다시 받기, 10-3 다운로드 폴더·파일 이름 규칙, 10-4 이미지 디스크 캐시·비우기. 설정 화면 칸 순서는 일반 / 계정 / 연결 / 보기 / 다운로드 / 저장 공간.
- **11번 배포**: 버전은 `Cargo.toml` 한곳, CI(두 플랫폼 검사), 라이선스 고지, 업데이터와 설정의 정보 칸, 배포 워크플로(주석 태그 → 초안 릴리스). macOS는 ad-hoc 서명이고 공증하지 않는다(사용자 결정, README의 `xattr` 안내). Windows 산출물은 실제 기기에서 확인할 때까지 공개하지 않기로 했다가 2026-10-25 사용자 결정으로 v0.1.0부터 함께 공개한다(배포 워크플로가 `-setup.exe`와 `latest.json`의 `windows-x86_64`를 만듦).
- **12번 인기·풀·세트**: 첫 릴리스 전에 2단계에서 당겨 왔다. 인기(일·주·월), 풀 목록·풀 순서 읽기, 세트 목록·열람과 뷰어에서 넣기·빼기.
- **푸시**: 2026-12-04 `912e4a8`(Release 0.1.4)까지 `origin/main`에 올렸다.
- **v0.1.4**(2026-12-04): 뷰어의 게시물 링크 복사(`#id` 옆 버튼, ⌘C / Ctrl C). `912e4a8`에서 CI 47251285929 통과 → 주석 태그 `v0.1.4` → 배포 워크플로 47252860364(작업 6개 통과) → 초안 → 사용자 요청으로 설치 확인 없이 공개. https://github.com/nyabi-gh/Tailgate/releases/tag/v0.1.4 (Latest)
- **v0.1.3**(2026-11-23): e621의 새 게시물 형식(2026-11-13 기본이 됨)을 읽음. v0.1.2는 검색·인기·즐겨찾기·풀·세트가 모두 디코딩 오류였다. `cc00b92`에서 CI 45159031811 통과 → 주석 태그 `v0.1.3` → 배포 워크플로 45160975332(작업 6개 통과) → 초안 → 사용자 요청으로 설치 확인 없이 공개. https://github.com/nyabi-gh/Tailgate/releases/tag/v0.1.3 (Latest)
- **v0.1.2**(2026-11-16): 댓글 탭, 게시물 설명, DText 일부, e621 게시물 링크. `82147b9`에서 CI 43801679176 통과 → 주석 태그 `v0.1.2` → 배포 워크플로 43802080283(작업 6개 통과) → 초안 → 사용자 요청으로 설치 확인 없이 공개. 댓글 기능은 실제 e621 응답으로 확인하지 않은 채 나갔다("남은 일" 첫 항목). https://github.com/nyabi-gh/Tailgate/releases/tag/v0.1.2 (Latest)
- **v0.1.1**(2026-11-04): "0.1.1 전에 고친 것"과 첫 v0.1.0 설치자 다시 설치 안내(태그 메시지 첫 문단). `13b0e41`에서 CI 41784159108 통과 → 주석 태그 `v0.1.1` → 배포 워크플로 41784621622(작업 6개 통과) → 초안 → 사용자 요청으로 설치 확인 없이 공개. https://github.com/nyabi-gh/Tailgate/releases/tag/v0.1.1
- **첫 배포 v0.1.0**(2026-10-25): 주석 태그 `v0.1.0` → 배포 워크플로 실행 40202252434(작업 6개 통과) → 초안 → 사용자 요청으로 설치 확인 없이 공개. 이 릴리스는 저장소와 함께 지워졌다.
- **저장소 다시 만들기**(2026-11-02): 같은 이름의 공개 저장소를 만들고 `main`을 푸시했다. 이슈·Release·환경·시크릿은 되살릴 수 없었다. `release` 환경(`v*` 태그만)을 다시 만들었고, 첫 서명 키(`8DFE5606731E91CB`)는 암호를 잃어 새 키 `0FB5674FAAE141FD`를 만들어 시크릿 두 개로 등록하고 `tauri.conf.json`의 `pubkey`를 바꿨다(`9851b23`). 옛 키를 믿는 첫 v0.1.0 설치본은 앱 안 업데이트를 받을 수 없다. 주석 태그 `v0.1.0`을 같은 노트로 `9851b23`에 다시 찍어 배포 워크플로 41406918483(작업 6개 통과) → 초안 → 사용자 요청으로 설치 확인 없이 공개. https://github.com/nyabi-gh/Tailgate/releases/tag/v0.1.0 (Latest). 파일은 `.dmg`, `.app.tar.gz`(+`.sig`), `x64-setup.exe`(+`.sig`), `latest.json`.

## 구현 현황

| 영역 | 파일 | 상태 |
|---|---|---|
| 창·UI 껍데기 | `lib.rs`, `App.svelte`, `components/` | 반투명 사이드바, 떠 있는 본문 패널(반경 14px), 검색창(⌘K / Ctrl K, `/`), 영어·한국어, 화면 아래 알림. 앱 아이콘(`src-tauri/icons/source.svg`가 원본). 사이드바의 모든 화면이 동작함(12-3). 화면 확대(2026-10-25, `Root.svelte`, `layout.ts`의 `PAGE_ZOOM`): 4K 같은 큰 화면용으로 페이지 전체를 80~200% 8단계, ⌘/Ctrl +·−·0(키 위치로 받아 한글 입력에서도, 뷰어·18세 확인 화면에서도), 웹뷰 확대(`core:webview:allow-set-webview-zoom`), `settings.json`의 `browse.pageZoom`에 저장해 첫 화면 전에 적용. 같은 날 본문 상단 바 위 여백을 4px → 10px(`pt-2.5`, 검색창이 패널 위에 붙어 보여서) |
| 단일 실행 | `lib.rs` | `tauri-plugin-single-instance`. 두 번째 실행은 터널을 열기 전에 끝나고 떠 있는 창을 앞으로(report.md 6.6절) |
| 18세 확인·언어 | `Root.svelte`, `AgeCheck.svelte`, `settings.svelte.ts`, `settings.rs`, `main.ts` | 일반 칸을 읽은 뒤 화면을 그림. 확인 전에는 앱 화면 대신 확인 화면(18세 이상입니다 / 종료), 언어는 시스템·English·한국어. 손상된 설정 파일은 일반 칸 저장이 덮어쓰지 않음 |
| 연결 표시 | `Sidebar.svelte`, `ConnectionStatus.svelte`, `connection.svelte.ts` | 직접 / 연결 중 / `VPN · 서버` / 실패(원인은 마우스를 올리면). 설정 화면과 같은 표시 |
| 설정 화면 | `Settings.svelte`, `MullvadSignInSheet.svelte`, `settings.rs` | 일반 칸(언어), 보기 칸(화면 확대와 단축키 안내, 썸네일 크기, 최근 검색어 수·지우기), 다운로드 칸(폴더 열기·선택, 파일 이름 규칙과 예시·오류), 저장 공간 칸(이미지 캐시 사용량·비우기, 최대 크기), 계정 칸(e621 로그인·로그아웃), 연결 칸(상태·다시 연결, 방식 분할 버튼, WireGuard 파일·서버, Mullvad 기기·만료·위치, 로그인 시트). WireGuard 방식일 때 같은 파일을 다른 앱에서 동시에 쓰지 말라는 안내. 설정은 `~/Library/Application Support/pro.tb.nyabi.Tailgate/settings.json`. 칸 순서는 일반 / 계정 / 연결 / 보기 / 다운로드 / 저장 공간 |
| 키체인 | `secrets.rs` | 완료 |
| `.conf` 가져오기 | `tunnel/config.rs`, `network.rs`, `commands.rs` | Rust가 파일 대화상자를 열고 읽어 키체인 `wireguard-config`에 저장 |
| Mullvad | `tunnel/mullvad.rs`, `relays.rs`, `network.rs` | 토큰, 기기 등록·삭제, 만료일, 서버 목록(ETag, `~/Library/Caches/pro.tb.nyabi.Tailgate/relays.json`, 약 90KB), 도시별 위치 목록, 도시 안에서 무작위 서버(핸드셰이크에 답하지 않은 서버는 실행 중 빼고 바로 다른 서버로 한 번 더). 로그인·로그아웃 |
| 터널 | `tunnel/` | gotatun + smoltcp + SOCKS5. 핸드셰이크가 끝나야 시작 성공, 무응답 연결은 45초에 끊음. 패킷 로그(`RUST_LOG=tunnel_packets=trace,smoltcp=trace`, 기본 꺼짐) |
| 킬 스위치·재연결 | `network.rs`, `tunnel/socks.rs`, `tunnel/mod.rs` | report.md 6.3절 1~6. `Network::run`이 연결을 맡고, 라우트가 바뀌면 옛 연결을 끊고, 터널 건강 검사(120초 넘으면 핸드셰이크, 20초 제한), 일시적 실패는 1~60초 간격으로 다시 시도 |
| 실패 코드 | `network.rs` → `connection.svelte.ts` → i18n | report.md 6.4절의 11가지와 설정 변경 오류 |
| 타임아웃 | `network.rs`, `tunnel/` | report.md 6.5절 |
| `media://` | `media/`, `media.ts`, `storage.ts` | 이미지는 통째로, 동영상은 1MB 블록 캐시(`media/blocks.rs`, 메모리 256MB, 다음 블록 미리 받기)로 응답. report.md 7.2절. 이미지는 디스크 캐시(`media/disk.rs`, 기본 1GB, 오래 쓰지 않은 것부터 지움)에서 먼저 찾고, 없으면 받아서 남김. report.md 7.3절 |
| 라이선스 | `LICENSE`, `scripts/notices.mjs`, `src-tauri/about.toml`, `src-tauri/resources/THIRD-PARTY-NOTICES.html` | MIT. 배포물 고지는 `npm run notices`로 만들어 커밋하고 번들 리소스로 넣음(Tailgate·Wanted Sans·웹 패키지 7개·크레이트 355개, report.md 10절). CI(macOS)가 최신인지 확인. 앱에서 여는 버튼은 11-3 |
| API 계층 | `api/`, `examples/api_probe.rs` | posts 검색(`PostSearch`, 100개씩, `b<id>` 또는 페이지 번호, 중복 제거), 단일 게시물, `users/me`, 자동완성. 요청 시작 간격 1초, UA, Basic 인증(자격 증명 설정 자리만, 저장은 4번), 429·503 재시도, 오류 코드. 8번에서 POST·DELETE(폼 본문), 즐겨찾기·투표, 내 즐겨찾기 목록 추가. 2026-11-23 게시물 응답을 e621의 새 형식(맨 배열, `files`·`stats`)으로 읽고, 게시물을 받는 요청(검색·단일·즐겨찾기·인기·id 목록)은 모두 `mode=extended`를 붙여 카테고리별 태그를 받음(`endpoints.rs`의 `post_list`). 샘플 유무는 `has_sample`로 판단 |
| 계정 | `account.rs`, `account.svelte.ts`, `SignInSheet.svelte` | 로그인 시트(사이드바), e621 확인 뒤 키체인 `e621-account`에 저장, 로그아웃, 시작 시 복원하고 연결이 열리면 `/users/me`로 확인, 401이면 저장된 키를 지우고 "다시 로그인". UA는 API와 `media://` 모두 로그인한 이름. API 키 발급 페이지는 `tauri-plugin-opener`로 연다(권한은 7번에서 http/https 전체, 8번에서 파일 위치 열기 추가). 로그아웃은 실제 앱에서 안 해 봄 |
| 검색 | `search.rs`, `search.svelte.ts`, `layout.ts`, `tags.ts`, `TagInput`, `SortMenu`, `Grid`, `Thumb` | 앱을 켜면 태그 없는 검색(최신 게시물)으로 시작, 태그를 모두 지우고 검색해도 같음(2026-10-21, 빈 검색 화면 대신), 태그 칩(카테고리 색: 자동완성과 첫 결과에서 앎, 메타태그는 meta 색, 제외는 취소선), 자동완성(3글자, 300ms, 접두어 캐시), 정렬 메뉴(`order:` 바꿈), 3:4 같은 크기 칸 격자(틈 3px, 그림은 칸을 채우게 자름. 2026-10-21 justified에서 바꿈), 가상 스크롤(±1화면), 남은 1.5화면에서 다음 페이지, ⌘/Ctrl+휠·슬라이더로 칸 폭 100~360(기본 180, 240 이상이면 `sample`(화면 확대를 곱한 폭으로, 2026-10-25 `isLargeCell`), 멈춘 뒤 0.5초에 `settings.json`에 저장해 다음 실행에도 유지), 최근 검색어(태그 있는 검색만 10개, 빈 검색창에 포커스하면 목록, ↑/↓로 고르고 Enter, 아무것도 고르지 않은 Enter는 지금처럼 최신 게시물), 로딩·빈 결과·오류·다시 시도, 계정이 바뀌면 다시 검색, 썸네일을 누르면 뷰어 |
| 인기 | `endpoints.rs`(`Popular`, `Scale`), `search.rs`, `popular.ts`, `PopularBar.svelte`, `search.svelte.ts`, `App.svelte` | `popular.json`에 날짜·기간·컴퓨터 시간대를 보내 한 페이지(12-1). [일 \| 주 \| 월], [‹ 기간 ›], [오늘], 미래 기간 막기. 화면을 떠나도 기간과 스크롤 유지, 블랙리스트 적용 |
| 풀 | `models.rs`(`Pool`), `endpoints.rs`(`PoolQuery`, id 목록 출처, `posts_by_id`), `search.rs`(`pool_page`, `start_pool`), `pools.svelte.ts`, `PoolsBar.svelte`, `PoolList.svelte`, `App.svelte`, `Viewer.svelte`, `InfoPanel.svelte` | 목록(이름 검색·종류·정렬, 75개씩 무한 스크롤, 첫 게시물 표지는 페이지마다 `id:` 한 번, 블랙리스트에 걸린 표지는 빈 자리)과 상세(풀 순서 격자, [처음부터 읽기], [e621에서 보기], [‹ 풀]로 돌아가면 목록 자리 유지). 뷰어에 "3 / 51", 정보 패널의 풀 이름 링크로 그 풀을 엶(12-2). 풀을 여는 요청이 실패하면 격자에 오류와 [다시 시도] |
| 세트 | `models.rs`(`PostSet`), `endpoints.rs`(`SetQuery`, `my_set_ids`, `change_set`), `search.rs`(`set_page`, `my_sets`, `set_choices`, `start_set`), `lists.svelte.ts`, `sets.svelte.ts`, `CollectionList.svelte`(풀과 공용), `SetsBar.svelte`, `SetList.svelte`, `SetMenu.svelte`, `InfoPanel.svelte`, `Viewer.svelte`, `App.svelte` | [내 세트 \| 찾기]. 내 세트는 `for_select`의 id로 만든 것 먼저·관리하는 것은 "관리" 표시, 비공개 표시, 로그아웃이면 로그인 안내. 찾기는 이름·정렬·무한 스크롤. 상세는 세트 순서 격자와 [e621에서 보기]. 뷰어 정보 패널의 [세트]·S 키로 내가 고칠 수 있는 세트(내 것과 내가 관리하는 공개 세트)에 넣기·빼기, 누르면 바로 반영하고 실패하면 되돌림. 바꾼 뒤와 계정이 바뀐 뒤 내 세트를 다시 받음(12-3) |
| 블랙리스트 | `blacklist.rs`, `search.rs`, `search.svelte.ts`, `Grid`, `Thumb` | e621ng 규칙 그대로(research.md 2절). 블랙리스트는 자격 증명마다 `/users/me`로 받고(익명이면 사이트 기본 목록), 받기 전에는 게시물을 보내지 않음. 창이 포커스를 받을 때 마지막 확인에서 5분이 지났으면 다시 받고, 바뀌었으면 열린 검색이 이미 받은 게시물도 다시 판정해 `blacklist-changed`로 알림(`blacklistMarks.ts`가 세대 번호로 페이지 응답과의 도착 순서를 가림). 전부 걸린 페이지는 한 번에 최대 5페이지까지 이어 받음. 그리드 오른쪽 아래 "N개 숨김"으로 그 검색 동안 보이기, 보인 것엔 눈 가림 표시 |
| 뷰어 | `Viewer`, `MediaStage`, `InfoPanel`, `viewer.svelte.ts`, `zoom.ts`, `media.ts` | 썸네일에서 커지며 열리고 그 자리로 닫힘(View Transitions), 이미지 샘플 → 확대하거나 요청하면 원본, GIF는 원본, 동영상 720p 우선·반복·음소거 시작, 휠·핀치 확대·끌기·더블클릭 맞춤/1:1, 이전·다음(끝 5개 전에 다음 페이지), 정보 패널(점수·즐겨찾기·등급·파일·업로더·출처·카테고리별 태그), 태그를 누르면 뷰어를 닫고 그 태그 하나로 새 검색(2026-10-23, 최근 검색어에도 남음), ←/→·Esc·I·0 |
| 댓글·설명·e621 링크 | `models.rs`(`Comment`, `CommentPage`), `endpoints.rs`(`comments`), `commands.rs`, `dtext.ts`, `comments.svelte.ts`, `viewer.svelte.ts`, `Viewer.svelte`, `Comments.svelte`, `Description.svelte`, `DText.svelte`, `DTextInline.svelte`, `DTextSpoiler.svelte`, `InfoPanel.svelte` | 2026-11-16. 뷰어 패널 위에 [정보 \| 댓글 N] 전환(C 키, 실행 동안 기억). 댓글은 탭을 열고 게시물이 0.3초 머문 뒤에 받음(`comments.json`, 오래된 순 100개씩, [댓글 더 보기]), 고정 댓글 먼저, 숨김 댓글은 뺌, `commentCount`가 0이면 요청하지 않음. DText는 일부만 트리로 읽어 그림(HTML로 넣지 않음): 굵게·기울임·밑줄·취소선·위/아래 첨자, 인용, 스포일러(눌러야 보임), 접는 글, 코드, 제목, 목록, 링크(`"글":주소`, 맨 주소, `post #1` 류, `[[위키]]`는 기본 브라우저), `{{태그}}`는 앱 안 검색. 그 밖의 태그는 글자 그대로. 정보 탭에 게시물 설명(길면 접고 [더 보기]), `#id` 옆에 e621 게시물 페이지를 여는 버튼. 2026-12-04 그 앞에 게시물 주소(`https://e621.net/posts/{id}`)를 복사하는 버튼과 뷰어 단축키 ⌘C / Ctrl C(`actions.svelte.ts`의 `copyPostLink`, 웹뷰 `navigator.clipboard`, 결과는 알림). 글자를 선택해 두었거나 입력 칸에 있으면 ⌘C는 원래 복사 |
| 즐겨찾기·투표·다운로드 | `api/`, `search.rs`, `download.rs`, `download/name.rs`, `downloadSettings.ts`, `actions.svelte.ts`, `search.svelte.ts`, `InfoPanel`, `Toasts`, `App` | 뷰어 패널의 ♥·▲·▼·↓와 F·↑·↓·D(누르면 바로 반영, e621 응답으로 맞추고 실패하면 되돌림), 로그인 안 했으면 로그인 시트, 다운로드는 설정의 폴더(기본 `~/Downloads/Tailgate`)에 이름 규칙(기본 `{id}_{artist}`, report.md 3절)대로 `.part`를 거쳐 저장·진행률·"Finder에서 보기", 사이드바 즐겨찾기 화면(즐겨찾기한 순서, 블랙리스트 적용). 검색과 즐겨찾기는 화면마다 따로 열려 결과와 스크롤을 기억 |
| 버전·CI | `src-tauri/Cargo.toml`, `.github/workflows/ci.yml` | 버전은 `Cargo.toml` 한곳(`tauri.conf.json`·`package.json`에서 뺌). main 푸시·PR마다 macOS·Windows에서 검사 6개, Rust 1.98.1 고정, 액션은 SHA 고정(11-1). 2026-10-22 첫 실행에서 두 플랫폼 모두 통과 |
| 업데이터·정보 칸 | `update.rs`, `commands.rs`, `settings.rs`, `updates.svelte.ts`, `UpdateSheet.svelte`, `Settings.svelte` | `tauri-plugin-updater`(시스템 프록시 끔)를 Rust 명령으로만 씀. 확인·받기는 앱 SOCKS를 거침. 연결이 처음 열리면 실행마다 한 번 자동 확인(설정 `updates.checkAutomatically`, 기본 켬), 새 버전이면 시트(버전·릴리스 노트·진행률·[다시 시작]). 설정 맨 아래 정보 칸: 버전·[업데이트 확인]·자동 확인·오픈 소스 라이선스(번들 리소스를 기본 브라우저로)·소스 코드 링크. `pubkey`는 사용자가 만든 키(ID `0FB5674FAAE141FD`, 개인 키 `~/.tauri/tailgate.key`, 암호 있음, 사용자가 백업). `requireSignedVersion`을 켜 서명에 담긴 버전이 `latest.json`의 버전과 같아야 설치함(버전 없는 서명은 거절). 플러그인의 `zip` 기능은 뺌(Windows `.zip`·Linux AppImage용이고 이 앱은 `-setup.exe`를 그대로 씀) |
| 배포 워크플로 | `.github/workflows/release.yml`, `ci.yml` | 주석 태그 `v*` → 검사(`ci.yml` 재사용) → macOS 빌드(ad-hoc 서명, 공증 안 함)·서명 검사, Windows NSIS 빌드 → 두 플랫폼의 `latest.json`, Release 초안. 버전에 `-`가 있으면(`0.2.0-beta.1`) 사전 릴리스로 만들어 `releases/latest`(업데이트 주소)가 되지 않음. 설치 안내는 `README.md`(`xattr`, SmartScreen, 첫 v0.1.0 설치자 다시 설치). v0.1.0 배포에 두 번 씀(위 "첫 배포", "저장소 다시 만들기") |

## 재검토에서 고친 것 (2026-10-19)

| # | 문제 | 고친 방법 | 확인 |
|---|---|---|---|
| 1 | 키체인 읽기 오류를 "기기 없음"으로 취급해 직접 연결로 시작함(킬 스위치가 열림) | 막힌 채 시작, 키체인은 블로킹 스레드에서 한 번 읽고 "없음"이 확인될 때만 직접 연결 | 고치기 전 재현 테스트: 키체인 오류 뒤 상태 `Direct`, 요청이 서버에 닿음. 고친 뒤 `network.rs` 테스트 4개 |
| 2 | 핸드셰이크 전에 `tunnel`을 알림 | `force_handshake`가 10초 안에 끝나야 시작 성공, 아니면 `handshake` 실패 | 실제 앱: 핸드셰이크 뒤 `tunnel up via jp-tyo-wg-001`, 사이드바 `VPN · jp-tyo-wg-001` |
| 3 | 터널이 끊기면 요청이 끝나지 않음 | smoltcp keep-alive 15초 + 무응답 45초 timeout, reqwest 연결·읽기 30초, Mullvad 요청 30초 | 임시 점검 프로그램(상대 stack을 붙였다 끊음): 고치기 전 75초 넘게 대기, 고친 뒤 45.0초에 끝남 |
| 4 | 본문 패널 왼쪽 모서리가 4px | 반경 토큰을 `sm`/`md`/`lg`로, 기본 반경 단계 제거 | WKWebView 계산값 14/14/14/14px, 실제 앱 캡처 |
| 5 | 사이드바 연결 표시가 "Direct connection" 고정 | 연결 상태를 읽어 표시 | 실제 앱 캡처 |
| 6 | smoltcp 난수 시드 0 | OS 난수로 채움 | 테스트: 시드 0이면 두 스택의 첫 SYN 순서 번호가 같음(-34801502), 고친 뒤 다름 |
| 7 | `wg.rs`, `socks.rs` 주석이 사실과 다름 | 수정, `set_route`에 적용 범위 명시 | |
| 8 | 연결 상태 첫 값 경합 | 이벤트가 먼저 왔으면 명령 응답을 버림 | 타입 검사만(경합 재현은 못 함) |
| 9 | 실패 사유를 영어 문장으로 화면에 보냄 | 실패 코드 + 언어별 문구 | |
| 10 | `cap_range` 덧셈 넘침 | 포화 덧셈 | 테스트: 고치기 전 패닉, 고친 뒤 통과 |
| 11 | ⌘K가 macOS에서 Ctrl K도 가로채고, Caps Lock·한글 입력에서 안 먹을 수 있음 | 플랫폼별 수식키, 물리 키(`KeyK`)로 판별 | 타입 검사만. 키 입력 자동화 권한이 없어 실제 입력은 못 해 봄 |
| 12 | 빌드 경고, clippy 경고 2건, rustfmt 미적용, 안 쓰는 `ipnetwork`, `tunnel_probe`의 UA 중복, `index.html`의 남은 `no-referrer` | 정리 | 경고 0 |
| 13 | `LICENSE` 없음 | MIT 추가 | |

## 0.1.1 전에 고친 것 (2026-11-04)

2026-11-04 종합 검토(H·M 번호는 그 보고서의 것)에서 0.1.1 전에 고치기로 한 항목.

| # | 문제 | 고친 방법 | 확인 |
|---|---|---|---|
| H1 | 뷰어 위 로그인 시트에 입력한 글자가 뷰어 단축키로 실행됨(`d` = 다운로드), 열린 시트 뒤에서 ⌘K·`/`가 화면을 바꿈 | `shortcuts.ts`의 처리기 하나가 계층 순서로 나눔: 화면 확대(어디서나) → 열린 모달 `<dialog>`가 있으면 멈춤 → 뷰어(입력 요소 대상은 무시) → 앱 | `npm run check`·`build`. 실제 앱에서는 사용자가 보지 않음 |
| M11 | 뷰어 F·↑·↓를 누르고 있으면 키 반복으로 계속 토글되고 요청이 쌓임 | 반복 키는 ←/→만 실행 | 위와 같음 |
| M7 | 뷰어에서 로그인하면 검색이 다시 시작되어 뷰어가 빈 채 남음 | 뷰어가 보고 있는 목록의 재시작은 뷰어가 닫힌 뒤로 미룸(`App.svelte`의 `restart`). 그동안 뷰어의 ♥·투표 표시는 로그인 전 값. 로그인을 부른 동작은 이어서 하지 않음 | 위와 같음 |
| M9 | 연결이 실패해도 격자·목록이 "연결을 기다리는 중…" | `ConnectionWait.svelte`: 실패 원인과 [다시 연결]·[설정 열기] | 위와 같음 |
| M2 | 첫 실행 규칙이 키체인의 `wireguard-config`를 보지 않아 직접 연결로 시작 | Mullvad 기기 → WireGuard 설정 → 둘 다 없을 때만 직접. 둘 다 있으면 Mullvad. WireGuard 요약의 `fileName`은 없을 수 있고 설정 화면은 "저장된 설정"(report.md 6.2절) | `cargo test`(137): 첫 실행 테스트 3개 추가, 그중 2개는 옛 규칙에서 실패 확인 |
| 배포 | 업데이터 `zip` 기능(취약점 공지가 있는 zip 4.6.1, 쓰지 않음), 버전이 서명에 묶이지 않음, 사전 릴리스도 `releases/latest`가 됨 | `zip` 기능 뺌(lock은 삭제만, 고지 크레이트 355개), `requireSignedVersion` 켬, 버전에 `-`가 있으면 `--prerelease` | 플러그인 소스 대조, 공개된 두 `.sig`의 trusted comment에 `version:0.1.0`, 워크플로 YAML 파싱과 분기 셸 실행 |
| 문서 | 릴리스 절차에 `Cargo.lock` 없음, 낡은 행, 첫 v0.1.0 설치자 안내 없음 | 이 문서의 절차·36·47·48행, 123행 삭제, README에 다시 설치 안내 | |

## 검증 기록

| 날짜 | 무엇 | 방법 | 결과 |
|---|---|---|---|
| 10-19 | 앱 터널로 e621 접속 | `tunnel_probe`, 시스템 VPN 끔(e621 직접 접속은 차단됨) | Mullvad 출구 확인, e621 API 200 (364ms) |
| 10-19 | 터널 처리량 | Cloudflare 10MB | 터널 5.2 MB/s, 직접 9.4 MB/s(경로가 달라 같은 조건 아님) |
| 10-19 | `media://` 이미지 | 실제 앱 | 정상 표시 |
| 10-19 | `media://` 동영상 | 실제 앱, 디버그 로그 | 재생 안 됨. 작은 Range 수백 번(research.md 7절) |
| 10-19 | 코드·문서 재검토 | 의존성 소스 대조, WKWebView 계산값·언어 실측 | 위 표. 확인한 동작은 research.md 8절 |
| 10-19 | 재검토 수정 후 | `cargo test`(14), `cargo clippy --all-targets`, `cargo fmt --check`, `npm run check`, `npm run build`, 실제 앱 실행·캡처 | 모두 통과, 경고 0. 앱은 한국어로 뜨고 터널 연결 후 사이드바에 서버 표시 |
| 10-19 | 핸드셰이크 포함 터널 시작 | `tunnel_probe` 37회(릴리스 34, 디버그 3) | 31~38ms가 35회, 99ms 1회, 5.3초 1회(원인 미확인). research.md 7절 |
| 10-19 | static1 처리량, 720p 샘플 | 같은 파일을 직접·터널로 번갈아, Range 크기별 | 직접 0.9~1.75, 터널 0.63~1.08 MB/s. 720p 비트레이트 0.11~0.14 MB/s. 블록 1MB로 결정(report.md 7.2절) |
| 10-19 | 터널 직후 첫 요청 | 위 37회 | 2회 SOCKS `TtlExpired`(DNS 또는 연결 시간 초과). 원인 미확인 |
| 10-19 | 블록 캐시 | `cargo test`(21, 가짜 static1 서버로 작은 Range·미리 받기·마지막 블록·범위 밖·Range 없음), 실제 앱(빈 캐시, 터널) | WKWebView의 8~24바이트 Range 수백 개가 블록 하나당 상위 요청 한 번으로 처리됨. 재생 시작 720p 샘플(1.6MB) 2.6초, 3분 MP4(21.9MB) 3.05초. 100초·30초 탐색 후 재생 확인, 사용자도 재생 확인. 탐색 시간은 창이 가려져 두 영상이 함께 멈춘 구간이 섞여 정확히 못 잼(블록 하나 받기 약 2초) |
| 10-19 | API 계층 | `cargo test`(39): Pawru 픽스처 디코딩(이미지·GIF·WebM·삭제·익명 me·자동완성), 가짜 서버로 UA·Authorization·재시도·오류 코드·페이지 넘김, 멈춘 시계로 시작 간격 | 통과 |
| 10-19 | API 실호출 | `api_probe`, 터널(`jp-tyo-wg-001`) | 익명 me, `wolf` 2페이지(커서 이어짐), `order:score`, `type:webm`의 720p·MP4, `status:deleted` 100개 모두 파일 URL 없음, 단일 게시물, 자동완성 모두 디코딩됨. 3일 전 픽스처와 구조 같음 |
| 10-19 | 계정 | `cargo test`(48): mock 키체인 + 가짜 e621로 로그인(이름 표기·저장·UA·Authorization), 401, 저장 실패, 로그아웃, 시작 시 복원·확인, 연결 전 대기, 사용 중 401, 저장값 손상, 키체인 오류. 실제 앱: 사용자가 직접 로그인 | 사이드바에 `Nyabi`, 키체인 항목 생성. 재시작하면 터널 연결 0.4초 뒤 `signed in to e621 as Nyabi (1138150)`. 로그아웃은 실제 앱에서 안 해 봄(테스트만) |
| 10-21 | 검색 | `cargo test`(52: 검색 명령 상태, 결과로 태그 카테고리 찾기), `npm test`(배치 7), 실제 앱(임시 코드로 `wolf` 검색 → 스크롤 → 크기 320, 터널) | 그리드·칩 색·정렬 메뉴·슬라이더 표시, 스크롤로 두 번째 페이지 받음(미리보기 요청 172건), 크기 320에서 `sample` 요청 33건 |
| 10-21 | 3:4 격자로 바꾼 뒤 | `npm test`(격자 9), 실제 앱(임시 코드로 `wolf` 검색 → 스크롤 → 칸 폭 260) | 기본 크기에서 한 줄 6칸, 260에서 4칸으로 바뀌고 보던 위치 유지, 칸 크기 모두 같음, 동영상 배지 표시 |
| 10-21 | 블랙리스트 | `cargo test`(67: 규칙별 11, 검색 연동 5), 실제 앱(로그인 계정, 임시 코드로 `wolf` 검색 → 보이기) | 첫 페이지에서 1개 숨김, 버튼 "1개 숨김" ↔ "다시 숨기기", 보이면 눈 가림 표시 |
| 10-21 | 뷰어 | `npm test`(16: 줌 7), 실제 앱(임시 코드로 열기·닫기, 사용자가 GIF와 이미지 확대 직접 확인) | View Transitions 지원(`VT: yes`), 동영상 게시물 재생과 정보 패널 표시, GIF 재생, 이미지 확대 |
| 10-21 | 즐겨찾기·투표·다운로드 | `cargo test`(75: 쓰기 요청의 메서드·경로·본문, 즐겨찾기 페이지 넘김, 화면별 검색, 다운로드 이름 규칙·`.part`·이미 있는 파일·실패 정리·static1 밖 거부), `npm run check`·`build`, 실제 앱(사용자가 직접) | 통과. 사용자 확인: 즐겨찾기 추가·해제, 투표·취소, 다운로드, 즐겨찾기 화면, 화면 전환. 앱 로그에 경고·오류 없음(`/favorites.json` 디코딩 포함) |

| 10-21 | 연결 설정 | `cargo test`(99: SOCKS 라우트 전환 2 — 고치기 전 동작에서 실패 확인, 설정 파일 4, 서버 목록 캐시 5, 연결 13: 첫 실행·설정 손상·키체인 오류·로그인 필요·WireGuard 없음/손상·방식 변경·재시도 간격·가져오기·Mullvad 로그인·로그인 실패·로그아웃·기기 삭제 실패), `cargo clippy`·`fmt`, `npm run check`·`build`·`test`, 실제 앱(첫 실행, 캐시 없음) | 통과. 앱: 설정 파일 없이 저장된 기기로 `jp-tyo-wg-201` 터널(무작위 선택), 서버 목록 저장(90KB), e621 로그인 확인. 임시 코드로 설정 화면을 열어 캡처: 상태·방식·기기 `divine condor`·만료일·위치 "일본 · Tokyo" 표시. Mullvad API에 304·오류 코드 직접 확인(research.md 6절) |

| 10-21 | 터널 직후 `TtlExpired` 원인 | 임시 반복 프로그램(smoltcp 로그·패킷 로그), 디버그 빌드, 도쿄 서버 | 터널 하나로는 300회·간격 없는 40회에서 첫 요청 실패 0건. 같은 키 터널 둘이면 먼저 연결한 쪽 DNS가 10/10회 10.00초 시간 초과, 그 사이 들어온 패킷 0개. `jp-tyo-wg-002`는 핸드셰이크 80/80회 무응답(포트 53·4500도). research.md 7절 |
| 10-21 | 단일 실행·서버 빼기 | `cargo test`(101: 답하지 않은 서버 빼기, 모두 빠지면 전부 다시 후보), `cargo clippy`·`fmt`, `npm run check`·`build`·`test`, 앱의 `Network`로 다시 연결 15회(임시 예제), 실제 개발 앱 | 통과. 첫 시도가 wg-002에 걸리자 실패 표시 없이 목록을 새로 받아 wg-202로 연결(14.9초), 이후 14회 wg-002를 고르지 않음. 앱이 떠 있을 때 다시 실행하면 0초 만에 종료 코드 0, 터널은 하나. SIGTERM 뒤 남은 소켓이 있어도 정상 시작. 다른 앱이 앞에 있을 때 터미널에서 다시 실행하면 창이 앞으로 오지 않음(research.md 8절) |
| 10-21 | 10-1 일반 칸·18세 확인 | `cargo test`(103: 일반 칸 저장·다시 읽기와 연결 유지, 손상 파일을 덮어쓰지 않음, 일반 칸 없는 옛 파일), `cargo clippy`·`fmt`, `npm run check`·`build`·`test`, 실제 개발 앱(설정 파일 없음, 임시 코드로 확인·언어 변경) | 통과. 첫 실행에 한국어 확인 화면, 확인 뒤 본 화면, 영어로 바꾸면 바로 반영되고 `settings.json`에 `language: "en"`, `adult: true`(연결은 `null` 그대로). 다시 불러오면 확인 화면 없이 영어로 시작, 설정 화면 맨 위 일반 칸 표시. 확인 뒤 만든 `settings.json`은 지움 |
| 10-21 | 10-2 칸 폭·최근 검색어·블랙리스트 다시 받기 | `cargo test`(107: 보기 칸 저장과 다른 칸 유지·손상 파일, 5분 전에는 요청 없음, 바뀐 블랙리스트로 받은 게시물과 다음 페이지 판정, 같으면 알림 없음, 첫 페이지 전에는 요청 없음), `npm test`(22: 칸 폭 범위, 블랙리스트 표시 순서 경합 5), `cargo clippy`·`fmt`, `npm run check`·`build`, 실제 개발 앱(임시 코드로 검색 두 번·칸 폭 260·검색창 포커스, 다시 켜서 설정 화면) | 통과. 빈 검색창 아래에 최근 검색어 "fox rating:s", "wolf"(최신순), 슬라이더 260, `settings.json`의 `browse`에 저장. 다시 켜면 설정 화면의 썸네일 크기 260, 최근 검색어 "2개". 확인 뒤 `settings.json`은 지움 |
| 10-21 | 10-3 다운로드 폴더·파일 이름 규칙 | `cargo test`(114: 규칙 5 — 토큰 채우기, 값 없는 토큰과 구분자 빼기, 금지 문자, 길이 제한, 잘못된 규칙 거절 — 저장된 폴더·규칙으로 저장, 반복될 수 있는 규칙은 저장 안 함, 다운로드 칸 저장), `cargo clippy`·`fmt`, `npm run check`·`build`·`test`, 실제 개발 앱(임시 코드로 규칙을 `{copyright}-{rating}-{id}`로 바꾸고 `rating:s` 첫 게시물 다운로드, 터널) | 통과. 설정 화면에 폴더 `/Users/nyabi/Downloads/Tailgate`, 규칙, "예: original-s-4512873.png", 안내 표시. `s-6796924.png`(997KB)로 저장(작품 태그가 비어 `{copyright}-`가 빠진 것으로 보임, 태그 대조는 안 함), 알림 표시. 받은 파일과 `settings.json`은 확인 뒤 지움 |
| 10-21 | 10-4 이미지 디스크 캐시 | 측정(실행 중 다시 요청), `cargo test`(120: 다음 실행에도 남음, 오래 쓰지 않은 것부터 지움, 한도를 낮추면 바로 줄임, 비우기, 반쯤 쓴 파일 정리, `media`가 이미지는 남기고 동영상은 남기지 않음), `npm test`(24: 크기 표시), `cargo clippy`·`fmt`, `npm run check`·`build`, 실제 개발 앱 두 번 실행(터널) | 실행 중 다시 요청 0건(research.md 7절). 첫 실행 42개 저장(1.2MB), 다시 켜면 42건 중 41건 디스크 응답, 임시 코드로 비우기 → `media/` 삭제·`relays.json` 유지. 설정 화면 칸 순서 확인. 저장 공간 칸 캡처는 사용자 요청으로 중단. 확인 뒤 캐시와 `settings.json`은 지움 |
| 10-22 | 전체 검사(10번 끝) | HEAD와 10-4 중간 커밋 a130dd3·9ee5f3b를 각각 임시 worktree에서 `cargo test`·`clippy --all-targets`·`fmt --check`, `npm test`·`check`·`build` | 모두 통과, 경고 0(Rust 120, vitest 24 / 중간 커밋은 22) |
| 10-22 | 11-1 버전 한곳·CI | CI 단계를 로컬에서 같은 옵션으로(`npm ci`, `clippy --locked -- -D warnings`, `test --locked`), `tauri build --bundles app` | 통과. `Info.plist`의 `CFBundleShortVersionString`·`CFBundleVersion`이 `Cargo.toml`의 0.1.0. `npm ci` 직후 첫 `vite build`만 4분 9초(바로 다시 하면 1.2초, 원인 미확인) |
| 10-22 | 11-2 라이선스 고지 | `npm run notices` 두 번(같은 결과인지), 자리표시 본문 검색, 브라우저로 보기, 검사 6개, `tauri build --bundles app` | 통과. 378KB, 같은 결과. 처음에는 37개 크레이트가 `<year> <copyright holders>` 표준 본문으로 나옴: cargo-about이 `ignore`의 파일 유형 glob으로만 찾아 `LICENSE_MIT`·`license-mit`를 놓침. 스크립트가 크레이트 폴더에서 찾아 넣은 뒤 남은 것은 파일이 아예 없는 15개(objc2·webview2-com 계열, block2, dispatch2, alloc-stdlib)와 MPL 3개(gotatun·option-ext·selectors)로, 설명을 붙임. `.app`의 `Contents/Resources/THIRD-PARTY-NOTICES.html`이 원본과 같음 |
| 10-22 | 11-3 업데이터·정보 칸 | `cargo test`(121: 업데이트 실패 코드 구분, 업데이트 설정 칸 저장·기본값), 검사 6개, 고지 다시 만듦(크레이트 356). 실제 업데이트: scratchpad의 테스트 키로 서명한 릴리스 0.1.0·0.1.1 빌드(주소·키·버전은 `--config`로만 덮어씀), 로컬 서버의 `latest.json`, 임시 설정(직접 연결) | 통과. 0.1.0이 연결 직후 `socks5h://127.0.0.1:…`로 `latest.json`을 받아 0.1.1을 찾음, 사용자가 시트에서 [업데이트]→[다시 시작], `.app`이 0.1.1로 바뀌고 다시 켜진 앱이 정보 칸에 0.1.1·최신 버전 표시(사용자 확인). 단일 실행 플러그인이 다시 시작을 막지 않음. 확인 뒤 임시 `settings.json` 지움 |
| 10-22 | 11-4 배포 워크플로 | 워크플로 YAML 파싱, 임시 복제본에 주석 태그를 만들어 버전 대조·노트 추출·`latest.json` 생성 명령을 그대로 실행, 경량 태그 거부 확인, 서명 없는 로컬 `tauri build --bundles app,dmg` | 통과. 노트는 제목+본문, `latest.json`의 주소는 `releases/download/v0.1.0/Tailgate_0.1.0_aarch64.app.tar.gz`. DMG 이름이 워크플로가 찾는 `Tailgate_0.1.0_aarch64.dmg`와 같음. 서명·공증·Release 생성은 인증서와 시크릿이 없어 실행하지 못함 |
| 10-22 | 공증 빼기·ad-hoc 서명 | 서명 없는 로컬 릴리스 빌드의 `codesign`, `signingIdentity: "-"` 뒤 다시 빌드, DMG를 받은 것처럼 격리 표시를 붙여 README 명령 실행 | 전: 링커 서명만(식별자 `tailgate-<해시>`, 봉인 없음), `--verify` 실패. 뒤: 식별자 `pro.tb.nyabi.Tailgate`, ad-hoc, 리소스 봉인, `--verify --deep --strict` 통과. 격리된 앱은 `spctl`이 거부, `xattr -dr` 뒤 격리 표시 0개·서명 유효. 격리를 지운 앱을 실제로 열어 보지는 않음(앞서 같은 릴리스 빌드로 업데이트 확인 때 실행) |
| 10-22 | 12-1 인기 | `cargo test`(122: 화면이 보내는 형식으로 요청 주소, 한 페이지로 끝남), `npm test`(30: 기간 계산 6 — 월요일 시작, 윤년, 연말 넘기, 미래 막기, 표시), 검사 6개, 개발 앱(사용자가 직접), 터널 실호출(`tunnel_probe --serve` + curl, 앱을 끈 뒤) | 통과. 사용자 확인: 일·주·월, 이전·오늘, 뷰어, 화면 전환 뒤 유지. 실호출: `time_zone=Asia/Seoul`이 적용됨(75개 모두 한국 시간 그날), 모르는 이름은 조용히 동부 시간(research.md 2절). `id:` 120개 한 번에 됨, 응답은 id 내림차순, 지워진 게시물은 빠짐 |
| 10-22 | 12-2 풀 | `cargo test`(128: 풀 픽스처 디코딩, id 목록을 100개씩·원래 순서로·빠진 것 건너뛰기, 빈 목록은 요청 없음, 풀 검색 파라미터, 표지와 블랙리스트, 풀 열기), 검사 6개, 개발 앱(사용자가 직접) | 통과. 사용자 확인: 목록·검색·종류·정렬·무한 스크롤, 상세 격자·처음부터 읽기·위치 표시·e621에서 보기, 돌아가기 뒤 자리 유지, 정보 패널의 풀 링크. 로그에 경고·오류 없음(업데이트 확인 404 말고). 이번 실행은 `jp-tyo-wg-002`로 연결됨(전에는 핸드셰이크에 답하지 않던 서버) |
| 10-22 | 12-3 세트 | `cargo test`(134: 세트 픽스처 디코딩, 세트 검색 파라미터(새로 만든 순은 e621 기본값), 넣기·빼기 요청, `for_select` id, 내 세트 정렬과 표지, 고칠 수 있는 세트만 고르기), 검사 6개 | 통과. 첫 실행은 키체인을 읽지 못함(`In dark wake, no UI possible`, Mac이 화면이 꺼진 절전 깨어남 상태라 허용 창을 띄울 수 없었음). 사용자가 Mac 앞에서 다시 실행: 세트 목록·상세와 넣기·빼기가 된다고 확인. 로그에 경고·오류 없음(넣기·빼기 응답이 디코딩되지 않았다면 경고가 남는다). 성공한 요청은 로그에 남지 않아 응답의 상태 코드는 보지 못함 |
| 10-22 | 첫 푸시·CI | `2f6c25f..6361ecb`(커밋 57개) 푸시, GitHub Actions `CI` 실행 39719380272 | 통과. Windows(5분 47초): 처음으로 컴파일됨(aws-lc-sys 포함), `cargo test` 134 통과, clippy·fmt·npm 검사 통과. macOS(6분 24초): 같은 검사와 고지 파일 최신 검사 통과 |
| 10-25 | 첫 배포 v0.1.0 | 로컬 Windows 빌드(임시 키, 파일 이름 확인), CI 40198954555, 배포 워크플로 40202252434, 초안 파일·`latest.json`, 공개 뒤 `releases/latest/download/latest.json`과 파일 주소 | 통과. 작업 6개 통과(Windows 9분 6초, macOS 9분 42초). 두 플랫폼의 `.sig`가 앱 공개 키와 같은 키 ID `8DFE5606731E91CB`. 공개 뒤 `latest.json`이 0.1.0과 `darwin-aarch64`·`windows-x86_64`를 주고 `.dmg`·`-setup.exe`·`.app.tar.gz`가 200. 설치본은 아직 실행해 보지 않음 |
| 11-02 | 새 키로 v0.1.0 다시 배포 | 배포 워크플로 41406918483(CI 포함), 초안의 `.sig`를 받아 키 ID 읽기, 공개 뒤 `releases/latest/download/` 주소 | 통과. 작업 6개 통과(Windows 검사 9분 23초·빌드 11분 11초, macOS 검사 10분 33초·빌드 11분 38초). 두 `.sig`가 새 키 ID `0FB5674FAAE141FD`. 공개 뒤 `latest.json`·`.dmg`·`-setup.exe`가 200, `latest.json`이 0.1.0과 `darwin-aarch64`·`windows-x86_64`를 줌. 설치본은 아직 실행해 보지 않음 |
| 10-25 | 썸네일 기준에 화면 확대 반영 | `npm test`(35: `isLargeCell` 2), `npm run check`·`build`, Windows 개발 앱(사용자가 직접) | 통과. 사용자가 확대한 화면에서 썸네일이 선명해진 것을 확인 |
| 10-25 | 화면 확대·상단 바 여백 | `npm test`(33: 확대 단계 3), `npm run check`·`build`, `cargo test settings::`(7: 보기 칸에 `pageZoom`), `cargo clippy`·`fmt`, Windows 개발 앱(사용자가 직접) | 통과. 사용자가 Windows 개발 앱에서 확대와 검색창 위치를 보고 된다고 확인 |
| 10-23 | 태그 클릭 검색 | `npm run check`·`build`·`test`(30), 개발 앱(사용자가 직접) | 통과, 경고 0. 개발 앱에서 사용자가 직접 눌러 보고 된다고 확인. 로그에 경고·오류 없음(업데이트 확인 404 말고) |
| 11-04 | v0.1.1 배포 | 초안의 `.sig` trusted comment와 키 ID, `latest.json`, 공개 뒤 `releases/latest/download/` 주소 | 통과. 두 `.sig`가 키 `0FB5674FAAE141FD`·`version:0.1.1`, `latest.json`이 0.1.1과 두 플랫폼의 `v0.1.1` 파일을 줌. 공개 뒤 `latest.json`이 0.1.1, `.dmg`·`-setup.exe`·`.app.tar.gz`가 200. 설치본과 앱 안 업데이트는 실행해 보지 않음 |
| 11-04 | 0.1.1 전 수정 | `cargo test`(137), `cargo clippy --all-targets -D warnings`, `cargo fmt --check`, `npm test`(35), `npm run check`, `npm run build`, 개발 앱 실행 | 검사 모두 통과, 경고 0. 개발 앱은 직접 연결로 시작했고 e621 연결이 끊겨(reset) 화면 동작은 확인하지 못함. 이 Mac에 Tailgate의 키체인 항목 4개가 모두 없고 `Application Support`·캐시 폴더도 이번 실행에서 새로 생김(저장된 것이 없으면 직접 연결이 규칙). 사용자가 화면 확인 없이 마무리하기로 함 |
| 11-16 | 댓글·DText·설명·e621 링크 | `cargo test`(140: 댓글 픽스처 디코딩, 요청 주소, 빈 결과 객체, 숨김 댓글 빼기와 다음 페이지 여부), `npm test`(54: DText 19), `cargo clippy --all-targets -D warnings`·`fmt --check`, `npm run check`·`build` | 통과, 경고 0. 실제 앱과 e621 실호출은 하지 않음(이 Mac에 터널 설정이 없음). 댓글 픽스처는 Pawru의 실제 응답(2026-10-16) |
| 11-23 | e621 새 게시물 형식 | 고치기 전 `api_probe`(Windows, 터널): `me` 뒤 `posts.json`에서 `Decode`. 픽스처 4개를 같은 게시물의 새 형식(`mode=extended`) 실제 응답으로 교체, `cargo test`(142: 단일 게시물 1, 샘플 없는 GIF 1 추가, 요청 주소 단언에 `mode=extended`), `cargo clippy --all-targets -D warnings`, `cargo fmt --check`, 고친 뒤 `api_probe`·`tunnel_probe`(터널) | 통과. `api_probe`: 검색 2페이지(커서 이어짐), `order:score`, WebM 720p·MP4, 삭제 100개 모두 URL 없음, 단일 게시물, 자동완성 모두 디코딩. 블랙리스트 테스트의 게시물은 그사이 점수·즐겨찾기·pending이 바뀌어, 테스트가 그 세 값을 문서 주석의 값으로 고정함. 개발 앱 화면과 인기·즐겨찾기·풀·세트는 실제로 열어 보지 않음(같은 `post_list`를 거치고, 인기 응답이 배열임은 curl로 확인) |
| 12-04 | v0.1.4 배포 | 초안의 `.sig` trusted comment와 키 ID, `latest.json`, 공개 뒤 `releases/latest/download/` 주소 | 통과. 두 `.sig`가 키 `0FB5674FAAE141FD`·`version:0.1.4`, `latest.json`이 0.1.4와 두 플랫폼의 `v0.1.4` 파일을 줌. 공개 뒤 `latest.json`이 0.1.4, `.dmg`·`-setup.exe`·`.app.tar.gz`가 200. 설치본과 앱 안 업데이트는 실행해 보지 않음 |
| 11-23 | v0.1.3 배포 | 초안의 `.sig` trusted comment와 키 ID, `latest.json`, 공개 뒤 `releases/latest/download/` 주소 | 통과. 두 `.sig`가 키 `0FB5674FAAE141FD`·`version:0.1.3`, `latest.json`이 0.1.3과 두 플랫폼의 `v0.1.3` 파일을 줌. 공개 뒤 `latest.json`이 0.1.3, `.dmg`·`-setup.exe`·`.app.tar.gz`가 응답. 설치본과 앱 안 업데이트는 실행해 보지 않음 |
| 12-04 | 게시물 링크 복사 | `npm run check`·`test`(54)·`build`, 개발 앱(macOS, 사용자가 직접) | 통과, 경고 0. 사용자 확인: 잘 됨. Windows WebView2에서는 확인하지 않음("남은 일") |
| 11-16 | v0.1.2 배포 | 초안의 `.sig` trusted comment와 키 ID, `latest.json`, 공개 뒤 `releases/latest/download/` 주소 | 통과. 두 `.sig`가 키 `0FB5674FAAE141FD`·`version:0.1.2`, `latest.json`이 0.1.2와 두 플랫폼의 `v0.1.2` 파일을 줌. 공개 뒤 `latest.json`이 0.1.2, `.dmg`·`-setup.exe`·`.app.tar.gz`가 200. 설치본과 앱 안 업데이트는 실행해 보지 않음 |
| 10-21 | 최신순 첫 화면 | `cargo test`(100: 빈 검색이 `tags=`와 `b<id>` 커서로 요청), `npm run check`·`build`·`test`, 실제 앱(Vite 다시 불러오기) | 통과. 앱이 최신 게시물 격자로 열리고 정렬 "최신순" 표시. 같은 실행에서 쉬는 터널의 건강 검사가 2분마다 핸드셰이크를 마침(로그 `tunnel health check: handshake completed`) |

## 남은 일

- **댓글·설명·e621 링크(2026-11-16, v0.1.2로 공개됨)의 확인**: 화면은 한 번도 보지 않았다(탭 전환과 C 키, 댓글 목록·날짜·점수·고정 표시, 인용·스포일러·링크, `{{태그}}` 검색, 설명 접기, `#id` 옆 버튼, 다크 모드). 댓글이 없는 게시물은 `[]`로 답한다(2026-11-23 실호출, 코드는 `{"comments":[]}`도 받는다). e621에 물어 확인할 것: `search[order]=id_asc`와 `limit=100`이 그대로 먹는지, 100개 넘는 게시물의 [댓글 더 보기], `[[위키]]` 주소(`/wiki_pages/show_or_new?title=`). 풀·세트 목록의 빈 결과도 `[]`로 확인했다(2026-11-23).
- **게시물 링크 복사(2026-12-04)의 Windows 확인**: macOS 개발 앱에서는 사용자가 확인했다. Windows에서 링크 버튼과 Ctrl C로 주소가 복사되는지, 댓글 글자를 선택한 뒤 Ctrl C가 그 글자를 복사하는지. 웹뷰 클립보드가 막히면 `tauri-plugin-clipboard-manager`로 바꿀지 정한다.
- **0.1.1 전 수정의 화면 확인**: 뷰어 위 로그인 시트에 `d`·`f`·←/→·Esc 입력, 시트 뒤 ⌘K·`/`, 뷰어에서 F 길게 누르기, 뷰어에서 로그인한 뒤 같은 게시물이 남고 닫으면 검색이 새로 고쳐지는지, 연결 실패 때 격자의 안내와 두 버튼, 첫 실행 WireGuard의 "저장된 설정" 표시. 실제 앱에서 해 보지 않았다.
- **이 Mac의 저장 상태**(2026-11-04 발견): 키체인 항목(`mullvad-account`·`mullvad-device`·`e621-account`·`wireguard-config`)과 설정·캐시 폴더가 없다. 원인은 모른다. 개발 앱으로 e621을 보려면 설정 화면에서 Mullvad 로그인(또는 `.conf` 가져오기)과 e621 로그인을 다시 해야 한다. Mullvad 계정에는 옛 기기 `divine condor`가 남아 있을 수 있다(로그인할 때 남은 기기는 키체인에 있어야 지운다).
- **종합 검토의 다음 작은 판 항목**: M1 무효가 된 Mullvad 기기의 끝없는 재시도, M3·M4 전부 블랙리스트인 검색의 자동 받기와 잠금, M5 풀·세트 열기 순서, M6 계정 변경 뒤 인기·풀·세트 갱신, M8 즐겨찾기 새로 고침, M10 뷰어 포커스, M12 기본 우클릭 메뉴, M13 Windows 자격 증명 크기, 접근성(대비·포커스), 보안 보강(Mullvad 클라이언트 프록시, SOCKS 인증, 서명을 빌드와 분리, 웹뷰 이동 막기, 불변 릴리스·태그 규칙), 그리고 정리(큰 파일 나누기, 틀린 주석, 테스트 빈틈, Dependabot·cargo-deny·SECURITY.md).

- **사용자 확인(9·10번)**: 아래 9번 항목과, 10번의 18세 확인·언어·최근 검색어·썸네일 크기·다운로드 칸·저장 공간 칸 항목. 9번: 방식 바꾸기(직접으로 바꾸면 e621이 막히는지, 다시 Mullvad), 위치 바꾸기, "다시 연결", e621 로그아웃·로그인(설정 칸에서), Wi-Fi를 3분 넘게 껐다 켜서 끊김 감지·자동 재연결, 재연결 뒤 썸네일 다시 받기. Mullvad 로그아웃·로그인(기기 `divine condor`가 지워지고 새 기기가 등록됨)과 `.conf` 가져오기(mullvad.net에서 만들면 기기 칸을 하나 씀)는 원할 때만.
- 끊김 감지는 테스트로 고정하지 못했다(실제 WireGuard 상대가 필요). 실제 앱에서 Wi-Fi를 끄는 방법으로만 확인한다. macOS 잠자기 동안 단조 시계가 멈추는 경우의 동작도 확인하지 않았다.
- 18세 확인 화면의 다크 모드, 저장하지 못했을 때의 알림, 실제 버튼 클릭([18세 이상입니다], [종료])과 설정 화면의 언어 버튼 클릭은 손으로 해 보지 않았다(임시 코드로 같은 함수를 불렀다). 최근 검색어 목록의 클릭·키보드 선택, 설정 화면의 썸네일 크기 슬라이더와 [지우기]도 같다. 사용자 확인 때 함께 본다.
- 저장 공간 칸(사용량 표시, [비우기], 최대 크기 바꾸기)은 화면으로 보지도, 손으로 해 보지도 않았다(확인 도중 사용자 요청으로 멈춤). 최대 크기를 낮췄을 때 실제 폴더가 줄어드는 것도 테스트로만 확인.
- 업데이트 실패 표시(서버에 닿지 못함, 서명 불일치), 받는 중 [나중에]로 닫은 뒤 정보 칸에서 다시 여는 경로, Windows의 NSIS `passive` 설치는 해 보지 않았다. 다크 모드의 업데이트 시트·정보 칸도 못 봤다.
- 인기·풀·세트 화면의 다크 모드, 목록을 받다 실패했을 때의 오류 표시와 [다시 시도], 세트 메뉴의 실패 되돌림은 손으로 해 보지 않았다(테스트와 코드로만). 세트 넣기·빼기 응답의 상태 코드는 로그에 남지 않아 보지 못했다(디코딩은 됐다).
- 컴퓨터의 시간대 이름을 e621이 모르면 오류 없이 미국 동부 시간으로 읽는다. 표준 IANA 이름(`Intl`이 주는 값)이면 될 것으로 보지만 Windows의 값은 확인하지 않았다.
- 다운로드 칸의 [선택…](폴더 대화상자), [열기], 잘못된 규칙을 입력했을 때의 오류 표시는 손으로 해 보지 않았다. Windows의 폴더 대화상자와 경로 표시도 미확인.
- 블랙리스트 다시 받기는 실제 앱에서 해 보지 않았다. 창을 5분 넘게 둔 뒤 다른 앱에서 돌아와야 하고, 바뀐 결과를 보려면 e621에서 블랙리스트를 고쳐야 한다. 테스트로만 확인.
- Mullvad 오류 `MAX_DEVICES_REACHED`, `DEVICE_NOT_FOUND`는 소스의 이름만 따랐고 실제로 받아 보지 않았다.
- 설정 화면의 다크 모드, 위치 메뉴를 펼친 모양, 로그인 시트 오류 표시는 아직 못 봤다.
- 서버 목록을 새로 받아 서버를 다시 고르는 경로(사본의 서버가 사라진 경우)는 테스트하지 않았다.

- 뷰어에서 원본 이미지가 다 받아지는 시간, 원본만 WebM인 게시물의 재생(아래 WebM 항목), 키보드 조작은 직접 재 보지 않았다.
- `status:` 메타태그의 깃발 이름(`pending`/`flagged`/`deleted`)은 사이트가 실제로 주는 문자열과 대조하지 않았다.
- 자동완성 결과가 하나도 없을 때의 응답 모양은 아직 못 봤다(`zzzzqqqq`도 비슷한 태그가 와서 빈 결과가 안 나옴). 지금 코드는 배열만 받는다. `tags.json`은 빈 결과가 `{"tags":[]}`라 다를 수 있다.
- 뷰어 정보 패널의 태그가 버튼이 되어 패널에서 태그 글자를 끌어 선택·복사할 수는 없다(2단계 우클릭 메뉴에 복사를 넣을 수 있다).
- 태그 입력·자동완성·정렬 메뉴·⌘K는 실제 앱에서 손으로 써 보지 못했다(키 입력 자동화 권한 없음). 앱 밖 브라우저에서는 명령이 없어 자동완성이 안 뜬다. 사용자 확인이 필요하다.
- 화면 확대와 상단 바 여백(10-25)은 Windows에서만 봤다. macOS에서 확대 단축키, 넓어진 상단 바와 신호등 버튼의 정렬은 확인이 필요하다.
- 검색 화면의 다크 모드는 아직 못 봤다(시스템이 라이트 모드).
- 썸네일 해상도 기준(칸 폭 240px)은 실제로 재 보지 않았다. 한 페이지 썸네일이 다 뜨는 시간은 재지 못했다(이미지 완료 시점이 로그에 없음).
- 로그인 시트의 다크 모드와 오류 표시는 실제 앱에서 아직 못 봤다(시스템이 라이트 모드, 앱 밖 브라우저에서는 명령이 없어 오류를 띄울 수 없음). 오류 경로는 테스트로만 확인.
- 탐색 반응 시간을 창이 앞에 있는 상태로 다시 잰다(가려진 창에서는 WebKit이 미디어 로딩과 타이머를 멈춘다). 부족하면 report.md 7.2절의 첫 블록 축소·동시 받기를 검토한다. 확인용 임시 패널은 커밋하지 않는다. `canLoadRemote()`가 참일 때만 `mediaUrl(...)`로 `<video>`를 띄운다(예: 게시물 6791442의 720p 샘플, 6791860의 3분 MP4).
- 단일 실행을 Windows에서 확인하지 못했다(두 번째 실행이 끝나고 기존 창이 앞으로 오는지).
- 같은 `.conf`를 다른 WireGuard 앱과 함께 쓰는 충돌은 안내만 하고 감지하지 않는다. gotatun이 모르는 세션의 패킷을 신호 없이 버려서 감지하려면 우회가 필요하다.
- `jp-tyo-wg-002`가 다른 기기(공식 Mullvad 앱)에서는 붙는지 확인하면 우리 기기 키만의 문제인지 가릴 수 있다(원할 때만). 2026-10-22 개발 앱이 이 서버로 정상 연결됐다. 그때의 무응답은 서버 쪽 일시적인 문제였을 수 있다.
- 터널 시작이 5.3초 걸린 1회(첫 핸드셰이크 재전송으로 보임)가 다시 나오는지 지켜본다.
- 터널 안 연결이 리셋되거나 timeout으로 끊기면 읽기가 오류가 아니라 EOF로 끝난다. 지금은 모든 요청이 TLS라 잘림이 오류로 드러나지만, 평문 요청을 쓰게 되면 `netstack.rs`에서 구분해야 한다.
- Windows 실측 전부: 터널, 키체인, WebView2의 `media://` Range, Mica, Ctrl K, 폴더 대화상자, 업데이트 설치. Windows 기기나 VM이 필요하다. 컴파일(aws-lc-sys 포함)과 테스트는 2026-10-22 CI에서 통과했다.
- macOS WKWebView의 WebM 재생 확인.

## 다음 할 일

1. **v0.1.3 화면 확인**: 개발 앱이나 설치본에서 검색·인기·즐겨찾기·풀·세트 격자, 뷰어의 태그 카테고리·샘플·동영상이 보이는지 본다(2026-11-23 `api_probe`로만 확인). v0.1.2 설치본이 있으면 앱 안 업데이트로 0.1.3을 받아 본다(업데이트 확인은 게시물 API를 쓰지 않아 v0.1.2에서도 된다).
1. **공개한 설치본 확인**: v0.1.0(새 키), v0.1.1, v0.1.2, v0.1.3, v0.1.4 모두 설치해 보지 않고 공개했다(아래 명령의 `v0.1.1`은 `v0.1.4`로 바꿔 쓴다). 첫 v0.1.0을 설치해 둔 기기가 있으면 v0.1.1을 덮어 설치한다(옛 키를 믿어 업데이트를 받지 못한다). DMG(`gh release download v0.1.1 --repo nyabi-gh/Tailgate --pattern "*.dmg" --dir ~/Downloads`)를 README대로 설치하고, Windows는 `--pattern "*-setup.exe"`로 받아 설치한다(SmartScreen 경고, 자격 증명 관리자). 설치한 Windows 앱에서 터널(WireGuard·Mullvad)·동영상 재생도 본다.
2. **앱 안 업데이트 확인**: 새 키 v0.1.0이나 v0.1.1 설치본이 있으면 v0.1.2로 업데이트해 본다. 없으면 0.1.3 때 확인한다. 두 플랫폼에서 업데이트가 받아지고 설치되는지, macOS는 ad-hoc 서명이라 업데이트 뒤 키체인 허용 창이 다시 뜨는지, Windows는 NSIS `passive` 설치가 앱을 닫고 진행하는지. 다음 릴리스부터는 공개 전에 초안을 설치하고 업데이트를 끝까지 해 본다. 서명 키(`~/.tauri/tailgate.key`와 암호)를 서로 다른 두 곳에 백업하고 복원을 시험한다(더미 파일 서명·검증). 배포 순서: `src-tauri/Cargo.toml` 버전을 올리고 `cargo check`(`src-tauri`)로 `Cargo.lock`의 `tailgate` 버전도 갱신해 둘을 함께 커밋·푸시(lock을 빠뜨리면 CI의 `--locked`가 실패한다), CI 통과 뒤 `git tag -a v<버전>`(메시지가 릴리스 노트이자 업데이트 시트의 노트) → `git push origin v<버전>` → 초안 확인 → `gh release edit v<버전> --repo nyabi-gh/Tailgate --draft=false`(공개해야 `releases/latest`에 잡힌다). 버전 번호는 다시 쓰지 않는다.
3. 사용자 확인(위 "남은 일" 첫 항목).
4. 그 뒤: 2단계(report.md 3절).

## 개발 메모

- API 수동 점검: `cd src-tauri && cargo run --example api_probe -- [태그]`. 앱과 같은 경로(저장된 기기면 터널)로 me, 검색 2페이지, `order:score`, WebM, 삭제된 게시물, 단일 게시물, 자동완성을 부른다. e621 응답 구조가 바뀌면 여기서 디코딩 오류로 드러난다. 픽스처는 실제 응답이라 e621이 바뀌어도 `cargo test`는 통과한다. 배포 전에 이것을 돌리고 e621ng 커밋(`gh api repos/e621ng/e621ng/commits`)을 훑는다.
- 터널 수동 점검: `cd src-tauri && cargo run --example tunnel_probe` (`--forget`은 Mullvad 기기 등록 해제, `PROBE_DOWNLOAD=<url>`은 속도 측정, `--serve`는 SOCKS5를 열어 두어 `curl -x socks5h://<주소>`로 터널을 쓸 수 있다). 출력의 "tunnel up in"은 이제 핸드셰이크까지 포함한다. 디버그·릴리스 실행 파일은 각각 처음 키체인을 읽을 때 허용 창이 뜬다.
- Mullvad 계정 번호는 사용자가 직접 넣는다: `security add-generic-password -s pro.tb.nyabi.Tailgate -a mullvad-account -w`. 이 계정에는 `divine condor` 기기가 등록되어 있었다(2026-11-04 이 Mac의 키체인에서는 사라짐, "남은 일").
- 키체인 항목을 다른 실행 파일이 만들었거나 다시 빌드한 디버그 실행 파일이 읽으면 macOS가 접근 허용 창을 띄운다. 창이 떠 있는 동안 앱은 `connecting`으로 기다리고, 거부하면 `failed`(`credentialStore`)로 막힌 채 남는다.
- 디버그 로그: `RUST_LOG=info,tailgate_lib=debug npm run tauri dev`. 웹 인스펙터는 `TAILGATE_DEVTOOLS=1`(디버그 빌드에서만).
- 검사: `cargo test`, `cargo clippy --all-targets`, `cargo fmt --check`(`src-tauri`), `npm test`, `npm run check`, `npm run build`. 의존성을 바꾸면 `npm run notices`로 고지 파일을 다시 만든다(`cargo install --locked cargo-about --version 0.9.2 --features cli` 필요). Svelte 경고는 `npm run check`가 아니라 `npm run build`에서만 나오는 것이 있으니 둘 다 본다.
- 클릭·입력이 필요한 화면 확인은 사용자가 개발 앱에서 직접 한다. 꼭 필요할 때만 커밋하지 않는 임시 자동 실행 코드(`// TEMP verification`)를 `App.svelte`에 넣고 확인 뒤 지운다. 창이 다른 창에 가려지면 WebKit이 타이머와 미디어를 멈추니 그동안 창을 앞에 두어야 한다.
- 이미지 디스크 캐시는 `~/Library/Caches/pro.tb.nyabi.Tailgate/media/`. 디스크에서 응답한 요청은 디버그 로그에 `media <경로> from disk`로 남는다. 처음 상태로 보려면 앱을 끄고 이 폴더를 지운다.
- 다운로드는 기본으로 `~/Downloads/Tailgate`에 저장된다. 설정 화면에서 폴더와 이름 규칙을 바꾸면 `settings.json`의 `downloads`에 남는다.
- **앱이 연결된 동안 `tunnel_probe`·`api_probe`를 돌리지 않는다.** 같은 기기 키라 먼저 연결한 쪽이 응답을 못 받는다(research.md 7절). 앱도 두 개 띄울 수 없다(개발 앱과 설치본 포함).
- 터널 패킷 보기: `RUST_LOG=info,tunnel_packets=trace,smoltcp=trace`(gotatun까지 보려면 `gotatun=trace`). 오가는 IP 패킷과 smoltcp의 DNS·TCP 상태가 찍힌다. 응답이 아예 안 오는 문제는 이것으로 구분한다.
- 연결 설정을 처음 상태로 되돌리려면 앱을 끄고 `settings.json`을 지운다(첫 실행 규칙을 다시 탄다. 18세 확인과 언어도 처음 상태가 된다). 서버 목록 캐시는 `relays.json`을 지우면 다음 연결에서 새로 받는다.
- `npx tauri …`(서명 키 만들기 등)는 프로젝트 폴더에서 실행한다. `@tauri-apps/cli`가 프로젝트의 `node_modules`에만 있다.
- 설치본(`/Applications/Tailgate.app`)과 개발 앱은 같은 번들 ID라 동시에 뜨지 않고(단일 실행), 같은 기기 키라 동시에 연결하면 서로 끊긴다. 개발 앱을 띄우거나 `tunnel_probe`를 돌리기 전에 설치본을 끈다.
- 다시 빌드한 개발 앱은 처음 키체인을 읽을 때 허용 창을 띄운다. Mac이 화면이 꺼진 절전 깨어남 상태면 창을 띄우지 못해 `In dark wake, no UI possible`로 실패한다(사용자가 Mac 앞에 있을 때 다시 실행).
- 업데이트를 로컬에서 끝까지 해 보는 법(2026-10-22에 씀): scratchpad에 `npx tauri signer generate --ci -p <암호> -w <경로>`로 테스트 키를 만들고, 커밋하는 파일은 고치지 않은 채 `--config`(JSON 파일)로 `plugins.updater.endpoints`(로컬 `http://127.0.0.1:<포트>/latest.json`)·`dangerousInsecureTransportProtocol`·`pubkey`·`version`·`bundle.createUpdaterArtifacts`를 덮어써 옛 버전과 새 버전을 빌드한다. 새 버전 빌드에는 `TAURI_SIGNING_PRIVATE_KEY`(파일 내용)와 암호를 준다. `python3 -m http.server`로 `latest.json`과 `.app.tar.gz`를 내놓고, 앱의 요청이 터널을 거치므로 확인 동안만 `settings.json`을 직접 연결로 둔다(끝나면 되돌린다).
- 터널로 e621을 직접 물어볼 때(앱을 끈 뒤): `tunnel_probe --serve`의 출력을 거르지 말고 SOCKS 주소를 읽는다. curl은 `-g`를 붙여야 `search[...]`의 대괄호를 범위 문법으로 읽지 않는다.
- 원격 저장소: `origin` = https://github.com/nyabi-gh/Tailgate (공개). 공개 저장소 생성 같은 명령은 권한 검사에 막혀 사용자가 직접 실행했다.
- 화면 확인: 키 입력 자동화(손쉬운 사용) 권한은 없고 화면 기록 권한은 있다. 창 캡처는 `CGWindowListCopyWindowInfo`로 창 번호를 찾아 `screencapture -l <번호>`. CSS 계산값은 작은 Swift 프로그램으로 WKWebView에 빌드된 CSS를 띄워 `getComputedStyle`로 잰다.
