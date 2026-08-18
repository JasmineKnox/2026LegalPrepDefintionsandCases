# Legal EA: Casefile — Version 2

A static GitHub Pages study game for **Queensland Year 12 Legal Studies External Assessment preparation**.

## What Version 2 adds

Version 2 keeps every Version 1 mode and adds a **Choose your quiz** area with three write-in retrieval modes:

- **Name the Term** — students read a definition and type the legal term, instrument or institution.
- **Describe the Term** — students receive the term and explain what it means in their own words.
- **Case Law Drill** — students receive a case name and explain what the case established and why it matters.

Each written quiz can run as **10 random questions** or **Study all**. The current bank contains **31 legal terms** and **26 source-grounded cases**.

Free-text feedback is deliberately transparent: it is a **browser-based keyword coach, not AI and not a formal marker**. It detects core legal ideas, identifies ideas that may be missing, and then shows a model response for comparison. This keeps the site completely static and free to host on GitHub Pages.

## Existing modes retained

- **Rapid Recall** — 10 random multiple-choice questions with misconception feedback and a Legal Studies precision upgrade.
- **Sort the Case File** — three interactive sorts: rights/instruments, institutions/roles, and Analyse vs Evaluate.
- **Treaty Process** — reorder the Australian treaty pathway, use hints, then complete legal-myth checks.
- **EA Boss Battle** — a fictional Port Calder unseen-stimulus simulation covering nature and scope, viewpoints/consequences, evidence, legal alternatives, criteria, recommendation and implication.
- **Progress dashboard** — browser-local XP, rank, streak and first-try mastery by topic.

## Curriculum alignment

Built against **QCAA Legal Studies 2025 v1.3 General senior syllabus (January 2026)**. The external assessment relates to **Unit 4 Topic 1: Human rights** and **Unit 4 Topic 3: Human rights in Australian contexts**, assessing Objectives **1, 3 and 4**.

The 2025 QCAA external assessment and marking guide are used as practice models for short-response and stimulus-based analysis/evaluation. See `SOURCE_MAP.md` for the content basis used in the game.

## Updating the existing GitHub repository

If Version 1 is already live, you do **not** need a new repository.

1. Unzip the Version 2 package.
2. In the existing GitHub repository, choose **Add file → Upload files**.
3. Upload the **contents** of the unzipped folder to the repository root, including the `data` and `assets` folders.
4. When GitHub shows files with the same names, keep the Version 2 files so they replace the old versions.
5. Commit the changes to `main`.
6. GitHub Pages should redeploy automatically. Allow a minute or two, then refresh the public site.

The browser storage key is intentionally unchanged from Version 1, so a student using the **same browser/device and the same site URL** should keep their existing local XP/progress after the update.

## New GitHub Pages setup

For a new repository:

1. Create a GitHub repository.
2. Upload the **contents of this folder** to the repository root. The root should contain `index.html`, `styles.css`, `app.js`, `README.md`, `SOURCE_MAP.md`, plus the `data` and `assets` folders.
3. Commit the files.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select `main` and `/ (root)`, then save.

No build tools, npm packages, database, API key or student accounts are required.

## Local testing

Because the question bank is loaded from JSON, opening `index.html` directly may be blocked by browser security. Run a local server from the folder instead:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Editing the written quiz banks

All content is in `data/game-data.json` under `writtenQuizzes`.

### Terms

Each term contains:

- `term` and accepted `aliases`
- `definition` for the definition → term quiz
- `groups` of core ideas used by the browser feedback coach
- `model` response shown after checking

### Cases

Each case contains:

- `case`
- `topic`
- `groups` of source-grounded ideas used for feedback
- `model` significance summary

When adding a case, verify the legal proposition against an authoritative or school-approved source first. Do not add a case merely because its name appears in a worksheet if the required legal effect has not been verified.

## Progress/privacy

Progress is stored only in the student's browser using `localStorage`. Version 2 does **not** collect names, accounts, analytics or written student responses on a server.

Students can reset device-local progress from the Progress dashboard.

## Source basis

- QCAA, *Legal Studies 2025 v1.3 General senior syllabus*, January 2026.
- QCAA, *External assessment 2025 — Legal Studies question and response book*.
- QCAA, *Legal Studies marking guide and response — External assessment 2025*.
- Mrs Knox EA preparation workbook and Week 1–3 EA materials.
- Mrs Knox treaty-making, parliamentary human-rights scrutiny, Commonwealth power/limits and Chapter III EA preparation resources.

QCAA materials used as source material are subject to the licence stated in the source documents. This game is an independent classroom study resource and is **not an official QCAA product**.

---

**Created by Mrs Knox**
