# 서울WM센터 1:1 면담 기록 — 작업 안내 (Claude Code용)

센터장과 직원이 둘만 보는 1:1 면담 기록 사이트. 서버 없이 GitHub Pages로 동작하고, 모든 기록은 브라우저에서 암호화해 이 저장소에 커밋한다.

## 구성
- `index.html` — 사이트 전체(HTML·CSS·JS 한 파일). 빌드 없음. `main`에 push하면 1분쯤 뒤 Pages에 반영.
- `data/db.json` — 암호화된 데이터. **직접 손으로 고치지 말 것.** 사이트가 GitHub API로 이 파일을 커밋한다.
- 답변·안내 문구는 한국어 해요체. 폰트 Pretendard, 포인트 색 유진 레드 `#BE1F24`, 슬레이트 `#424E62`.

## 암호화 구조 (db.json)
- `master.salt` + 센터장 비밀번호 → PBKDF2-SHA256(25만 회) → 센터장 키 M. `master.check`는 M으로 잠근 "ok".
- `master.token` — GitHub 토큰을 M으로 잠근 것.
- `dir` — 직원 명단 `[{id,name,title,kind,emp,createdAt}]`을 M으로 잠근 것. kind: `sales`(영업직) / `ops`(업무직), emp: `정규직` / `계약직`.
- `staff[id]`
  - `wrapM` — 직원 데이터 키 K를 M으로 잠근 것
  - `pwSalt`·`wrapPw` — K를 직원 본인 비밀번호로 잠근 것 (가입 전이면 null)
  - `invite` — `{salt, wrap(K를 초대 코드로 잠금), codeBox(코드를 M으로 잠금)}`. 가입하면 삭제됨
  - `profile` — `{name,title,kind,emp}`를 K로 잠근 것 (직원 화면용)
  - `tokenBox` — GitHub 토큰을 K로 잠근 것 (직원도 가입·사전 질문 저장 가능하게 — 의도된 설계)
- `entries[id]` — 상담일지 배열, 각 항목은 K로 잠근 `{id,date,topic,content,followup,nextDate,...}`
- `surveys[id]` — 사전 질문 답변 배열, 각 항목은 K로 잠근 `{round,kind,answers,...}`

## 지켜야 할 것
- **평문 개인정보(직원 이름, 상담 내용 등)를 저장소에 절대 커밋하지 말 것.** 공개 저장소다. 데이터를 일괄 수정해야 하면 센터장 비밀번호를 인자로 받는 일회성 스크립트를 저장소 밖에서 실행하고, 스크립트도 커밋하지 않는다.
- 사이트가 수시로 `data/db.json`을 커밋하므로, 코드 수정 전 항상 `git pull`, push 전에도 `git pull --rebase`.
- `db.json` 구조를 바꾸면 기존 데이터를 읽을 수 있게 하위 호환을 유지할 것.
- 저장소 주소는 접속 주소(`아이디.github.io/저장소명`)에서 자동으로 찾는다(`REPO` 상수). 저장소 이름을 바꾸면 Pages 주소도 바뀐다.

## 자주 바꾸는 것
- 사전 질문 회차: `ROUND` 상수 (`'2026'` → 내년엔 `'2027'`). 질문 내용은 `SURVEY` 객체(영업직 `sales`, 업무직 `ops`).
- 직급 정렬 순서: `TITLE_RANK`.
- 자동 로그아웃 시간: `IDLE_MS`.

## 로컬에서 확인
```
python -m http.server 8817 --bind 127.0.0.1
```
http://127.0.0.1:8817/ 로 열면 실제 저장소의 db.json을 읽는다(저장은 토큰이 있어야 됨).
