# Semantic-HTML-for-SEO-and-Accessibility
semantic-html-seo-accessibility/
│── README.md
│── examples/
│   │── non-semantic.html
│   │── semantic.html
│   │── accessibility-before.html
│   │── accessibility-after.html
│── docs/
│   │── seo-performance.md
│   │── accessibility-testing.md
# Semantic HTML for SEO & Accessibility

This repository provides *code examples* and *documentation* to complement the article:  
*"Technical SEO & Accessibility with Semantic HTML"*

## 📌 Contents
- examples/
  - *non-semantic.html* → A page using only <div> and <span>
  - *semantic.html* → A page rebuilt with <header>, <nav>, <main>, <article>, <section>, <aside>, <footer>
  - *accessibility-before.html* → Example with poor screen reader support
  - *accessibility-after.html* → Improved version with semantic elements + ARIA
- docs/
  - *seo-performance.md* → Notes on measurable SEO improvements
  - *accessibility-testing.md* → Testing methodologies (WCAG, Lighthouse, WAVE, NVDA/VoiceOver)

## 🚀 Usage
Open the examples/ files in your browser or editor. Compare *before vs after* structures.

Run accessibility checks with:
```bash
npx lighthouse semantic.html --view
---

### 📄 examples/non-semantic.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Non-Semantic Example</title>
</head>
<body>
  <div id="top">
    <div class="menu">Home | About | Contact</div>
  </div>
  <div class="content">
    <div class="block">
      <div class="title">Welcome</div>
      <div class="text">This is a demo page without semantic HTML.</div>
    </div>
  </div>
  <div id="bottom">© 2025 Example</div>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Semantic Example</title>
</head>
<body>
  <header>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <header>
        <h1>Welcome</h1>
      </header>
      <section>
        <p>This is the semantic version of the demo page.</p>
      </section>
    </article>
    <aside>
      <p>Related links and resources.</p>
    </aside>
  </main>

  <footer>
    <p>© 2025 Example</p>
  </footer>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Accessibility - Before</title>
</head>
<body>
  <div>
    <span style="font-size:24px">Page Title</span>
    <br>
    <div>Click <a href="#">here</a> for info</div>
  </div>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Accessibility - After</title>
</head>
<body>
  <header>
    <h1>Page Title</h1>
  </header>
  <main>
    <p>Learn more by visiting our 
      <a href="#" aria-label="More information about our services">information page</a>.
    </p>
  </main>
</body>
</html>

# SEO Performance Notes

- Semantic HTML provides clearer structure for crawlers
- <article>, <section>, <header>, <footer> improve snippet generation
- <nav> improves sitelink extraction
- Case study: replacing non-semantic `div`s with semantic tags increased *crawl efficiency* (fewer duplicate pages) and improved *Core Web Vitals* scores

# Accessibility Testing

##  Tools
- Lighthouse (Chrome DevTools)
- axe-core (browser extension / CLI)
- WAVE Web Accessibility Tool
- Screen Readers: NVDA, JAWS, VoiceOver

##  Key Tests
- Keyboard-only navigation
- Heading hierarchy check
- ARIA landmark roles
- Color contrast validation

##  Standards
- WCAG 2.1 AA
- ARIA 1.2 roles
