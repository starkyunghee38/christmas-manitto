# 🎅 크리스마스 마니또 — 실시간 방 버전 (Supabase 연동)

> ### 🎭 이 폴더는 **포트폴리오 체험 모드(demo)** 버전입니다
> 채용담당자가 **방 번호·PIN·비밀번호 없이** 모든 기능을 직접 눌러볼 수 있는 가상 데이터 데모예요. 원본 `work/manitto-live/` 는 손대지 않았고, 이 폴더는 그 복사본을 기반으로 데모 레이어만 얹은 것입니다.
>
> - **진입**: `?demo=1` 로 열면 곧바로 `김체험(나)` 자동 로그인 → 3D 산타 인트로(건너뛰기 가능) → 3D 뽑기로 이어집니다. 일반 홈 화면의 **`🎁 포트폴리오 체험하기`** 버튼으로도 들어올 수 있습니다.
> - **데모 컨트롤 바**(하단 플로팅): `🎁 내 마니또 뽑기` · `⏳ 공개 전 ↔ 🎉 공개 후` 토글 · `📊 성과 대시보드`(암호 없이 원클릭) · `🔄 데모 초기화`
> - **가상 데이터 6명**: `김체험(나)`·`이산타`·`박루돌프`·`최눈송이`·`정트리`·`한선물` (실제 수업 교육생 실명·PIN·기록은 0건)
> - **100% 메모리**: 데모 모드에서는 `sb()` 가 메모리 DB(`DEMO.db`)만 읽고 쓰며, 실제 Supabase(`gtlnbthgmeuddixrqure`)로 가는 fetch 는 `fetch` 가드로 전부 차단됩니다. 이벤트 트래킹도 보내지 않습니다.
> - **체험 가능한 것**: 3D 산타 오프닝 → 3D 제비뽑기(`이산타` 뽑기) → 미션 체크리스트 4종 실시간 진행률 → 초성 힌트(`ㅇㅅㅌ`) → 1회 추리·명탐정 상장 → 익명 블라인드(글 5·베스트 `👑 1위`/`🔥 HOT`·인기 키워드·글/댓글/좋아요) → 360° 3D 트리(오너먼트 6·회전·글쓰기·공개 전 강아지 `dog-pray.jpg` 잠금 → 공개 후 해제) → 전체 공개 보드(뒤집기·연결 고리·한 줄 편지) → 운영 성과 대시보드(방 2301 실제 수치 요약)
> - **성과 대시보드 수치**는 실제 운영한 방 `2301` 집계(PV 255 · UV 76 · 15명 100% 완주 · 평균 체류 9분 17초 · 2회 이상 재방문 57.1% · 오프닝 완독 86.7% 등)이며, 체험 화면의 인물·대화는 가상 데이터입니다.
> - **로컬 실행**: `cd work/manitto-demo && python3 -m http.server 8080` → `http://localhost:8080/?demo=1`
> - **E2E 검증**: `work/manitto-demo-build/e2e_demo.py` (모바일 390×844 / 데스크톱 1280×800, 콘솔 에러 0·Supabase 요청 0건 검증, 스크린샷은 `downloads/manitto_demo_*.png`)

---

기존 `manitto-christmas`(1개 반 고정 config.js 버전)를 **여러 방을 실시간으로 운영하는 멀티유저 버전**으로 확장한 정적 웹앱입니다.
빌드 과정이 없고, 이 폴더의 파일 2개(`index.html`, `three.min.js`)만 정적 호스팅(GitHub Pages / Vercel 등)에 올리면 바로 동작합니다.
외부 CDN 의존성은 없으며(Three.js r158 로컬 번들), Supabase는 `fetch`로 REST API(`/rest/v1/...`)를 직접 호출합니다.

## 폴더 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 화면 · 3D 무대 · Supabase REST 로직 전부 (단일 파일) |
| `three.min.js` | Three.js r158 로컬 번들 (기존 `manitto-christmas/three.min.js` 그대로) |
| `README.md` | 이 문서 |

> 테스트/빌드 스크립트는 `work/manitto-live-build/`에 있습니다 (`build.py`로 기존 3D·FX·CSS 블록을 재조립, `e2e_test.py`·`e2e_extra.py`는 헤드리스 Playwright E2E).
> v2(블라인드형 익명 커뮤니티·트리 분리·수정삭제) 빌드 조각과 E2E는 `work/manitto-live-build/v2/`에 있습니다 (`splice.py`, `e2e_v2.py`).

## Supabase 연결

`index.html` 안의 `SB_URL` / `SB_KEY` 상수 (요청하신 `randomday` 프로젝트의 publishable/anon 키).

- `SB_URL = https://gtlnbthgmeuddixrqure.supabase.co`
- 사용 테이블: `manitto_rooms`, `manitto_participants` (기존 다른 테이블은 일절 건드리지 않음)
- 요청 헤더: `apikey`, `Authorization: Bearer …`, `Content-Type: application/json`, `Prefer: return=representation`

### 사용하는 DB 스키마

- `manitto_rooms`: `code`(TEXT PK, 4자리 숫자 문자열), `title`, `host_name`, `host_pin`, `reveal_at`(TIMESTAMPTZ), `mission_text`, `is_matched`, `created_at`
- `manitto_participants`: `id`(UUID PK), `room_code`(FK → `manitto_rooms.code`, ON DELETE CASCADE), `name`, `pin`, `target_name`, `drawn`, `guess_name`, `guess_correct`, `created_at`, `UNIQUE(room_code, name)`

참고:
- `pin` 컬럼은 NOT NULL이라서 **방장이 명단만 미리 올린 참여자는 `pin = ''`(빈 문자열)로 저장**되고, 화면에서는 "PIN 미설정"으로 표시됩니다. 그 이름을 처음 입장하는 사람이 4자리 PIN을 정하면 그때 UPDATE 됩니다.
- Supabase anon 키로는 테이블 전체 SELECT가 가능하므로(RLS 정책에 따름) **민감 정보(다른 사람의 `target_name`·`pin`·`guess_*`)는 공개 시각 이전에 화면에 렌더링하지 않는 방식**으로 비밀을 유지합니다. 호스트 PIN은 방장 화면 잠금용입니다.

## 사용자 흐름

### 1) 홈 (`?room=1234` 링크로 자동 입장 지원)
- **방 참여하기**: 4자리 방 번호 입력 → 바로 입장
- **방장: 새 방 만들기**:
  - 방 이름 (기본 `AI바이브코딩 HRD 실무 전문가 부트캠프 마니또`)
  - 방장 이름 / 방장 관리용 4자리 PIN
  - 공개 날짜·시각 (`<input type="datetime-local" step="60">`, 기본 `2026-12-24T17:00`, **입력값은 항상 한국 시간(KST)으로 해석**)
  - 미션 문구 (기본 `다이소 5,000원 이내 선물 + 공개 전까지 몰래 칭찬 1개 이상 하기`, `+`로 나누면 결과 카드 미션이 나뉨)
  - (선택) 참여자 명단 미리 올리기: 한 줄에 한 명, `이름, 4자리PIN` 형식도 허용(PIN 생략 시 참여자가 직접 설정)
  - 생성 시 중복 없는 **4자리 숫자 방 번호 자동 발급** (충돌 시 재시도)

### 2) 방 대기실 / 참여자 등록 (`is_matched === false`)
- 방 번호 크게 표시 + **초대 링크(`…/index.html?room=1234`) 복사** 버튼
- 참여자 목록 **5초 폴링 자동 갱신** + 새로고침 버튼
- **`+ 내 이름 올리기`**: 이름 + 본인용 4자리 PIN → `manitto_participants` INSERT
  - 방장이 미리 올려둔 **PIN 미설정 이름을 클릭**하면 그 이름의 PIN을 설정
  - 이미 등록된 이름(다른 PIN)은 거부, 다른 사람이 쓰는 PIN도 거부
- **방장 관리 패널** (`방장` 버튼 / 로비의 `방장 관리` 버튼 → 방장 PIN 인증 후 열림):
  - 방 이름 · 미션 문구 · 공개 시각(1분 단위) 수정
  - 명단 추가(선택 PIN) / 이름 변경 / 삭제
  - **`🎄 매칭 시작하기!`** (3명 이상): 자기 자신 제외 · 중복 없는 1:1 순환 매칭을 만들어 전원의 `target_name` 갱신 + `is_matched = true`
  - 매칭 후에도 같은 패널에서 **다시 매칭**·공개 시각 조정 가능. 매칭 후 명단을 바꾸면 매칭이 자동으로 풀리고(기록 초기화) 다시 매칭을 안내합니다.

### 3) 매칭 후 ~ 공개 시각 전 (`is_matched && now < reveal_at`)
- 방 번호/링크로 입장 → **이름 선택 + 4자리 PIN** 인증
- **3D 산타 4컷 인트로** (기존 `manitto-christmas` 그대로: 대사 3컷 + 4컷째 우당탕 통 떨어뜨리고 줍줍하는 코믹 모션, `건너뛰기 ≫` 지원, 이미 본 사람은 바로 뽑기로)
- **3D 제비뽑기 통**: 터치/버튼/기기 흔들기 → 황금 캡슐 → 결과 카드 & 미션 카드 3가지, `drawn = true` 저장. 이미 뽑은 사람은 재입장 시 바로 결과 화면.
- **1회 한정 추리** (`guess_name IS NULL`일 때만 UPDATE 성공 — DB 조건부 PATCH로 이중 제출 방지)
  - 정답: 폭죽 + 산타 축하 3D + **🕵️‍♀️ 명탐정 상장 PNG** (부제·본문에 **방 이름**, 날짜에 공개일 반영)
  - 오답: 산타 윙크 3D + 멘트 카드만 표시 (상장 없음)
- 결과 화면에서 `↩ 다른 사람으로 입장` 가능(같은 기기를 여러 명이 쓸 때).

### 4) 공개 시각 이후 (`now >= reveal_at`)
- 방 번호/`?room=1234` 링크로 들어오면 **누구나 자동으로 전체 공개 보드**
- 카드 한 명씩 뒤집기 / 전체 뒤집기 / `전체 연결 한눈에` (순환 고리 + A → B 목록)
- 뱃지: **🕵️‍♀️ 명탐정** = 추리를 맞힌 사람 · **🎭 연기대상** = 정체를 끝까지 숨긴 마니또(챙긴 상대가 추리를 했는데 틀린 경우)
- **본인 인증**(이름 + PIN)을 하면 내 결과 요약(내가 챙겨줄 마니또 · 나를 챙겨준 마니또 · 내 추리)과 **명탐정 상장 다시 보기** 표시

## URL 파라미터

- `?room=1234` 또는 `?room=1234&debug=1` — 해당 방으로 자동 입장 (공개 시각이 지났으면 바로 공개 보드)
- `?debug=1` — 테스트용 `window.__mt` 훅 노출 (E2E 전용, 일반 사용자에게는 영향 없음)

## 배포 (GitHub `starkyunghee38/christmas-manitto` → Vercel)

1. 이 폴더의 `index.html`, `three.min.js`를 저장소 루트에 올립니다 (빌드 설정 없음, 정적 사이트).
2. Vercel에서 정적 배포 후 나온 주소를 참여자에게 공유합니다.
3. 방장이 사이트에서 방을 만들면 `…/index.html?room=1234` 링크가 복사되며, 그 링크를 그대로 카톡/슬랙에 뿌리면 됩니다.

## v2 — 상단 메뉴 · 🎄 트리 장식 꾸미기 · 💬 익명 커뮤니티

- **상단 메뉴 5개**: `🔊 소리` / `💬 익명 커뮤니티` / `🎄 트리 장식 꾸미기` / `📜 이용방법`(기존 규칙 패널) / `❓ Q&A`.
- **전체 화면 독립 페이지 뷰**: `🎄 트리 장식 꾸미기`와 `💬 익명 커뮤니티` 모두 100vw×100vh 스크롤 뷰(중앙 팝업 아님). 상단 `← 마니또로`로 원래 마니또 화면에 돌아오고, 두 화면 사이 전환 버튼도 있습니다. 두 공간은 **우리 반 전용 1회 인증 게이트**(방 번호 4자리 + 방장 PIN 4자리, 이미 입장한 방/저장된 인증은 자동 통과)를 공유합니다(`manitto_live_tree_auth_<방번호>`, `manitto_live_tree_last`).
- **데이터 분리**: `manitto_posts.data.kind` = `"tree"` | `"community"`. `kind`가 없는 기존 글은 트리 글로 호환 표시됩니다.
- **🎄 트리 장식 꾸미기**(기존 크리스마스 다크/크림 톤 유지): 트리 SVG + 오너먼트 + 글/사진 인증(1초 톡 스티커 합성·공개 전 사진 잠금) + 이모지 리액션(`❤️ 😂 👏 🎄`)만 유지하고 **댓글 UI는 전부 제거**했습니다. 내 글(`my_manitto_post_tokens`)에는 `✏️ 수정`·`🗑️ 삭제` 버튼이 표시되며, 수정 시 텍스트·태그·사진 제거/교체(스티커 편집) 후 `PATCH`, 삭제 시 확인 후 `DELETE`로 DB에 반영됩니다.
- **💬 익명 커뮤니티**(블라인드 스타일 화이트 `#F6F7F9` / 카드 `#FFFFFF` / 보더 `#ECEEF2` / 포인트 `#E53935`, 광고 없음):
  - 상단 고정 헤더(로고·타이틀, `← 마니또로`, `🎄 트리 꾸미기`, 검색창, `✏️ 글쓰기`) + 검색바·토픽 베스트·자유 톡방 피드 + 우측 `실시간 인기 키워드` 사이드바(모바일에서는 검색 아래 컴팩트 접기/펼치기).
  - 채널: `자유수다` / `선물·칭찬` / `질문·고민` / `부트캠프`. 글·사진(1초 톡 스티커·공개 전 사진 잠금)·댓글·`❤️ 좋아요`/이모지 리액션.
  - 글·댓글마다 랜덤 익명 닉네임(12/26 00:00 KST 이전 크리스마스 / 이후 AI 바이브코딩 HRD 부트캠프), 닉네임 키워드 연동 미니 프로필 아바타(파스텔 원 + 이모지). 자기 글 댓글에는 `(글쓴이)` 배지.
  - 본인 글(`my_manitto_post_tokens`)·본인 댓글(`my_manitto_comment_tokens`, 댓글 객체의 `comment_token`, UI 비노출)에 `✏️ 수정`·`🗑️ 삭제` 버튼 — 글 삭제는 `DELETE`, 글 수정·댓글 수정/삭제는 `data` jsonb `PATCH`.
  - 검색: 제목/본문/카테고리/댓글 실시간 필터 + `✕` 초기화. 토픽 베스트: 좋아요+댓글 점수순, 1위 `👑 1위`·2~3위 `🔥 HOT` 배지(점수 1점 이상), 카테고리 컬러 아이콘.
  - 실시간 인기 키워드: 글+댓글에서 한국어 조사·어미를 간단히 떼어낸 2글자 이상 키워드를 집계해 Top 10, 최근 절반 구간과 이전 구간을 비교해 `▲`(급상승 `#E53935`) / `▼`(급하락 `#1E88E5`) / `N`(신규 진입 `#2E7D32`) / `-`(유지) 표시. 키워드 클릭 시 검색 필터.
- **사진 안내 멘트**: `본인 동의가 없다면 / 얼굴은 꼭 스티커로 가려서 올려 주세요! / (사진 업로드 후 클릭 시 스티커 부착 가능) / ※본인이 괜찮다고 동의한 경우 스티커 생략 가능 / 올려주신 사진은 12월 24일 17:00 이후에 볼 수 있어요` — 공개 시각은 방의 `reveal_at` KST 값으로 동적 표시됩니다.

## 시간대 처리

- 모든 입력(`datetime-local`)과 표시는 **기기 시간대와 무관하게 KST(UTC+9)** 기준으로 변환합니다.
  (예: `2026-12-24T17:00` 입력 → DB에는 `2026-12-24T08:00:00+00:00` 저장 → 표시는 `2026년 12월 24일 (목) 17:00`)

## 검증

헤드리스 Chromium(Playwright)으로 로컬 서버 + 실제 Supabase DB를 사용해 전체 흐름을 검증했습니다.
- `work/manitto-live-build/e2e_test.py` — 방 생성(1분 단위 공개 시각) · 참여자 3명 직접 등록 · 방장 명단 추가/수정/삭제 · 매칭 · PIN 로그인 · 산타 4컷 · 뽑기 · 정답 상장 / 오답 윙크 · `reveal_at` 과거 수정 → 전체 공개 보드(카드 뒤집기·연결표·뱃지·본인 인증·상장 다시 보기) · 임시 방 DELETE 정리
- `work/manitto-live-build/e2e_extra.py` — 사전 명단 일괄 등록 · PIN 미설정 이름 설정 · 방장 PIN 재인증 · 재매칭 · 매칭 후 명단 변경 시 매칭 풀림 · PIN 미설정 참여자 첫 입장 · 없는 방 번호 오류 · 와이드 레이아웃
- 스크린샷: `work/manitto-live-build/shots/`
- `work/manitto-live-build/v2/e2e_v2.py` — v2 E2E(141개 체크): 상단 5개 메뉴 · 공용 인증 게이트 · 전체 화면 전환 · 익명 커뮤니티 글/사진/댓글 작성·수정·삭제 DB 반영 · `(글쓴이)` 배지 · 검색/필터 · 토픽 베스트(`👑 1위`/`🔥 HOT`) · 인기 키워드(`▲`/`▼`/`N`/`-`) · 아바타 · 트리 댓글 제거/수정삭제/리액션 · kind 분리 · 공개 시각 사진 잠금/해제 · 모바일 390×844 및 데스크톱 1280×900 레이아웃 · 콘솔 에러 0/pageerror 0 · 임시 방·글 전체 삭제 확인. 스크린샷: `work/manitto-live-build/v2/shots/`
- `work/manitto-live-build/v3/e2e_v3.py` — v3 E2E(109개 체크): 커뮤니티 배경음 자동 정지/복원 · `#commNotice` 제거 · 트리 대형 이미지/사진 잠금 박스 · 비밀 대시보드(`?dev=kh2026` / 로고 5연타 + 암호) · `manitto_events` 트래킹 · 지표 계산 · 이력서 요약 생성/복사 · 홈 스티커/배경 캐릭터 · DB 정리. 스크린샷: `work/manitto-live-build/v3/shots/`

## v3 — 배경음 자동 정지 · 트리/잠금 이미지 · 홈 스티커 · 🔐 경희 님 전용 비밀 대시보드

### Part A — 사용자 피드백 3가지 + 홈 디자인
- **💬 익명 커뮤니티 배경음 자동 끄기**: 커뮤니티 화면에 들어가면 `carol.mp3` 배경음이 자동으로 일시정지(`SFX.setSuppressed(true)`), `← 마니또로`/`🎄 트리 꾸미기`로 나가면 사용자가 직접 `🔇` 해 둔 상태가 아닌 한 자동 복원합니다.
- **커뮤니티 글쓰기 안내 멘트 제거**: `#commNotice`(`본인 동의가 없다면 ~ 17:00 이후에 볼 수 있어요`)는 DOM에서 완전히 제거했습니다. `🎄 트리 장식 꾸미기` 글쓰기 폼의 `#treeNotice`는 그대로 유지합니다.
- **🎄 트리 화면**: 기존 SVG 트리를 제거하고 `./tree-bg.jpg`(720×1280) 이미지를 둥근 카드 프레임(`.tree-frame`, `object-fit: cover`, 9:16)으로 사용합니다. 오너먼트 26개 좌표(`TREE_ORN_SLOTS`)는 트리 삼각형 영역 안에 들어가도록 재계산했고, 클릭 시 해당 글로 스크롤 + `flash` 하이라이트됩니다.
- **공개 전 사진 잠금 박스**: 빨간/골드 선물포장 대신 `./dog-pray.jpg`(배경색과 같은 `#f9fdfe`와 `mix-blend-mode: multiply`로 자연스럽게 합성) + 배경 `#f9fdfe`. 공개 시각 안내 멘트(`🎁 12/24 17:00 공개 후 사진이 열려요!`, `선물 포장 중이에요! 공개 시각이 되면 자동으로 열려요 ✨`)는 그대로 가운데 정렬/줄바꿈 유지합니다.
- **🏠 홈 카드(확정 시안)**: `크리스마스 마니또` 타이틀 `font-weight:900` + `-webkit-text-stroke`/텍스트 섀도우, 제목 좌우로 `./jerry-curtain.jpg` · `./jerry-heart.jpg` 원형 빨간 테두리 스티커, 카드 하단 좌 `./chi-tree.png` · 우 `./chi-usagi-santa.png` 스티커(안내 문구와 겹치지 않게 카드 `padding-bottom` 확보). `./jerry-shy.jpg`는 사용하지 않습니다.
- **배경 둥둥 캐릭터**: `#floatChars` 레이어(`z-index:2`, 카드 뒤)에 `./chi-rudolf.png` · `./chi-hachi.png` · `./chi-scarf.png` · `./chi-momonga.png` · `./chi-usagi-santa.png` · `./chi-tree.png`가 `fcFloat`(상하)· `fcSway`(좌우 흔들림) CSS 애니메이션으로 떠다닙니다. 트리/커뮤니티 전체화면·대시보드에서는 `body.float-off`로 숨깁니다.

### Part B — 🔐 경희 님 전용 비밀 마케팅 성과 대시보드
- **접근(일반 UI에 버튼/링크 0개)**: URL `?dev=kh2026` 으로 바로 열리거나, 로고 `🎅`(`#brandChip`)를 빠르게 5번 연속 탭 → 비밀 암호(`kh2026` 또는 `0308`) 입력 시 전체 화면 대시보드가 열립니다. 닫으면 URL의 `dev` 파라미터를 지웁니다. 대시보드에 접속한 페이지는 이벤트를 기록하지 않아 지표를 오염시키지 않습니다.
- **실시간 이벤트 트래킹**: 기기·브라우저별 `localStorage.manitto_visitor_id`(UUID)를 1회 발급해 Supabase `manitto_events`(`room_code`, `visitor_id`, `event_type`, `data jsonb`)에 `fetch(..., { keepalive: true })`로 조용히 비동기 기록합니다(실패해도 앱 UX 영향 없음).
  - `page_view`(`entry: invite_link|direct`, `room_code`) · `opening_complete` / `opening_skip_2x` · `draw_complete` · `guess_submit`(`correct`) · `view_open`(`community|tree|rules|qna`) · `keyword_click` · `search_use` · `session_ping`(30초마다 `duration_s`, 화면 숨김/이탈 시 잔여분 flush)
  - 추가(활성률 계산용): `post_create` · `comment_create` · `reaction_add` · `mission_update`
- **대시보드 지표(타겟 모수 기본 21명, 방 선택 드롭다운 + 타겟 모수 수정 가능)**:
  1. 유입·도달률 — PV, UV, 타겟 도달률(UV÷21×100), 초대 링크 vs 직접 입력 비율
  2. 핵심 퍼널 전환율 — 뽑기 완료율, 커뮤니티/트리 활성률(글·댓글·리액션 1회 이상), 미션 완수율(`manitto_participants.mission_done` 집계), 추리 제출률
  3. 재방문·인게이지먼트 — 2회 이상 재방문율, 1인당 평균 인터랙션, 오프닝 완독률 vs 2x 스킵률
  4. 시간대별 피크 트래픽 — KST 0~23시 24개 막대 + 피크 강조
  5. 기능별 활용률 — 익명 커뮤니티 / 트리 꾸미기 / 키워드 검색 / 추리 퀴즈 사용 횟수
  6. 평균 체류 시간 · 추리 퀴즈 참여율 · 정답률
  7. 이력서·자소서 복붙용 성과 요약 자동 생성 + `📋 요약 복사` 버튼
  8. 방 선택 드롭다운(방별 필터 · 방 번호 없음 포함) + 최근 이벤트 로그 20건

### 배포 파일
`index.html`, `three.min.js` 외에 미디어 파일을 함께 올립니다: `carol.mp3`, `santa-*.mp3`, `comic-*.mp3`, `sfx-*.mp3`, `tree-custom.png`, `gifts-new.png`, `lights-fairy.png`, `og-preview.png`, `tree-bg.jpg`(v3 호환용 보존), `dog-pray.jpg`, `jerry-curtain.jpg`, `jerry-heart.jpg`, `chi-rudolf.png`, `chi-hachi.png`, `chi-scarf.png`, `chi-momonga.png`, `chi-usagi-santa.png`, `chi-tree.png`(모두 `index.html`과 같은 루트).

## v4 — 🎄 360° 3D 회전 트리 · 카운트다운 · 초성 힌트 · 한 줄 편지 · OG 미리보기

- **🧪 v4 E2E(110개 체크)**: `work/manitto-live-build/v4/e2e_v4.py` — 정적 점검(비밀번호 `wtbrw2027` 단일·기본 미션·OG 메타·신규 에셋) · 비밀 대시보드 게이트(`?dev=wtbrw2027` 허용, `kh2026`/`0308` 거부) · 모바일/데스크톱 3D 트리(풀폭 프레임, 교차 평면 4장, 선물·전구·눈송이, 터치 스와이프/마우스 드래그 회전·관성·자동 미세 회전, 구슬 탭 → 글 카드 이동, 글 작성 시 오너먼트 추가) · 카운트다운(잠금→10분 전 빨강→0초 자동 공개+`playTada`) · 초성 힌트(2시간 전 잠금→열림→1회 공개→새로고침 유지, `hint_use`) · 공개 후 한 줄 편지(`manitto_posts` `kind:'letter'`, 말풍선, 고치기, `letter_send`) · DB 정리 확인. 스크린샷: `work/manitto-live-build/v4/shots/` (`tree_mobile.png`, `tree_desktop.png`, `hint_open_mobile.png`, `reveal_letters_mobile.png`)

### 사용자 확정 사항
- **개발자 대시보드 암호**: `wtbrw2027` 하나만 허용 (`DEV_SECRET = 'wtbrw2027'`, `DEV_PASSWORDS = ['wtbrw2027']`). `kh2026` / `0308` 은 거부.
- **기본 미션 문구**: `5,000원 이내 선물 몰래 주기 + 공개 전까지 몰래 칭찬 1개 이상 하기 + 공개 전까지 몰래 마니또랑 같이 사진 찍기` (`다이소` 문구 제거).
- **트리 화면 3D 개편**: `.tree-stage`/`.tree-frame`을 노랑 `.sheet` 내부 가로 폭 100%로 확대(모바일 4:5, 데스크톱 `height: clamp(460px, 68vh, 660px)`). 배경 투명 `tree-custom.png`(682×911)을 Three.js 교차 평면 4장(0/45/90/135°, `alphaTest 0.15`, `DoubleSide`)으로 세우고, 하단 눈밭 원판 · 3D 눈송이 170개 · 상단 별빛 글로우/포인트 라이트 · 전구 반짝임 16개를 추가. `gifts-new.png` 선물 더미는 좌우 2세트로 교차 평면 배치, `lights-fairy.png` 꼬마전구 스트링은 프레임 상단 2D 오버레이. `gifts-pile.png`·`tree-bg.jpg`는 사용하지 않음. WebGL 불가 시 `tree-custom.png` 정적 표시 + 기존 DOM 오너먼트로 자동 fallback.
- **360° 회전 조작**: PC 마우스 드래그 · 모바일 가로 스와이프(`touch-action: pan-y`, 세로 스크롤과 충돌 없음) · 관성 감속 후 자동 미세 회전(0.13 rad/s). 상단 힌트 배지 `👆 드래그/스와이프로 360° 돌려보세요`.
- **3D 오너먼트**: 트리 글(`treePosts`)마다 카테고리 색 구슬(선물 빨강/골드, 칭찬 노랑, 사진 하늘, 수다 초록) + 이모지 마커, 골든앵글 분포로 원뿔 표면 곳곳에 배치. Raycaster 로 탭 판정(이동 8px 이하 = 탭) → 해당 글 카드로 스크롤 + `flash`. 접근성용 `.tree-orn-layer` 버튼은 DOM에 유지.
- **⏰ 공개 실시간 카운트다운**: 결과 화면(`#resCd`)과 트리 상단(`#treeCd`)에 `🎁 공개까지 HH:MM:SS`. 10분 전부터 `.urgent` 빨간 강조, 0초 도달 시 새로고침 없이 자동 전체 공개 전환 + `SFX.playTada()` (트리 열려 있으면 자동 닫힘). 공개 후 `✨ 마니또가 모두 공개되었어요!` 표시.
- **🔮 내 마니또 초성 힌트 (1회)**: 결과 화면 추리 버튼 위 `#hintZone`. 공개 2시간 전(`reveal_at - 2h`)부터 열림, 그 전에는 `🔒 공개 2시간 전(HH:MM)부터 열려요!` 비활성 표시. 뽑으면 `SFX.playSparkle()` + 랜덤 1글자 초성(`ㄱ~ㅎ`) 공개 → `localStorage`(`manitto_live_hint_<code>_<meId>`)와 `manitto_events`(`hint_use`)에 1회 기록.
- **💌 공개 후 한 줄 편지**: 공개 보드(`#scr-reveal`) 내 결과 영역에서 내가 챙긴 마니또(`to_target`)·나를 챙겨준 마니또(`to_santa`)에게 한 줄 작성. `manitto_posts`에 `data: { kind:'letter', from_name, to_name, role, text, from_id }`로 저장(새 컬럼 없음), 전체 공개 보드 각 사람 카드 아래 `.letter-bubble` 말풍선으로 표시. 다시 보내면 같은 행을 PATCH로 수정, 작성 시 `letter_send` 이벤트 기록. `postKindOf`가 `letter`를 트리/커뮤니티와 분리.
- **📲 OG 공유 썸네일**: `<head>`에 `og:title`·`og:description`·`og:image`(`https://christmas-manitto.vercel.app/og-preview.png`)·`og:url`·`twitter:card` 메타 태그 추가.
- **이용자 안내 문구(출력 확정본)**: 홈 참여 라벨/설명 · 미션 체크리스트 안내 · 초성 힌트 뽑기 안내 · 3D 트리 상단/하단 안내 · 커뮤니티 안내 배너(`#commGuide`) · 편지 안내 · `[📜 이용방법]`·`[❓ Q&A]` 패널 최신화(초성 힌트/3D 트리/한 줄 편지 항목 추가). 모든 문구는 문장 호흡에 맞춘 `<br>` 줄바꿈과 가운데 정렬 유지.

