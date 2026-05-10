# Mobile-First Design Principles & Guidelines

Complete guide to mobile-first responsive design for the Compañía San Miguel website.

## 📋 Table of Contents

1. [Mobile-First Philosophy](#mobile-first-philosophy)
2. [Responsive Breakpoints](#responsive-breakpoints)
3. [Typography](#typography)
4. [Spacing & Layout](#spacing--layout)
5. [Touch-Friendly Design](#touch-friendly-design)
6. [Navigation](#navigation)
7. [Color & Contrast](#color--contrast)
8. [Performance](#performance)
9. [Accessibility](#accessibility)
10. [Testing Checklist](#testing-checklist)

## Mobile-First Philosophy

### What is Mobile-First?

Design for mobile devices first, then enhance for larger screens.

**Why Mobile-First?**
- Mobile traffic is 60%+ of web traffic
- Simpler foundation = cleaner code
- Forces prioritization of content
- Better performance on mobile networks
- Progressive enhancement approach

### Mobile-First vs Desktop-First

**Desktop-First (Old approach):**
```css
/* Desktop first */
.container {
  width: 1200px;
  columns: 3;
}

/* Remove for mobile */
@media (max-width: 768px) {
  .container {
    width: 100%;
    columns: 1;
  }
}
```

**Mobile-First (Better approach):**
```css
/* Mobile first */
.container {
  width: 100%;
  columns: 1;
}

/* Enhance for tablet */
@media (min-width: 641px) {
  .container {
    columns: 2;
  }
}

/* Enhance for desktop */
@media (min-width: 1025px) {
  .container {
    width: 1200px;
    columns: 3;
  }
}
```

## Responsive Breakpoints

### Standard Breakpoints

```css
/* Mobile (Small phones) */
@media (min-width: 320px) { }

/* Mobile (Large phones) */
@media (min-width: 480px) { }

/* Tablet (Landscape phones / Portrait tablets) */
@media (min-width: 641px) { }

/* Tablet (Landscape tablets) */
@media (min-width: 768px) { }

/* Desktop (Small screens) */
@media (min-width: 1025px) { }

/* Desktop (Large screens) */
@media (min-width: 1280px) { }

/* Desktop (Very large screens) */
@media (min-width: 1920px) { }
```

### Our Breakpoints

For this project:

```css
Mobile:   320px - 640px
Tablet:   641px - 1024px
Desktop:  1025px+
```

### Using Breakpoints

**Mobile Base:**
```css
.hero {
  padding: 20px;
  font-size: 18px;
}

/* Tablet enhancement */
@media (min-width: 641px) {
  .hero {
    padding: 30px;
    font-size: 24px;
  }
}

/* Desktop enhancement */
@media (min-width: 1025px) {
  .hero {
    padding: 40px;
    font-size: 32px;
  }
}
```

## Typography

### Font Sizes

**Mobile (Base):**
```
Body:      16px
Heading 1: 28px
Heading 2: 24px
Heading 3: 20px
Heading 4: 18px
Small:     14px
```

**Tablet:**
```
Body:      16px
Heading 1: 32px
Heading 2: 28px
Heading 3: 24px
Heading 4: 20px
Small:     14px
```

**Desktop:**
```
Body:      16px
Heading 1: 40px
Heading 2: 32px
Heading 3: 28px
Heading 4: 24px
Small:     14px
```

### Line Height

```css
Body text:     1.6 (relaxed, easy to read)
Headings:      1.2 (tighter)
Large text:    1.4
Small text:    1.5
```

### Font Pairing Tips

Good combinations:
- Serif + Sans-serif
- Bold + Light weight
- Different x-height

### CSS Implementation

```css
/* Mobile base */
body {
  font-size: 16px;
  line-height: 1.6;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto;
}

h1 {
  font-size: 28px;
  line-height: 1.2;
  margin-bottom: 16px;
}

/* Tablet */
@media (min-width: 641px) {
  body {
    font-size: 16px;
  }
  
  h1 {
    font-size: 32px;
  }
}

/* Desktop */
@media (min-width: 1025px) {
  h1 {
    font-size: 40px;
  }
}
```

## Spacing & Layout

### Spacing Scale

Consistent spacing system:

```css
4px   - Tiny
8px   - Extra small
12px  - Small
16px  - Base
24px  - Medium
32px  - Large
40px  - Extra large
48px  - Huge
```

### Section Spacing

**Mobile:**
```
Section padding:     20px
Section margin:      20px
Element gap:         16px
```

**Tablet:**
```
Section padding:     30px
Section margin:      30px
Element gap:         24px
```

**Desktop:**
```
Section padding:     40px
Section margin:      40px
Element gap:         32px
```

### Grid Layout

**Mobile (1 Column):**
```css
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}
```

**Tablet (2 Columns):**
```css
@media (min-width: 641px) {
  .grid {
    grid-template-columns: 1fr 1fr;
    gap: 24px;
  }
}
```

**Desktop (3+ Columns):**
```css
@media (min-width: 1025px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 32px;
  }
}
```

### Flexbox Layout

```css
.flex-container {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

@media (min-width: 641px) {
  .flex-container {
    flex-direction: row;
    gap: 24px;
  }
}
```

## Touch-Friendly Design

### Button Sizing

**Minimum 48×48 pixels** for touch targets.

```css
/* Touch-friendly button */
.button {
  padding: 12px 24px;        /* Ensures 48px+ height */
  min-width: 48px;
  min-height: 48px;
  font-size: 16px;
  border-radius: 4px;
  cursor: pointer;
}
```

### Button Spacing

Buttons need space around them:

```css
.button {
  margin: 8px;  /* Space from other elements */
}

.button-group {
  display: flex;
  gap: 16px;    /* Space between buttons */
  flex-wrap: wrap;
}
```

### Link Sizing

Make links easy to tap:

```css
a {
  padding: 4px 8px;    /* Hit area larger than text */
  display: inline-block;
}

/* For icon links */
.icon-link {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
}
```

### Form Fields

Mobile-friendly forms:

```css
input,
textarea,
select {
  width: 100%;
  padding: 12px;
  font-size: 16px;     /* Prevents zoom on iOS */
  border: 1px solid #ccc;
  border-radius: 4px;
  margin-bottom: 16px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
}
```

### Touch States

Always include hover and active states:

```css
.button {
  transition: all 0.2s ease;
}

.button:hover {
  background-color: #333;
  transform: translateY(-2px);
}

.button:active {
  transform: translateY(0);
}

/* On touch devices */
@media (hover: none) {
  .button:hover {
    transform: none;  /* No transform on touch */
  }
}
```

## Navigation

### Mobile Navigation

Hamburger menu for mobile:

```css
/* Mobile menu toggle */
.menu-toggle {
  display: block;
  width: 48px;
  height: 48px;
  border: none;
  background: none;
  cursor: pointer;
}

/* Hide menu by default */
.nav-menu {
  display: none;
  position: fixed;
  top: 60px;
  left: 0;
  right: 0;
  background: white;
  flex-direction: column;
}

/* Show menu when active */
.menu-toggle.active + .nav-menu {
  display: flex;
}

/* Menu items */
.nav-menu a {
  display: block;
  padding: 16px 20px;
  border-bottom: 1px solid #eee;
  font-size: 16px;
}
```

### Tablet Navigation

Stack menu on tablet:

```css
@media (min-width: 641px) {
  .menu-toggle {
    display: none;
  }
  
  .nav-menu {
    display: flex !important;
    position: static;
    flex-direction: row;
    background: none;
  }
  
  .nav-menu a {
    border-bottom: none;
    padding: 12px 16px;
  }
}
```

### Desktop Navigation

Full horizontal menu:

```css
@media (min-width: 1025px) {
  .nav-menu {
    gap: 8px;
  }
  
  .nav-menu a {
    padding: 8px 16px;
    font-size: 16px;
  }
}
```

## Color & Contrast

### Color Palette

Suggested colors:
```
Primary:      #1a1a1a (Dark)
Secondary:    #666666 (Gray)
Accent:       #e74c3c (Red/Orange)
Background:   #ffffff (White)
Border:       #e0e0e0 (Light gray)
Text:         #333333 (Dark gray)
```

### Contrast Ratios

**WCAG AA Compliance:**
- Regular text: 4.5:1 ratio
- Large text: 3:1 ratio
- Graphics/UI: 3:1 ratio

**Example:**
```css
body {
  background-color: #ffffff;
  color: #333333;
  /* 12.63:1 ratio - Excellent */
}
```

### Safe Text Colors

On light background:
```css
.text-primary {
  color: #1a1a1a;    /* Very dark gray */
}

.text-secondary {
  color: #666666;    /* Medium gray */
}
```

On dark background:
```css
.text-light {
  color: #ffffff;    /* White */
}

.text-light-secondary {
  color: #e0e0e0;    /* Light gray */
}
```

## Performance

### Image Optimization

```css
/* Fast loading images */
img {
  max-width: 100%;
  height: auto;
  display: block;
}

/* Responsive images */
@media (min-width: 641px) {
  img {
    width: 80%;
  }
}
```

### CSS Optimization

```css
/* Critical CSS only in head */
/* Rest deferred or async */
/* Minimize unused CSS */
```

### Font Optimization

```css
/* System fonts (fastest) */
body {
  font-family: -apple-system, BlinkMacSystemFont, 
               "Segoe UI", Roboto, sans-serif;
}

/* Web fonts (use font-display) */
@font-face {
  font-family: 'Custom';
  src: url('/fonts/custom.woff2') format('woff2');
  font-display: swap;
}
```

### Mobile Performance Tips

1. **Keep CSS under 50KB** minified
2. **Use CSS Grid/Flexbox** not floats
3. **Minimize JavaScript** on mobile
4. **Defer non-critical** scripts
5. **Lazy load** images below fold
6. **Compress** all assets

## Accessibility

### Semantic HTML

```html
<!-- Use semantic tags -->
<header>
<nav>
<main>
<section>
<article>
<aside>
<footer>

<!-- Not: <div class="header"> -->
```

### ARIA Labels

```html
<button aria-label="Open menu">
  <svg>...</svg>
</button>

<img src="cat.jpg" alt="Orange cat sleeping">

<input type="email" aria-label="Email address">
```

### Focus States

```css
/* Visible focus for keyboard users */
button:focus {
  outline: 2px solid #4a90e2;
  outline-offset: 2px;
}

/* Tab order */
button {
  tab-index: 0;  /* Default order */
}

/* Skip to main content */
.skip-link {
  position: absolute;
  left: -9999px;
}

.skip-link:focus {
  left: 0;
}
```

### Color Blind Safe Palette

Avoid red-green only combinations:

```css
/* Not accessible */
.error {
  color: red;    /* Color blind users can't see */
}

/* Better */
.error {
  color: red;
  border-left: 4px solid red;  /* Also uses shape */
}
```

## Testing Checklist

### Mobile Testing (320px)

- [ ] All text readable
- [ ] No horizontal scroll
- [ ] Touch targets 48×48px minimum
- [ ] Hamburger menu works
- [ ] Buttons are easy to tap
- [ ] Forms are usable
- [ ] Images load properly
- [ ] Page loads under 3 seconds

### Tablet Testing (768px)

- [ ] Layouts adapt correctly
- [ ] Menu transitions work
- [ ] Images scale properly
- [ ] 2-column layout visible
- [ ] Touch interactions smooth
- [ ] Spacing looks balanced

### Desktop Testing (1024px+)

- [ ] Full layout renders
- [ ] 3+ column layouts visible
- [ ] Hover states work
- [ ] Navigation is horizontal
- [ ] Images high quality
- [ ] Performance acceptable

### Device Testing

- [ ] iPhone SE (375px)
- [ ] iPhone 12 (390px)
- [ ] iPad (768px)
- [ ] iPad Pro (1024px)
- [ ] Desktop 1280px
- [ ] Desktop 1920px

### Browser Testing

- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile Safari (iOS)
- [ ] Chrome Mobile (Android)

### Performance Testing

- [ ] Google Lighthouse score 90+
- [ ] Page load under 3 seconds
- [ ] First Contentful Paint under 1.8s
- [ ] Largest Contentful Paint under 2.5s

### Accessibility Testing

- [ ] Keyboard navigation works
- [ ] Screen reader reads correctly
- [ ] Color contrast 4.5:1
- [ ] Focus visible
- [ ] Forms labeled properly
- [ ] Images have alt text

---

**Created:** May 10, 2026  
**Last Updated:** May 10, 2026  
**Version:** 1.0.0
