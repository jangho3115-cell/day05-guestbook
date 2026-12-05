# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트

우리 반 수강생이 수업 소감을 남기는 방명록 웹앱. 문서와 화면 문구는 한국어로 쓴다.

- [PRD.md](PRD.md): 요구사항의 기준. 기능, 데이터, 권한, 완료 기준, 만들지 않는 것(§3), 제안한 값과 남은 결정(§10)
- [STEPS.md](STEPS.md): 만드는 순서. 뼈대 → 기능 → 디자인 → 점검 4단계이며, 각 단계의 "확인"을 통과한 뒤 다음으로 넘어간다. 끝낸 항목은 체크한다.

앱 코드(`index.html`)는 아직 없을 수 있다. 어디까지 했는지는 STEPS.md의 체크 상태와 실제 파일, DB를 함께 보고 판단한다.

## 실행과 확인

빌드, 린트, 테스트 도구와 패키지 관리자가 없다. 브라우저에서 파일을 직접 열어 확인한다.

```powershell
Start-Process .\index.html
```

검증은 STEPS.md 4단계와 PRD.md §9의 항목을 손으로 하나씩 확인한다.

## 구조

- **앱:** HTML·CSS·JS를 모두 담은 `index.html` 파일 하나. 파일을 나누거나 빌드 과정을 추가하지 않는다.
- **서버:** 따로 없다. 브라우저가 Supabase에 직접 접속한다.
- **DB:** Supabase 프로젝트 `jangho3115-Vibe coding day5` (ID `ycgjoclggfqsxowyntax`)의 `public.guestbook`. 테이블과 권한 설정은 Supabase 커넥터(MCP)로 한다.

브라우저 코드와 공개 키는 누구나 볼 수 있으므로, **보안과 입력 제한은 DB가 책임진다.** 화면의 검사는 안내용이다. 규칙을 바꿀 때는 `index.html`, DB, PRD.md를 함께 맞춘다.

## 지켜야 할 것

- `index.html`에는 프로젝트 URL과 공개 키(publishable)만 넣는다. 비밀 키(secret, service_role)는 어떤 파일에도 쓰지 않는다.
- `guestbook`은 RLS를 켜고, 누구나 읽기·쓰기만 할 수 있게 한다. 고치기·지우기 권한과 정책은 만들지 않는다.
- 새 테이블에 기본으로 붙는 권한이 있을 수 있으므로, 먼저 모두 거둔(REVOKE) 뒤 필요한 것만 GRANT 한다.
- `INSERT`는 `name`, `message` 열에만 허용한다. 따라서 앱은 저장할 때 이 두 값만 보낸다.
- 사용자가 입력한 글은 글자 그대로 보여 준다(`textContent` 사용, `innerHTML`에 넣지 않기).
- 빈 칸(공백·줄바꿈만 있는 경우 포함)은 화면과 DB 양쪽에서 막는다.
