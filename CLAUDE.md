# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트

우리 반 수강생이 수업 소감을 남기는 방명록 웹앱. 문서와 화면 문구는 한국어로 쓴다.

- [PRD.md](PRD.md): 요구사항의 기준. 기능, 데이터, 권한, 완료 기준, 만들지 않는 것(§3), 제안한 값과 남은 결정(§10)
- [STEPS.md](STEPS.md): 만든 순서와 점검 기록. 뼈대 → 기능 → 디자인 → 점검 4단계

**현재 상태:** 4단계까지 만들고 점검했다. STEPS.md에 체크되지 않은 항목은 실제 휴대폰 확인이며, 배포할 곳은 정하지 않았다(PRD.md §10).

## 실행

빌드, 린트, 테스트 도구와 패키지 관리자가 없다. `index.html`을 브라우저로 열면 실행된다.

```powershell
Start-Process .\index.html
```

localhost가 필요할 때(앱 안 브라우저의 파일 미리보기는 인터넷에 연결되지 않을 수 있다):

- 이 PC에서는 Python과 Node를 쓸 수 없어, `.claude/launch.json`에 PowerShell `System.Net.HttpListener`로 `index.html`을 주는 서버를 정의해 `preview_start`로 띄웠다(포트 8765).
- `.claude/`는 커밋하지 않았으므로, 없으면 다시 만든다.

## 구조

- **앱:** HTML·CSS·JS를 모두 담은 `index.html` 파일 하나. 파일을 나누거나 빌드 과정을 추가하지 않는다. supabase-js는 CDN에서 버전을 고정해 불러온다.
- **서버:** 따로 없다. 브라우저가 Supabase에 직접 접속한다.
- **DB:** Supabase 프로젝트 `jangho3115-Vibe coding day5` (ID `ycgjoclggfqsxowyntax`)의 `public.guestbook`. 스키마 변경은 Supabase 커넥터의 마이그레이션으로 한다. 마이그레이션(`create_guestbook`)은 Supabase에만 있고 저장소에는 없다.

브라우저 코드와 공개 키는 누구나 볼 수 있으므로, **보안과 입력 제한은 DB가 책임진다.** 화면의 검사는 안내용이다.

입력 규칙(이름 20자, 한마디 200자, 빈 칸 금지)은 세 곳에 있어 바꿀 때 함께 맞춘다.

| 위치 | 담당 |
|---|---|
| DB | `guestbook_name_check`, `guestbook_message_check` (특수 공백, 폭 없는 공백까지 막음) |
| `index.html` | `maxlength`, `trim()` 검사, DB가 거절하면(`23514`) 안내 |
| PRD.md | §2, §5 |

## 지켜야 할 것

- `index.html`에는 프로젝트 URL과 공개 키(publishable)만 넣는다. 비밀 키(secret, service_role)는 어떤 파일에도 쓰지 않는다.
- `guestbook`은 RLS를 켜고, 누구나 읽기·쓰기만 할 수 있게 한다. 고치기·지우기 권한과 정책은 만들지 않는다.
- 새 테이블에 기본으로 붙는 권한이 있을 수 있으므로, 먼저 모두 거둔(REVOKE) 뒤 필요한 것만 GRANT 한다.
- `INSERT`는 `name`, `message` 열에만 허용한다. 따라서 앱은 저장할 때 이 두 값만 보낸다.
- 사용자가 입력한 글은 글자 그대로 보여 준다(`textContent` 사용, `innerHTML`에 넣지 않기).
- [남기기] 버튼은 목록을 불러온 뒤와 저장이 끝난 뒤에만 눌리게 한다(중복 저장 방지).

## 확인

자동 테스트가 없다. STEPS.md 4단계와 PRD.md §9의 항목을 하나씩 확인한다.

- **실제 DB를 쓴다.** 시험으로 저장한 글은 모두에게 보이고 앱에서 지울 수 없다. 시험 뒤에는 입력 칸을 비우고, 삭제는 대상을 보여 주고 허락받은 다음에 한다.
- **권한 시험:** 공개 키로 REST API(`/rest/v1/guestbook`)에 `PATCH`, `DELETE`를 `?id=eq.-1`로 보낸다. 실제 글을 건드리지 않고 거절(`42501`)되는지 볼 수 있다.
- **보안 점검:** 2026-12-05 기준 `public.rls_auto_enable()` 실행 권한 경고가 있다. 이 앱에서 만든 함수가 아니다.

## Git

- 원격 `origin`은 공개 저장소다. 커밋과 올리기(push)는 요청받았을 때 한다.
