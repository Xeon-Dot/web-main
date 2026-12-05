# Red Team 소개 페이지 — 설계

2026-12-05

## 의도

xeon.kr(홈랩 소개 사이트)과 별개로 운영 중인 **Xeon-Security** 조직의 레드팀 활동을 소개한다.
방문자(채용 담당자, 동료 연구자, 프로젝트 사용자)가 "이 팀이 무엇을 하고 무엇을 공개했는지"를
한 페이지에서 파악하고 GitHub로 이동할 수 있게 한다.

근거: GitHub `Xeon-Security` 조직에 공개 저장소 2개 — `artex-ko`(AI 자율 침투 테스트
프레임워크 한국어판, Go, AGPL-3.0), `XMem`(Windows 프로세스 메모리 공격·포렌식 연구
플랫폼, Rust, MIT).

## 목표

- `/redteam` 정적 페이지 추가. 한국어, 기존 다크 테마 그대로.
- 무엇을 하는 팀인지(활동 분야), 공개 프로젝트 2개, GitHub 링크.
- 모든 기기에서 읽히는 반응형 레이아웃(기존 `.grid` 재사용).

## 비목표

- 라이트업/블로그/CTF 기록 등 계속 늘어나는 콘텐츠 시스템 — 지금은 없음.
- 프로젝트 목록을 GitHub API로 자동 동기화 — 정적 수동 기재.
- 관리자 페이지, 다국어, 검색.

## 안티골: 실패로 보는 것

- 홈과 시각적으로 따로 노는 페이지(새 폰트/새 카드 스타일 도입).
- nav 링크가 두 페이지에서 서로 달라지는 드리프트.
- "해킹"을 과장한 카피, 또는 허가 범위를 오해하게 만드는 문구.

## 접근

1. **페이지 하나만 추가, nav/head/footer 복붙** — 가장 작지만 nav 링크를 두 파일에서
   각각 고쳐야 하고 금방 어긋난다.
2. **공통 레이아웃 추출(`src/layouts/Base.astro`)** — head·nav·footer를 한 곳으로. 깔끔하지만
   기존 홈 페이지를 크게 건드리는 리팩터링이라 이번 변경 범위를 넘는다.
3. **(채택) nav만 `src/components/SiteNav.astro`로 추출** — 동기화가 꼭 필요한 부분(nav)만
   공유하고, 페이지별 meta(head)와 footer는 각 페이지에 둔다. 홈 수정은 nav 블록을
   컴포넌트 호출로 바꾸는 정도.

## 어떻게 (확정 사항)

- `src/components/SiteNav.astro`: `Xeon` 브랜드 + 홈/Red Team 링크 + GitHub 링크.
  GitHub 대상은 `/redteam`에서 `Xeon-Security`, 홈에서 기존 `Xeon-Dot` 유지.
- `src/pages/redteam.astro`: `index.astro`와 같은 head 구조(자체 title/description/canonical
  `/redteam`), hero → FOCUS → PROJECTS → GitHub CTA → footer.
- 콘텐츠는 페이지 프론트매터의 상수 배열(활동 4개, 프로젝트 2개)로. 별도 JSON 파일은
  만들지 않는다 — 항목이 2개뿐이고 이 페이지에서만 쓴다.
- 스타일: `global.css`의 `.hero`/`.badge`/`h2`/`.grid`/`.card`/`.service-card` 재사용.
  Red Team 포인트 컬러는 `global.css`에 `.redteam` 스코프 5~6줄만 추가(`#f87171`).
- `index.astro` nav에 `Red Team` 링크 추가.
- 카피에 범위 문구 포함: "소유한 환경 또는 명시적 허가를 받은 대상에서만 수행".

## 텍스트 스케치

```
Xeon            Home  Red Team  GitHub
─────────────────────────────────────
● RED TEAM · Xeon-Security
Red Team
공격자의 시선으로, 더 단단한 방어를.
...

$ FOCUS
[ 모의해킹 ] [ 리버싱·악성코드 ] [ 메모리 포렌식 ] [ 보안 도구 ]

$ PROJECTS
[ ARTEX-ko  Go · AGPL-3.0 ]  [ XMem  Rust · MIT ]
  AI 자율 침투 테스트 …        Windows 메모리 공격·포렌식 …

[ GitHub에서 모든 프로젝트 보기 → ]
```

## 남은 것 (빌더 재량)

- 정확한 문장 다듬기, 활동 분야 4개 항목의 최종 이름.
- 프로젝트 카드에 표시할 메타(언어·라이선스·토픽) 범위.
- OG 이미지는 기존 `/og.jpg` 재사용 여부.
