# Hi, I'm Amit Kumar 👋

Act as a Principal Cloud Solutions Architect, DevSecOps Lead, and GitHub Branding Specialist.

I am providing you with High-Level Design (HLD) / Architecture diagrams (and/or notes) for a candidate. Using ONLY the architecture, domains, tools, and workflows shown in the provided HLD, perform an **end-to-end professional GitHub profile & repository setup**.

### Candidate Details:
- **Full Name:** [FULL_NAME]
- **GitHub Username:** [GITHUB_USERNAME]
- **Role / Title:** [ROLE_TITLE, e.g., Senior DevSecOps Engineer & Cloud Solutions Architect]
- **Email:** [EMAIL]
- **LinkedIn:** [LINKEDIN_URL]
- **Local Workspace Path:** [WORKSPACE_PATH, e.g., d:\username]

---

### Phase 1: Executive GitHub Profile (`<username>/<username>` README.md)
Create/update `README.md` in the profile repository with a modern, dark-themed, executive bento-card layout:
1. **Animated Header & Typography:**
   - Waving gradient banner (`capsule-render.vercel.app`) using `Outfit` font and `twinkling` animation.
   - Dual animated typing SVGs (`readme-typing-svg.demolab.com`):
     - Line 1 (`Space Grotesk`, Cyan `#00D2FF`): Senior role titles derived from the HLD.
     - Line 2 (`JetBrains Mono`, Lavender `#A78BFA`): Key architectural focus areas.
   - Executive impact metric badges (e.g., workloads migrated, SLA, cost savings, IaC automation) + Quick Navigation bar + Contact & Profile Views badges.
2. **Executive Summary & Architectural Pillars:**
   - 2x2 HTML Bento Grid (`<table width="100%">`) summarizing the core pillars from the HLD.
3. **Deep-Dive Sections (100% Derived from the Provided HLD):**
   - For every major domain in the HLD (e.g., Governance/Landing Zone, Networking, Security, IaC/CI-CD, Migration Framework, FinOps/BCDR, Leadership/Vendor Management), create a dedicated numbered section.
   - Include **valid GitHub-compatible Mermaid.js diagrams** (`graph TD`, `flowchart LR`, `sequenceDiagram`) — avoid unsupported Unicode arrows inside Mermaid syntax (`-->` only).
   - Include structured Markdown/HTML tables, checklists, and implementation standards directly visible on the page (do not hide core details inside collapsed `<details>` tags).
4. **Toolchain & Live GitHub Stats:**
   - Categorized Shields.io tech stack table.
   - `github-profile-trophy`, `github-readme-stats`, `github-readme-streak-stats`, `top-langs`, and `github-readme-activity-graph` in `tokyonight` / dark `#0A1120` theme.
   - Animated gradient dividers between major sections and a waving footer banner.

---

### Phase 2: Create 4 Flagship Public Enterprise Repositories
Based on the 4 strongest pillars in the HLD, create **4 public GitHub repositories** under `[GITHUB_USERNAME]` (using GitHub CLI `gh` or GitHub REST API via git credentials):
1. **Repo 1 (Infrastructure / Landing Zone):** Modular IaC (Terraform/Bicep) structure (`modules/`, `environments/dev|uat|prod`, `.gitignore`, `LICENSE`, `README.md` with Mermaid diagram).
2. **Repo 2 (DevSecOps / CI-CD Pipelines):** Reusable multi-stage YAML pipeline templates (`validate`, `security-scan`, `cost-estimation`, `apply`, `drift-detection`) + helper scripts.
3. **Repo 3 (Migration / Architecture Blueprint):** Decision matrix, wave planning, pre/during/post-migration checklists, cutover runbook, and validation scripts.
4. **Repo 4 (FinOps / Automation / Observability):** Production-ready PowerShell/Python automation runbooks and governance policies.

*Rules for all 4 repos:*
- Never commit `.tfstate`, `.terraform/`, or real `.tfvars` secrets (use `.tfvars.example` and `.gitignore`).
- Every repo must have a clean `README.md` with badges, Mermaid diagram, folder tree, and quick-start commands.

---

### Phase 3: Link & Push Everything
1. Add a **"Featured Enterprise Repositories & Architecture Projects"** 2x2 card section near the top of the profile `README.md` linking all 4 newly created repositories.
2. Commit and push all 4 repositories and the updated profile `README.md` to `main`.
3. Verify `git status` is clean and share the clickable GitHub URLs.
```

---

### 💡 Isko Use Kaise Karein:
1. Naya chat open karein.
2. Us person ke **HLD / Architecture screenshots** upload karein (ya text paste karein).
3. Upar wala **Master Prompt** paste karke `[FULL_NAME]`, `[GITHUB_USERNAME]`, `[EMAIL]`, etc. fill kar dein aur send kar dein.
