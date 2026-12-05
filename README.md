# xeon.kr

Xeon(Nergis)의 Home Lab 소개 사이트. Astro 정적 2페이지(홈 / Red Team), 한국어 콘텐츠.
작업 규칙과 구조는 [AGENTS.md](AGENTS.md)를 따른다.

## Commands

- `vp install` — 의존성 설치 (pnpm).
- `vp run dev` — 개발 서버.
- `vp run build` — 정적 사이트 빌드. 출력은 `dist/`.
- `vp check` — lint / format / type check.

## Content

- 서버·서비스 데이터: `src/data/lab.json`
- Red Team 데이터: `src/data/redteam.json`
- 홈: `src/pages/index.astro`
- Red Team: `src/pages/redteam.astro`
- 공통 head·nav·footer: `src/layouts/Base.astro`
- 스타일: `src/styles/global.css`

## Deploy

`vp run build`가 만든 `dist/` 폴더를 `https://xeon.kr` 웹 루트에 올린다.
빌드에는 devDependencies가 필요하다 — `pnpm install --prod`로는 빌드되지 않는다.
호스트와 자동 배포 설정은 이 저장소에 없다. 새 호스트를 붙이면 빌드 명령(`vp run build`)과
출력 폴더(`dist/`)를 여기에 기록한다.
