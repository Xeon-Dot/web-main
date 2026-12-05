# Xeon 소개 사이트 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** xeon.kr에 띄울 Xeon(Nergis의 Home Lab) 소개 단일 페이지를 Astro 정적 사이트로 만든다.

**Architecture:** Astro minimal 프로젝트를 저장소 루트에 구성하고, 모든 콘텐츠(서버 2대, 서비스 10개)를 `src/pages/index.astro` 프론트매터의 배열에 담아 `.map`으로 렌더링한다. 결과물은 순수 정적 `dist/`.

**Tech Stack:** Astro (정적 출력), 의존성은 `astro` 하나.

**Spec:** `docs/superpowers/specs/2026-12-05-xeon-intro-site-design.md`

## Global Constraints

- 저장소 루트 = 사이트 루트 (사이트를 `site/` 등 하위 폴더에 두지 않는다)
- 콘텐츠는 전부 한국어
- 다크 테마: 배경 `#0a0e14` 계열, 포인트 컬러 시안(`#22d3ee` 계열)
- 하드웨어 2대 / 서비스 10개는 예시 데이터 — 사용자가 직접 교체할 자리
- 의존성 추가 금지 (astro 외)
- 서비스 카드 링크는 `#` 플레이스홀더

## Review Focus

- 모바일 폭(~375px)에서 카드 grid가 깨지지 않고 1열로 내려가는지 → Task 2 빌드 산출물 grid CSS 확인
- 한국어가 깨지지 않고 출력되는지(charset/UTF-8) → Task 2 grep으로 한국어 문자열 확인
- 이름/설명이 긴 서비스가 카드 레이아웃을 밀어내지 않는지 → `overflow-wrap` 지정
- 빌드 산출물이 완전 정적(`dist/index.html`에 모든 콘텐츠 포함, JS 0바이트)인지 → Task 2 확인 단계
- 서버 카드가 정확히 2개, 서비스 카드가 정확히 10개 렌더링되는지 → Task 2 grep 카운트

---

### Task 1: Astro minimal 프로젝트 구성

**Files:**

- Create: `package.json`
- Create: `astro.config.mjs`
- Create: `src/pages/index.astro` (빈 골격만)
- Create: `src/env.d.ts`

**Interfaces:**

- Consumes: 없음
- Produces: `npm run dev` / `npm run build`가 동작하는 Astro 프로젝트. Task 2는 `src/pages/index.astro`를 덮어쓴다.

- [ ] **Step 1: 패키지 초기화 및 astro 설치**

`npm create astro`는 대화형 프롬프트가 있어 비확성 폴더(README, LICENSE 존재)에서 불확실하므로 수동으로 최소 파일을 만든다:

`package.json`:

```json
{
  "name": "xeon-kr-web",
  "type": "module",
  "scripts": { "dev": "astro dev", "build": "astro build", "preview": "astro preview" },
  "dependencies": { "astro": "^5" }
}
```

`astro.config.mjs`:

```js
import { defineConfig } from "astro/config";
export default defineConfig({ site: "https://xeon.kr" });
```

`src/env.d.ts`:

```ts
/// <reference types="astro/client" />
```

`src/pages/index.astro` 골격:

```astro
---
---
<html lang="ko"><head><meta charset="utf-8"><title>Xeon</title></head><body></body></html>
```

그리고 `npm install`.

- [ ] **Step 2: 빌드 검증**

Run: `npm run build`
Expected: exit 0, `dist/index.html` 생성.

- [ ] **Step 3: Commit**

```bash
git add package.json package-lock.json astro.config.mjs src/ .gitignore
git commit -m "feat: astro minimal scaffold"
```

(`.gitignore`에 `node_modules`, `dist`가 없으면 추가한다.)

---

### Task 2: 소개 페이지 구현

**Files:**

- Create: `src/data/lab.json`
- Modify: `src/pages/index.astro` (전체 작성)

**Interfaces:**

- Consumes: Task 1의 빌드 파이프라인
- Produces: 완성된 단일 페이지. 사용자가 수정하는 곳은 `src/data/lab.json` 하나뿐.

- [ ] **Step 1: 데이터 파일 작성**

`src/data/lab.json` — 사용자가 직접 수정하는 유일한 콘텐츠 파일:

```json
{
  "servers": [
    {
      "name": "XEON-01",
      "role": "메인 서버 · 가상화",
      "cpu": "Intel Xeon E5-2680 v4 (14C)",
      "ram": "64GB DDR4 ECC",
      "storage": "4TB (ZFS RAID-Z)",
      "os": "Proxmox VE"
    },
    {
      "name": "XEON-02",
      "role": "NAS · 백업",
      "cpu": "Intel Xeon E3-1230 v6 (4C)",
      "ram": "32GB DDR4 ECC",
      "storage": "24TB (RAID-Z2)",
      "os": "TrueNAS"
    }
  ],
  "services": [
    { "name": "Nextcloud", "desc": "개인 클라우드 스토리지" },
    { "name": "Jellyfin", "desc": "미디어 서버" },
    { "name": "Pi-hole", "desc": "네트워크 전체 광고 차단" },
    { "name": "Home Assistant", "desc": "홈 오토메이션" },
    { "name": "Gitea", "desc": "셀프호스팅 Git" },
    { "name": "Immich", "desc": "사진 백업 · 관리" },
    { "name": "Vaultwarden", "desc": "비밀번호 관리자" },
    { "name": "Grafana", "desc": "랩 모니터링 대시보드" },
    { "name": "Uptime Kuma", "desc": "서비스 가동률 모니터링" },
    { "name": "Nginx Proxy Manager", "desc": "리버스 프록시 관리" }
  ]
}
```

- [ ] **Step 2: 페이지 작성**

`src/pages/index.astro`에서 `import lab from '../data/lab.json';` 후 `lab.servers`, `lab.services`를 `.map`으로 렌더링한다(Vite가 JSON import를 기본 지원, 추가 설정 불필요).

섹션: `<header>` 히어로(사이트명 "Xeon", 부제 "Nergis의 Home Lab", 한 줄 소개 "두 대의 서버로 직접 운영하는 개인 인프라 랩." + 상태 배지 "Since 2026 · xeon.kr"), `#hardware`(서버 카드 grid, `servers.map`), `#services`(10개 카드 grid, `services.map`, 링크 `#`), `<footer>`(© 2026 Nergis · xeon.kr). 스타일은 scoped CSS, grid `repeat(auto-fit, minmax(260px, 1fr))`, 카드에 `overflow-wrap: anywhere` — Review Focus의 모바일/긴 문자열 항목이 여기서 처리된다.

- [ ] **Step 3: 빌드 및 산출물 자체검증**

Run: `npm run build`
Expected: exit 0. 그리고 `dist/index.html`에서:

- `XEON-01` 1회, `XEON-02` 1회 (서버 2개 확인)
- 서비스 카드 개수: `class="service-card"`(또는 그에 대응하는 클래스명) 10회
- `Nergis의 Home Lab` 문자열 존재 (한국어 깨짐 확인)
- `<script` 태그 0개 (완전 정적 확인)

- [ ] **Step 4: Commit**

```bash
git add src/data/lab.json src/pages/index.astro
git commit -m "feat: xeon homelab intro page"
```
