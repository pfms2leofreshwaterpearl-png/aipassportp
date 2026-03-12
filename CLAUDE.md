# CLAUDE.md — AI Passport Glossary (AIパスポート 用語解説辞典)

## Project Overview

This is a single-file static web application providing an interactive glossary and study guide for AI terminology, targeting the "AI Passport" (生成AIパスポート) certification curriculum. All content, styling, and logic live in one file: `index.html`.

**Language:** Japanese (content) / HTML + CSS + Vanilla JavaScript (code)
**Type:** Static web app — zero dependencies, no build step, no backend
**Deployment:** Serve `index.html` from any static host (GitHub Pages, Netlify, Vercel, Nginx, etc.)

---

## Repository Structure

```
/
└── index.html    # The entire application (~3,200 lines, ~190 KB)
```

There is no package.json, build tool, test runner, or backend. Everything is self-contained.

---

## index.html Internal Structure

The file is divided into three sections in order:

### 1. CSS (lines ~7–556)
Embedded inside `<style>` in `<head>`. Key sections:
- Reset / global rules
- Layout: `.container`, `.header`
- Search bar: `.search-container`, `.search-input`
- Filter tabs: `.filter-tabs`, `.filter-btn`
- Chapter sections: `.chapter-section`, `.chapter-header`
- Term cards: `.term-card`, `.term-header`, `.term-details`, `.detail-section`, `.example-box`, `.related-terms`
- Quiz: `.quiz-question`, `.quiz-options`, `.answer-section`
- Responsive media queries
- Per-chapter color theming via inline CSS variables (`--chapter-color`, `--chapter-color-light`, `--tab-color`)

### 2. HTML Body (lines ~558–3,100+)
- **Header**: Title + subtitle
- **Search bar**: `<input id="searchInput">`
- **Filter tabs**: `<div class="filter-tabs">` — one button per chapter + "全て" (All)
- **Stats bar**: Displays total terms, quiz questions, chapter count
- **Chapter sections** (7 total): `<div class="chapter-section" data-chapter="N">`
  - Each contains a collapsible header and a list of `.term-card` or `.quiz-question` divs

### 3. JavaScript (lines ~3,100–3,164)
Embedded in a `<script>` tag at the bottom. Functions:
- `searchInput` event listener — real-time DOM filtering by text content
- `filterByChapter(chapter)` — show/hide chapter sections based on `data-chapter`
- Chapter collapse/expand toggle via `.chapter-header` click
- Term card expand/collapse via `.term-header` click
- Quiz answer reveal via `.show-answer-btn` click
- Related term navigation via `.related-tag` click (scrolls to matching term)

---

## Content Structure

### Chapters

| # | Title (Japanese) | Content |
|---|-----------------|---------|
| 1 | AIの概要 | ~35 AI fundamentals terms |
| 2 | 生成モデルの誕生と系譜 | ~40 generative model / LLM terms |
| 3 | 現在の生成AIの動向 | ~25 current trends (RAG, Agents, MCP) |
| 4 | インターネットリテラシーと権利関係 | ~30 cybersecurity / privacy terms |
| 5 | AIに関する基本理念・社会原則・指針と法律 | ~20 AI ethics / law terms |
| 6 | テキスト生成AIに関するプロンプト | ~20 prompting technique terms |
| 7 | 模擬試験問題 | 24 multiple-choice practice questions |

### Term Card HTML Pattern

```html
<div class="term-card">
  <div class="term-header">
    <div class="term-icon">🤖</div>
    <div class="term-title-block">
      <div class="term-name">日本語名</div>
      <div class="term-english">English Name</div>
      <span class="term-category">カテゴリ</span>
    </div>
  </div>
  <div class="term-summary">一行要約</div>
  <div class="term-details">
    <div class="detail-section">
      <div class="detail-title">セクションタイトル</div>
      <div class="detail-content">詳細説明</div>
    </div>
    <div class="example-box">
      <div class="example-label">例</div>
      <div class="example-text">具体例</div>
    </div>
    <div class="related-terms">
      <span class="related-tag">関連用語</span>
    </div>
  </div>
</div>
```

### Quiz Question HTML Pattern

```html
<div class="quiz-question">
  <div class="quiz-header">
    <span class="quiz-number">問題 N</span>
    <span class="quiz-category">カテゴリ</span>
  </div>
  <div class="quiz-text">問題文</div>
  <div class="quiz-options">
    <div class="quiz-option">A. 選択肢</div>
    <div class="quiz-option">B. 選択肢</div>
    <div class="quiz-option">C. 選択肢</div>
    <div class="quiz-option">D. 選択肢</div>
  </div>
  <button class="show-answer-btn" onclick="...">答えを見る</button>
  <div class="answer-section" style="display:none">
    <div class="correct-answer">正解：X</div>
    <div class="answer-explanation">解説テキスト</div>
  </div>
</div>
```

---

## Development Workflow

### Viewing locally
Open `index.html` directly in a browser. No server needed. For live-reload:
```bash
npx serve .          # or
python3 -m http.server 8080
```

### Making edits
1. Edit `index.html` directly — CSS, HTML content, and JS are all in this file
2. Refresh the browser to see changes
3. No build or compilation step required

### Adding a new term
1. Find the correct `<div class="chapter-section" data-chapter="N">` block
2. Copy an existing `.term-card` and modify its content
3. Ensure `term-name`, `term-english`, `term-category`, `term-summary`, and `term-details` are filled in
4. Add relevant `.related-tag` entries to link to other terms

### Adding a new quiz question
1. Locate the Chapter 7 section (`data-chapter="7"`)
2. Copy an existing `.quiz-question` block and update all fields
3. The `show-answer-btn` onclick attribute uses an inline handler — replicate the pattern exactly

---

## Key Conventions

- **All content is in Japanese.** Maintain Japanese text for user-facing content.
- **English names** are included for technical terms in `.term-english`.
- **Inline styles** are used only for chapter color theming (`style="--chapter-color: ..."`). Avoid adding other inline styles; use CSS classes instead.
- **No external resources.** Do not add CDN links, external fonts, or API calls. The app must work fully offline.
- **No JavaScript frameworks.** Keep all JS as vanilla DOM manipulation.
- **Term cards are collapsed by default.** The `.term-details` div is hidden until the user clicks the header. Do not change this UX pattern.
- **Quiz answers are hidden by default.** The `.answer-section` starts with `style="display:none"`.
- **Related tags must match exact term names** for the scroll-to navigation to work.

---

## Git

- Main branch: `master`
- Remote: configured via local proxy
- The single meaningful commit history reflects content uploads

When committing:
```bash
git add index.html
git commit -m "descriptive message in English or Japanese"
git push -u origin <branch>
```

---

## No Tests, No Linter, No Build

There are no automated tests, linters, or build scripts. Quality assurance is:
1. Manual browser review after edits
2. Checking search/filter functionality still works after adding new terms
3. Verifying mobile responsiveness at narrow viewport widths
