# AGENTS.md

Xeon(Nergis의 Home Lab) 소개 사이트 — Astro 정적 단일 페이지, 한국어 콘텐츠.
설계/계획: `docs/superpowers/specs/2026-12-05-xeon-intro-site-design.md`, `docs/superpowers/plans/2026-12-05-xeon-intro-site.md`

## Commands

- `vp install` — 의존성 설치. 패키지 매니저는 **pnpm**(`pnpm-lock.yaml`); `npm install`을 쓰지 말 것.
- `vp run dev` — 개발 서버 (`astro dev` 스크립트 실행). `vp dev`는 빌트인 Vite dev라 이 프로젝트에선 쓰지 않는다. 스크립트는 항상 `vp run <script>`로 실행.
- `vp run build` — **유일한 검증 게이트**. 테스트 스위트는 없다 (`vp test` 대신 빌드 + 산출물 확인).
- `vp check` — oxlint/oxfmt/tsc. 커밋 훅(`vite.config.ts`의 `staged`)이 staged 파일에 `vp check --fix`를 자동 실행하며 파일을 수정할 수 있다.
- 빌드 후 `dist/index.html` 확인: 카드 수가 `lab.json`의 servers/services 항목 수와 일치, `<script` 1개(그리드 빈칸 채움), 한국어 문자열 정상, 외부 CDN 참조 0개.

## Content editing

- 홈 데이터는 `src/data/lab.json`, Red Team 데이터는 `src/data/redteam.json`만 수정한다 (페이지가 import함). 이 파일들이 사용자가 직접 채우는 곳.
- 페이지 본문·카피는 `src/pages/*.astro`, 공통 head·nav·footer는 `src/layouts/Base.astro`, 스타일은 `src/styles/global.css`(전역 CSS, `Base.astro` 프론트매터에서 import). scoped style이 아니므로 JS로 만든 요소도 스타일이 적용된다.
- 서비스 카드는 `lab.json`의 `url` 필드로 링크됨 (새 탭 + `noopener`). `url`이 없으면 `#`.
- 그리드의 남는 마지막 줄 칸은 `src/components/GridFiller.astro`가 런타임에 빈 카드(`.grid-filler`)로 채운다 — 열 수가 가변이라 서버에서 계산할 수 없음. 이 스크립트를 지우면 레이아웃에 빈틈이 생긴다.
- 스타일을 다시 `<style>`(scoped)로 되돌리면 JS 생성 요소(`.grid-filler`)에 스타일이 안 붙는다 — 그때는 `:global()`이 필요했던 과거 버그 참고.

## Conventions

- 사이트 문구는 한국어 유지.
- 브랜드: 대표색 `#aaf`, 배경 `#0a0e14`. 본문 Pretendard GOV, 모노 요소(h1·서버명·스펙 라벨·nav 워드마크) JetBrains Mono.
- 폰트는 npm 패키지로 자체 호스팅(`pretendard-gov`, `@fontsource-variable/jetbrains-mono`, `index.astro` 프론트매터에서 CSS import) — CDN 링크를 다시 추가하지 말 것.
- 단일 정적 페이지이므로 새 의존성 추가는 신중히.

## Generated — 수정하지 말 것

- `dist/`, `.astro/`, `.vite-hooks/` — 빌드/도구 생성물.
- `package.json`의 `vite` override(`npm:@voidzero-dev/vite-plus-core`)는 Vite+ 툴체인 연결부 — 임의로 바꾸지 말 것.

<!--VITE PLUS START-->

# Using Vite+, the Unified Toolchain for the Web

This project is using Vite+, a unified toolchain built on top of Vite, Rolldown, Vitest, tsdown, Oxlint, Oxfmt, and Vite Task. Vite+ wraps runtime management, package management, and frontend tooling in a single global CLI called `vp`. Vite+ is distinct from Vite, and it invokes Vite through `vp dev` and `vp build`. Run `vp help` to print a list of commands and `vp <command> --help` for information about a specific command.

Docs are local at `node_modules/vite-plus/docs` or online at https://viteplus.dev/guide/.

## Built-in Commands vs Scripts

`vp <name>` runs a built-in command. `vp run <name>` runs a `package.json` script or a `vite.config.ts` task. Scripts cannot overwrite built-ins, so `vp dev` and `vp run dev` may do different things. Check `package.json` and `vite.config.ts` first, and run `vp run <name>` when the project defines a script or task with that name.

## Running Scripts

Run TypeScript and JavaScript files with `vpx <file>`, for example `vpx ./scripts/seed.ts --dry-run`. It handles enums, decorators, JSX, and tsconfig `paths`, so do not add `tsx` or `ts-node` to run scripts. `vpx --watch <file>` reruns the file when a file it uses changes, in place of `tsx watch`. `vp node <file>` runs plain Node.js.

## Tool Versions

Run `vp toolchain` to show versions and relationships in the active Vite+
release. Add a tool name to select part of the graph. For example, run
`vp toolchain vite`. Use `--global` to ignore the local `vite-plus` package. Use
`vp why <package>` to show the package-manager dependency graph.

## Review Checklist

- [ ] Run `vp install` after pulling remote changes and before getting started.
- [ ] Run `vp check` and `vp test` to format, lint, type check and test changes.
- [ ] Check if there are `vite.config.ts` tasks or `package.json` scripts necessary for validation, run via `vp run <script>`.
- [ ] If setup, runtime, or package-manager behavior looks wrong, run `vp env doctor` and include its output when asking for help.

<!--VITE PLUS END-->
