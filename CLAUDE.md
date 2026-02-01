# CLAUDE.md - AI Passport Project Guide

## Project Overview

**AI Passport (生成AIパスポート 用語解説辞典)** is a single-page Japanese educational web application that provides comprehensive explanations of generative AI terminology, concepts, and regulations. It serves as both a reference glossary and exam preparation tool for the "生成AIパスポート" certification.

## Repository Structure

```
/home/user/aipassportp/
├── index.html          # Complete self-contained web application (190KB, ~3,164 lines)
├── CLAUDE.md           # This file
└── .git/               # Git version control
```

This is a minimal, self-contained project with all functionality embedded in a single HTML file.

## Technical Stack

| Technology | Details |
|------------|---------|
| **Markup** | HTML5 (UTF-8, lang="ja") |
| **Styling** | CSS3 with Grid, Flexbox, Custom Properties |
| **JavaScript** | Vanilla ES6+ (no frameworks/libraries) |
| **Dependencies** | None (zero external dependencies) |
| **Build System** | None required |

## File Structure (index.html)

The single HTML file is organized as follows:

1. **Lines 1-6**: HTML doctype and head with metadata
2. **Lines 7-450**: Embedded CSS styles (~450 lines)
   - CSS custom properties for chapter theming
   - Responsive breakpoint at 768px
   - Grid layout (minmax 400px columns)
3. **Lines 450-3090**: HTML content
   - Header with title and search
   - Filter tabs (chapters 1-7 + all)
   - Statistics bar
   - 7 chapter sections with term cards and quizzes
4. **Lines 3091-3162**: JavaScript functionality (~70 lines)
   - Search functionality
   - Chapter filtering
   - Expandable cards/chapters
   - Quiz answer toggling
   - Related term navigation

## Content Organization

### 7 Chapters

| Chapter | Japanese Title | English | Theme Color |
|---------|---------------|---------|-------------|
| 1 | AI基礎 | AI Fundamentals | Red (#e53e3e) |
| 2 | 生成モデル | Generative Models | Orange (#dd6b20) |
| 3 | 最新動向 | Current Trends | Gold (#d69e2e) |
| 4 | 権利関係 | Rights & IP | Green (#38a169) |
| 5 | 法律・倫理 | Laws & Ethics | Blue (#3182ce) |
| 6 | プロンプト | Prompt Engineering | Indigo (#5a67d8) |
| 7 | 模擬試験 | Mock Exam | Purple (#805ad5) |

### Term Card Structure

Each term card includes:
- Japanese term name
- English translation
- Category badge
- Brief summary
- Expandable details:
  - 詳細説明 (Detailed explanation)
  - 具体例 (Examples)
  - 関連概念 (Related concepts)
  - Related clickable terms

## Development Guidelines

### Making Changes

1. **Edit `index.html` directly** - All code is in this single file
2. **CSS styles** are at the top in `<style>` tags
3. **JavaScript** is at the bottom in `<script>` tags
4. **Content** is structured HTML between CSS and JS

### CSS Conventions

- **CSS Custom Properties** are used for theming:
  ```css
  --chapter-color: #hexvalue
  --chapter-color-light: #hexvalue
  --tab-color: #hexvalue
  ```
- Chapter sections use `data-chapter="X"` attributes
- Responsive styles use `@media (max-width: 768px)`

### JavaScript Functions

| Function | Purpose |
|----------|---------|
| `filterByChapter(chapter)` | Filter content by chapter |
| `toggleChapter(header)` | Expand/collapse chapter sections |
| `toggleTerm(event, card)` | Expand/collapse term cards |
| `toggleQuiz(event, question)` | Show/hide quiz answers |

### Adding New Terms

To add a new term, insert this HTML structure within the appropriate `.terms-grid`:

```html
<div class="term-card" onclick="toggleTerm(event, this)">
    <div class="term-header">
        <div class="term-icon">EMOJI</div>
        <div class="term-title-block">
            <div class="term-name">Japanese Term</div>
            <div class="term-english">English Translation</div>
            <span class="term-category">Category</span>
        </div>
    </div>
    <div class="term-summary">Brief one-line summary.</div>
    <div class="term-details">
        <div class="detail-section">
            <div class="detail-title">詳細説明</div>
            <div class="detail-content">Detailed explanation...</div>
        </div>
    </div>
</div>
```

### Adding Quiz Questions

Quiz questions use the `.quiz-question` class with similar expand/collapse behavior.

## Design System

### Colors
- **Primary Gradient**: `#667eea` to `#764ba2` (purple/violet)
- **Background**: White container with shadow on gradient
- **Text**: `#2d3748` (dark gray), `#718096` (medium gray)

### Typography
- **Font Stack**: 'Hiragino Kaku Gothic ProN', 'Meiryo', sans-serif
- **Japanese-optimized** font selection for best rendering

### Responsive Breakpoints
- **Desktop**: Multi-column grid layout
- **Mobile (≤768px)**: Single column, adjusted font sizes

## Deployment

### Requirements
- **None** - Pure static HTML/CSS/JS
- Works in any modern browser with CSS Grid support

### Deployment Options
- GitHub Pages (recommended)
- Any static file host
- Local file viewing (file://)
- Any web server

### Browser Compatibility
- Modern browsers with ES6+ and CSS Grid support
- Tested on Chrome, Firefox, Safari, Edge

## Git Workflow

### Branch Structure
- Development branches: `claude/claude-md-*`
- Changes should be committed with descriptive messages

### Commit Guidelines
- Keep commits focused on single changes
- Use clear, descriptive commit messages
- Example: `Add new AI terminology: [term name]`

## Testing

### Manual Testing Checklist
- [ ] Search filters terms correctly (Japanese, English, summary)
- [ ] Chapter filters show/hide appropriate sections
- [ ] Term cards expand/collapse properly
- [ ] Quiz questions reveal answers on click
- [ ] Related terms trigger search when clicked
- [ ] Responsive layout works on mobile viewports
- [ ] All chapters display with correct theme colors

### Testing Procedure
1. Open `index.html` in a browser
2. Test search with Japanese and English terms
3. Click each chapter filter tab
4. Expand/collapse chapters and term cards
5. Test quiz functionality
6. Check responsive layout at different widths

## Common Tasks

### Update Statistics
The stats bar shows counts - update these manually when adding content:
- Total terms count
- Chapter counts in `.term-count` badges

### Change Chapter Colors
Modify CSS custom properties in each `.chapter-section`:
```css
style="--chapter-color: #newcolor; --chapter-color-light: #lightvariant"
```

### Modify Search Behavior
Edit the search event listener (~line 3093) to adjust which fields are searched.

## Notes for AI Assistants

1. **Single-file architecture**: All changes go into `index.html`
2. **No build process**: Changes are immediately testable
3. **Japanese content**: Maintain Japanese UI text and terminology
4. **Preserve structure**: Keep the chapter/term/quiz hierarchy
5. **Test changes**: Verify in browser after modifications
6. **Responsive design**: Ensure changes work at all viewport sizes
7. **Accessibility**: Maintain semantic HTML and proper heading hierarchy
