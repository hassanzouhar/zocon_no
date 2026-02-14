# Test Coverage Analysis

## Current State

- **Test files:** 0
- **Test frameworks:** None configured
- **Build system:** None
- **Source files:** 1 (`index.html`, 37 lines with inline CSS)
- **Assets:** 2 GIF files
- **Current coverage:** 0%

There is no application logic, JavaScript, backend code, or test infrastructure.

---

## Recommended Areas to Add Tests

### 1. HTML Validation Tests (High Priority)

- Validate that `index.html` is well-formed HTML5 (no unclosed tags, valid nesting)
- Check required meta tags are present (`charset` exists, but `viewport` is **missing**)
- Validate the `lang` attribute value (`"no"` is correct for Norwegian)

### 2. Link Integrity Tests (High Priority)

- Verify all `<a href>` links resolve (no 404s)
- Verify local asset references (`under_construction_worker.gif`) point to existing files
- **Issue found:** `under_construction.gif` exists in the repo but is **unused** — tests could catch dead assets

### 3. Accessibility (a11y) Tests (Medium Priority)

- Check that images have meaningful `alt` attributes
- Validate color contrast ratios (e.g., `#666` text on `#f4f4f4` background may fail WCAG AA)
- Check semantic HTML structure (headings hierarchy, landmark regions)
- Tools: `pa11y`, `axe-core`, or Playwright accessibility snapshots

### 4. Content / Copy Tests (Medium Priority)

- Copyright year is hardcoded to `2025` — tests could flag stale dates
- Grammar: `"Its just a domain..."` should be `"It's just a domain..."`
- Verify page `<title>` matches expectations

### 5. CSS / Visual Regression Tests (Low Priority)

- Validate the page renders without layout breakage (Playwright screenshots, Percy)
- **Issue found:** No `<meta name="viewport">` tag — page won't render correctly on mobile

### 6. Security / Best Practice Tests (Low Priority)

- External links (YouTube) lack `rel="noopener noreferrer"` — enforce safe external link patterns
- No Content Security Policy headers (server-level concern)

---

## Bugs / Issues Found During Analysis

| Issue | Severity | Location |
|-------|----------|----------|
| Missing `<meta name="viewport">` tag | Medium | `index.html:4` |
| Unused asset `under_construction.gif` | Low | Root directory |
| Grammar: "Its" → "It's" | Low | `index.html:19` |
| Hardcoded copyright year 2025 | Low | `index.html:34` |
| External links missing `rel="noopener noreferrer"` | Low | `index.html:22-23` |

---

## Suggested Tooling Setup

To implement tests, add minimal tooling:

```bash
npm init -y
npm install --save-dev html-validate playwright @axe-core/playwright
```

Example test structure:

```
/tests
  html-validation.test.js   # HTML5 compliance
  links.test.js             # Link integrity checks
  accessibility.test.js     # a11y audits
  content.test.js           # Copy and content checks
```
