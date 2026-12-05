# Red Team 소개 페이지 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** xeon.kr에 Xeon-Security 레드팀 소개 페이지 `/redteam`을 추가한다.

**Architecture:** 정적 Astro 페이지 하나. 홈과 공유해야 하는 nav와 그리드 빈칸 채우기 스크립트만 컴포넌트로 추출하고, 페이지별 head/footer와 콘텐츠는 각 페이지에 둔다. 스타일은 기존 `global.css` 클래스 재사용 + `#f87171` 포인트 컬러 소량 추가.

**Tech Stack:** Astro 7, 순수 CSS (`src/styles/global.css`), Vite+ (`vp run build`).

**Spec:** `docs/superpowers/specs/2026-12-05-redteam-page-design.md`

## Global Constraints

- 문구는 한국어. 브랜드 배경 `#0a0e14`, 기본 포인트 `#aaf`, Red Team 포인트 `#f87171`.
- 폰트는 기존 npm 패키지 그대로. CDN 링크 추가 금지.
- 새 의존성 추가 금지. 테스트 스위트 없음 — 검증 게이트는 `vp run build` + `dist/` 산출물 확인.
- 페이지 간 공유 마크업은 컴포넌트로, 콘텐츠 데이터는 각 페이지 프론트매터 상수.
- `dist/`, `.astro/`, `package.json` override 수정 금지.
- 카피에 "소유한 환경 또는 명시적 허가를 받은 대상에서만 수행" 범위 문구 포함.

## Review Focus

- 좁은 화면(모바일 360px): nav 링크 3개가 브랜드와 겹치거나 넘치지 않는가.
- 이모지·아이콘 없이도 링크 목적이 분명한가(GitHub SVG는 `aria-hidden`, 텍스트 라벨 유지).
- 외부 링크가 모두 `target="_blank"` + `rel="noopener noreferrer"`인가.
- `/redteam` 직접 진입 시 canonical·OG가 `/redteam`을 가리키는가.
- 빈칸 채우기 스크립트가 두 페이지에서 각각 정확히 1회 실행되는가.

---

### Task 1: nav를 컴포넌트로 추출

**Files:**

- Create: `src/components/SiteNav.astro`
- Modify: `src/pages/index.astro` (nav 블록 42-58행 → 컴포넌트 호출, 프론트매터 import)
- Modify: `src/styles/global.css` (nav 링크 그룹 + 현재 페이지 표시)

**Interfaces:**

- Produces: `<SiteNav active?={"home" | "redteam"} github={string} />` — Task 3에서 `active="redteam"`, `github="https://github.com/Xeon-Security"`로 사용.

- [ ] **Step 1: `src/components/SiteNav.astro` 작성**

기존 nav 마크업(브랜드, GitHub SVG)을 옮기고 링크 3개를 `.nav-links`로 묶는다. `aria-current`는 현재 페이지에만 `page`.

```astro
---
interface Props {
    active?: "home" | "redteam";
    github: string;
}
const { active, github } = Astro.props;
---

<nav aria-label="사이트 메뉴">
    <a href="/" class="brand">Xeon</a>
    <div class="nav-links">
        <a href="/" aria-current={active === "home" ? "page" : undefined}>홈</a>
        <a href="/redteam" aria-current={active === "redteam" ? "page" : undefined}>Red Team</a>
        <a href={github} target="_blank" rel="noopener noreferrer">
            <!-- 기존 index.astro의 GitHub SVG path를 그대로 복사, aria-hidden 유지 -->
            GitHub
        </a>
    </div>
</nav>
```

- [ ] **Step 2: `src/styles/global.css`에 nav 그룹 스타일 추가**

`nav .brand` 규칙 아래에 붙인다.

```css
nav .nav-links {
  display: flex;
  align-items: center;
  gap: 16px;
}
nav a[aria-current="page"] {
  color: #aaf;
}
```

- [ ] **Step 3: `index.astro`를 컴포넌트로 교체**

프론트매터에 `import SiteNav from "../components/SiteNav.astro";` 추가. 42-58행 nav 블록 전체를
`<SiteNav active="home" github="https://github.com/Xeon-Dot" />`로 교체. head/hero/나머지는 건드리지 않는다.

- [ ] **Step 4: 빌드로 확인**

Run: `vp run build`
Expected: 성공. 이후 `dist/index.html`에서:

- `<nav` 1개, `href="/redteam"` 1개, `github.com/Xeon-Dot` 1개
- `aria-current="page"`가 Home 링크에 1개

Run: `Select-String -Path dist/index.html -Pattern 'aria-current="page"','href="/redteam"','github.com/Xeon-Dot' -AllMatches | Measure-Object -Line`
Expected: `Lines : 3` 이상 (각 패턴 1회 이상)

- [ ] **Step 5: Commit**

```bash
git add src/components/SiteNav.astro src/styles/global.css src/pages/index.astro
git commit -m "refactor: extract shared site nav component"
```

---

### Task 2: 그리드 빈칸 채우기 스크립트를 컴포넌트로 추출하고 페이지별 문구 지원

**Files:**

- Create: `src/components/GridFiller.astro`
- Modify: `src/pages/index.astro` (129-157행 인라인 script 제거, 컴포넌트 호출)
- Modify: `src/styles/global.css` — 변경 없음(기존 `.grid-filler` 사용)

**Interfaces:**

- Produces: `<GridFiller />` — 페이지의 모든 `.grid`에 런타임으로 `.card.grid-filler`를 채운다. 각 `.grid`의 `data-filler` 속성이 있으면 그 문구를, 없으면 기존 홈 문구(`더 좋은 self-hosted 서비스를<br />찾고있어요!`)를 사용. Task 3이 `data-filler`로 redteam 문구를 지정.

- [ ] **Step 1: `src/components/GridFiller.astro` 작성**

index.astro의 기존 스크립트를 그대로 옮기되, 문구만 `data-filler`에서 읽는다.

```astro
<script>
    // 마지막 줄의 남는 칸을 빈 카드로 채운다 (열 수는 화면 폭에 따라 달라짐).
    const fillGrid = (grid: HTMLElement) => {
        grid.querySelectorAll(":scope > .grid-filler").forEach((el) => el.remove());
        const cols = getComputedStyle(grid).gridTemplateColumns.split(" ").length;
        const items = grid.querySelectorAll(":scope > .card:not(.grid-filler)").length;
        const missing = (cols - (items % cols)) % cols;
        const text = grid.dataset.filler ?? "더 좋은 self-hosted 서비스를<br />찾고있어요!";
        for (let i = 0; i < missing; i++) {
            const filler = document.createElement("div");
            filler.className = "card grid-filler";
            filler.setAttribute("aria-hidden", "true");
            filler.innerHTML = text;
            grid.appendChild(filler);
        }
    };

    const grids = document.querySelectorAll<HTMLElement>(".grid");
    const syncGrids = () => grids.forEach(fillGrid);
    syncGrids();
    addEventListener("resize", syncGrids);
</script>
```

- [ ] **Step 2: `index.astro`에서 기존 script를 컴포넌트로 교체**

프론트매터에 import 추가, 129-157행 `<script>...</script>` 전체를 `<GridFiller />`로 교체.

- [ ] **Step 3: 빌드로 확인**

Run: `vp run build`
Expected: 성공. `dist/index.html`에:

- `<script` 정확히 1개 (AGENTS.md 규칙)
- 컴포넌트의 스크립트가 번들되어 `grid-filler` 문자열 포함

Run: `(Select-String -Path dist/index.html -Pattern '<script' -AllMatches).Matches.Count`
Expected: `1`

Run: `Select-String -Path dist/index.html -Pattern 'grid-filler' | Measure-Object -Line`
Expected: `Lines : 1` 이상

- [ ] **Step 4: Commit**

```bash
git add src/components/GridFiller.astro src/pages/index.astro
git commit -m "refactor: extract grid filler script with per-page text"
```

---

### Task 3: `/redteam` 페이지와 포인트 컬러

**Files:**

- Create: `src/pages/redteam.astro`
- Modify: `src/styles/global.css` (파일 끝에 `.redteam` 스코프 + 카드 보조 스타일)

**Interfaces:**

- Consumes: `SiteNav` (Task 1), `GridFiller` (Task 2)
- Produces: `/redteam` 정적 페이지.

- [ ] **Step 1: `src/styles/global.css` 끝에 스타일 추가**

```css
.redteam .badge,
.redteam h2 {
  color: #f87171;
}
.redteam .dot {
  background: #f87171;
  box-shadow: 0 0 8px #f87171;
}
.redteam .service-card:hover {
  border-color: #f87171;
}
.project-card .meta {
  font-family: "JetBrains Mono Variable", ui-monospace, SFMono-Regular, Consolas, monospace;
  font-size: 12px;
  color: #64748b;
}
.focus-card h3 {
  margin: 0 0 6px;
  font-family: "JetBrains Mono Variable", ui-monospace, SFMono-Regular, Consolas, monospace;
  font-size: 16px;
  color: #f8fafc;
}
.more {
  margin: 20px 0 0;
  font-size: 14px;
}
.more a {
  color: #aaf;
}
.more a:hover {
  text-decoration: underline;
}
.note {
  margin: 24px 0 0;
  font-size: 12px;
  color: #64748b;
}
```

- [ ] **Step 2: `src/pages/redteam.astro` 작성**

프론트매터 상수: `focus` 4개, `projects` 2개(아래 값 고정). head는 index와 같은 구조에
`title = "Red Team — Xeon Security"`, `description = "Xeon-Security 레드팀 — 모의해킹, 악성코드·메모리 분석, 보안 도구 개발."`,
canonical은 `Astro.url.pathname` 기준(자동으로 `/redteam`), OG title/description/url 동일 값, 이미지는 기존 `/og.jpg` 재사용. `<body class="redteam">`.

콘텐츠(그대로 사용):

- badge: `RED TEAM · Xeon-Security`
- h1: `Red Team`
- tagline: `공격자의 시선으로, 더 단단한 방어를.`
- desc: `Xeon-Security의 레드팀 활동을 기록합니다. 실제 환경을 겨냥한 모의해킹, 악성코드와 메모리 분석, 그리고 그 과정에서 만든 도구를 공개합니다.`
- FOCUS (`data-filler="다음 연구를 준비 중입니다."`):
  - 모의해킹 — 웹·인프라·AD를 실제 공격 시나리오로 점검합니다.
  - 리버싱 · 악성코드 분석 — 바이너리와 메모리에서 동작을 읽어냅니다.
  - 메모리 포렌식 — 프로세스 스냅샷과 덤프로 흔적을 추적합니다.
  - 보안 도구 개발 — 연구를 반복 가능하게 만드는 CLI·GUI 도구를 만듭니다.
- PROJECTS (각 카드 `class="card service-card project-card"`, `target="_blank" rel="noopener noreferrer"`, `data-filler="공개할 도구를 준비 중입니다."`):
  - `ARTEX-ko` / `AI 자율 침투 테스트 프레임워크 ARTEX의 한국어판` / meta `Go · AGPL-3.0` / `https://github.com/Xeon-Security/artex-ko`
  - `XMem` / `Windows 프로세스 메모리 공격·포렌식 연구 플랫폼` / meta `Rust · MIT` / `https://github.com/Xeon-Security/XMem`
- FOCUS 카드는 `<article class="card focus-card"><h3>{name}</h3><p class="desc">{desc}</p></article>` (스타일은 Step 1의 `.focus-card h3`).
- PROJECTS 아래 `.more`: `GitHub에서 모든 프로젝트 보기 →` → `https://github.com/Xeon-Security`
- `.note`: `모든 연구는 소유한 환경 또는 명시적 허가를 받은 대상에서만 수행합니다.`
- footer: index와 동일 (`© 2026 Nergis · xeon.kr`)
- 페이지 끝에 `<GridFiller />`

- [ ] **Step 3: 빌드로 확인**

Run: `vp run build`
Expected: 성공.

Run: `Test-Path dist/redteam/index.html`
Expected: `True`

Run: `Select-String -Path dist/redteam/index.html -Pattern 'canonical" href="https://xeon.kr/redteam','class="card service-card project-card"','class="card focus-card"','data-filler' -AllMatches | Measure-Object -Line`
Expected: `Lines : 4` 이상 (패턴별 1회 이상)

Run: `(Select-String -Path dist/redteam/index.html -Pattern 'href="https://github.com/Xeon-Security' -AllMatches).Matches.Count`
Expected: `3` (프로젝트 2 + CTA 1)

- [ ] **Step 4: 홈 회귀 확인**

Run: `(Select-String -Path dist/index.html -Pattern '<article class="card server-card"' -AllMatches).Matches.Count`
Expected: `3` (lab.json servers 수)

Run: `(Select-String -Path dist/index.html -Pattern '<script' -AllMatches).Matches.Count`
Expected: `1`

Run: `Select-String -Path dist/index.html -Pattern 'cdn\.|googleapis|unpkg'`
Expected: 결과 없음

- [ ] **Step 5: 좁은 화면 확인**

Run: `vp run dev` (백그라운드)
브라우저에서 `http://localhost:4321/redteam`을 360px 폭으로 열어 확인:

- nav의 `홈` / `Red Team` / `GitHub`가 브랜드와 겹치지 않고 한 줄에 들어감
- FOCUS 카드와 PROJECTS 카드가 1열로 쌓이고 가로 스크롤이 생기지 않음
- PROJECTS 링크 2개와 CTA가 모두 새 탭에서 Xeon-Security 저장소로 열림

Expected: 위 3가지 모두 만족. 서버 종료.

- [ ] **Step 6: Commit**

```bash
git add src/pages/redteam.astro src/styles/global.css
git commit -m "feat: add red team page"
```
