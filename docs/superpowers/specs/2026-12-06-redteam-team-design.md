# Red Team 팀원 소개 섹션 — 설계

2026-12-06

## 의도

`/redteam` 페이지에 팀원을 소개해, 프로젝트 이전에 "누가 하는 일인지"를 보여준다.
방문자는 각 팀원의 웹사이트/GitHub/X로 바로 이동할 수 있다.

## 목표

- `/redteam`의 `$ FOCUS`와 `$ PROJECTS` 사이에 `$ TEAM` 섹션 추가.
- 팀원 2명: Nergis(팀장), Kalpha(팀원). 역할과 링크만 표시.
- 기존 카드/그리드/타이포 스타일 유지, 모바일 1열.

## 비목표

- 경력·소개 문장·이메일 — 주어진 정보(역할·링크)만 넣는다.
- 프로필 사진은 GitHub 아바타(`github.com/<user>.png`)를 내려받아 `public/avatars/`에
  자체 호스팅한다(런타임 외부 요청 없음).
- 홈 페이지 변경, 별도 JSON 데이터 파일.

## 안티골

- 링크가 새 탭에서 열리지 않거나 `noopener` 누락.
- 팀원 카드가 프로젝트 카드와 구분되지 않아 어떤 게 사람인지 헷갈리는 구성.

## 접근

1. **별도 페이지(`/team`)** — 인원이 2명뿐이라 과하다.
2. **(채택) `/redteam` 안 섹션** — 기존 페이지 흐름에 붙이고 카드 스타일을 재사용. 변경 파일 2개.

## 어떻게

- `src/pages/redteam.astro`: 프론트매터 `members` 상수 + FOCUS 다음, PROJECTS 앞에 `<section id="team">`.
  카드는 `<article class="card member-card">` — 이름(`h3.name`), 역할(`p.role`), 링크 목록(`ul.member-links`).
  각 링크 `target="_blank" rel="noopener noreferrer"`.
- 그리드 빈칸 문구: `data-filler="함께할 팀원을 찾고 있습니다."` (2명이라 3열 화면에서 한 칸 빔).
- `src/styles/global.css`: `.member-card .name`, `.member-card .role`, `.member-links` 등 약 10줄.
- 데이터:
  - Nergis — 팀장 — Web `https://nergis.dev`, GitHub `https://github.com/Nergis0318`, X `https://x.com/Dev_Nergis`
  - Kalpha — 팀원 — Web `https://kalpha.kr`, GitHub `https://github.com/gguatit`
