# Red Team 팀원 섹션 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `/redteam`의 FOCUS와 PROJECTS 사이에 팀원 2명 소개 섹션을 추가한다.

**Architecture:** 기존 페이지에 섹션 하나와 프론트매터 상수, 카드용 CSS 약 10줄만 추가한다. 컴포넌트·데이터 파일은 만들지 않는다.

**Tech Stack:** Astro 7, `src/styles/global.css`, Vite+ (`vp run build`).

**Spec:** `docs/superpowers/specs/2026-12-06-redteam-team-design.md`

## Global Constraints

- 문구는 한국어, 링크는 새 탭 + `rel="noopener noreferrer"`.
- 새 의존성·JSON 파일 없음. 테스트 스위트 없음 — 게이트는 `vp run build` + `dist/` 확인.
- 홈 페이지와 기존 섹션은 변경하지 않는다.
- `dist/`, `.astro/`, `package.json` override 수정 금지.

## Review Focus

- 360px에서 팀원 카드가 1열로 쌓이고 링크가 넘치지 않는가.
- 3열 화면에서 팀원 그리드 빈칸이 다른 섹션과 같은 방식으로 채워지는가.
- Nergis의 X 링크가 다른 링크와 같은 스타일/동작을 갖는가.

---

### Task 1: TEAM 섹션 추가

**Files:**

- Modify: `src/pages/redteam.astro` (프론트매터 상수 + FOCUS/PROJECTS 사이 섹션)
- Modify: `src/styles/global.css` (파일 끝에 member 카드 스타일)

**Interfaces:**

- Consumes: 기존 `.grid`, `.card`, `GridFiller`.
- Produces: `/redteam`에 `#team` 섹션.

- [ ] **Step 1: `src/styles/global.css` 끝에 추가**

```css
.member-card .name {
  margin: 0;
  font-family: "JetBrains Mono Variable", ui-monospace, SFMono-Regular, Consolas, monospace;
  font-size: 18px;
  color: #f8fafc;
}
.member-card .role {
  margin: 4px 0 16px;
  font-size: 13px;
  color: #94a3b8;
}
.member-links {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin: 0;
  padding: 0;
  list-style: none;
  font-size: 13px;
}
.member-links a {
  color: #94a3b8;
}
.member-links a:hover {
  color: #aaf;
}
```

- [ ] **Step 2: `redteam.astro` 프론트매터에 `members` 추가**

```ts
const members = [
  {
    name: "Nergis",
    role: "팀장",
    links: [
      { label: "Web", url: "https://nergis.dev" },
      { label: "GitHub", url: "https://github.com/Nergis0318" },
      { label: "X", url: "https://x.com/Dev_Nergis" },
    ],
  },
  {
    name: "Kalpha",
    role: "팀원",
    links: [
      { label: "Web", url: "https://kalpha.kr" },
      { label: "GitHub", url: "https://github.com/gguatit" },
    ],
  },
];
```

- [ ] **Step 3: FOCUS 섹션 닫힌 뒤, PROJECTS 섹션 앞에 삽입**

```astro
<section id="team" aria-labelledby="team-title">
    <h2 id="team-title">TEAM</h2>
    <div class="grid" data-filler="함께할 팀원을 찾고 있습니다.">
        {members.map((member) => (
            <article class="card member-card">
                <h3 class="name">{member.name}</h3>
                <p class="role">{member.role}</p>
                <ul class="member-links">
                    {member.links.map((link) => (
                        <li>
                            <a
                                href={link.url}
                                target="_blank"
                                rel="noopener noreferrer"
                            >
                                {link.label}
                            </a>
                        </li>
                    ))}
                </ul>
            </article>
        ))}
    </div>
</section>
```

- [ ] **Step 4: 빌드 + 산출물 확인**

Run: `vp run build`
Expected: 성공, `dist/redteam/index.html`에:

Run: PowerShell로 다음 카운트 확인

- `class="card member-card"` = 2
- `href="https://nergis.dev"` = 1
- `href="https://kalpha.kr"` = 1
- `href="https://x.com/Dev_Nergis"` = 1
- `data-filler="함께할 팀원을 찾고 있습니다."` = 1
- 섹션 순서: `id="focus"` < `id="team"` < `id="projects"`

Expected: 모두 일치.

- [ ] **Step 5: 좁은 화면 확인 (개발 서버)**

Run: `vp run dev` (백그라운드), `http://localhost:4321/redteam`을 360px로 열기
Expected: 팀원 카드 1열, 링크 3개가 줄바꿈되어도 가로 스크롤 없음. 서버 종료.

- [ ] **Step 6: Commit**

```bash
git add src/pages/redteam.astro src/styles/global.css docs/superpowers/specs/2026-12-06-redteam-team-design.md docs/superpowers/plans/2026-12-06-redteam-team-section.md
git commit -m "feat: add team members section to red team page"
```
