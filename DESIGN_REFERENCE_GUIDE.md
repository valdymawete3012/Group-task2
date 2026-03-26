# Quick Reference Guide - Design System

## 🎨 Color Palette

### Primary Colors
```
Primary:      #2c3e50 ████ (Dark blue-gray - Headers, Footers)
Secondary:    #3498db  ████ (Bright blue - Navigation, Accents)
Accent:       #34495e  ████ (Medium blue-gray - Secondary elements)
```

### Text Colors
```
Text Dark:    #2c3e50 ████ (Headings, Important text)
Text Light:   #555555 ████ (Body text)
Text Muted:   #7f8c8d ████ (Secondary/dimmed text)
Error:        #e74c3c ████ (Required fields, Errors)
```

### Background Colors
```
Background Light: #f8f9fa ████ (Page background)
Background White: #ffffff ████ (Cards, Sections)
Highlight:        #ecf0f1 ████ (List items, Subtle backgrounds)
Hover Blue:       #e8f4f8 ████ (Hover states)
```

---

## 📏 Spacing Scale

Use these consistently across all pages:

```css
--spacing-xs:  10px   /* Small gaps, margins */
--spacing-sm:  20px   /* Standard spacing */
--spacing-md:  30px   /* Section spacing */
--spacing-lg:  40px   /* Large sections */
--spacing-xl:  60px   /* Hero sections, major divisions */
```

**Example Usage:**
- Padding inside cards: `var(--spacing-lg)` = 40px
- Gap between grid items: `var(--spacing-md)` = 30px
- Margin below paragraphs: `var(--spacing-xs)` = 10px

---

## 🔤 Typography

### Font Stack
```css
font-family: 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
```

### Heading Sizes

| Element | Desktop | Tablet | Mobile |
|---------|---------|--------|--------|
| H1 | 2.25rem (36px) | 1.75rem (28px) | 1.5rem (24px) |
| H2 | 1.875rem (30px) | 1.5rem (24px) | 1.25rem (20px) |
| H3 | 1.5rem (24px) | 1.25rem (20px) | 1.125rem (18px) |

### Body Text
```css
Base size: 16px
Line height: 1.7
Color: var(--text-light) = #555555
```

---

## 🎭 Component Styles

### Cards/Sections
```css
background: white
padding: 40px (lg screens), 30px (md), 20px (sm)
border-radius: 12px
box-shadow: 0 2px 8px rgba(0,0,0,0.08)
transition: all 0.3s ease
```

**Hover State:**
```css
transform: translateY(-4px)
box-shadow: 0 4px 12px rgba(0,0,0,0.12)
```

### Buttons
```css
Primary Button:
- Background: linear-gradient(#2c3e50, #34495e)
- Color: white
- Padding: 16px 35px
- Border-radius: 8px
- Font-weight: 600
- Transition: all 0.3s

Hover:
- Transform: translateY(-2px)
- Enhanced shadow
```

### Form Inputs
```css
Width: 100%
Padding: 14px
Border: 2px solid #e0e0e0
Border-radius: 8px
Background: #f8f9fa
Font-size: 1rem

Focus:
- Border-color: #3498db
- Background: white
- Box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.1)
```

### Navigation Links
```css
Color: white
Padding: 8px 16px
Margin: 0 15px
Font-weight: 500
Border-radius: 5px

Hover:
- Background: rgba(255,255,255,0.2)
- Transform: translateY(-2px)
```

---

## 📱 Responsive Breakpoints

### Desktop (Default)
```
Screen width: > 768px
Navigation: Horizontal
Grid: Multi-column (auto-fit)
Logo: 250px max-width
```

### Tablet (≤768px)
```css
@media (max-width: 768px) {
    - Navigation: Vertical stack
    - Grid: Reduced columns
    - Typography: Scaled down ~20%
    - Logo: 180px max-width
    - Spacing: Reduced by 25%
}
```

### Mobile (≤480px)
```css
@media (max-width: 480px) {
    - Navigation: Compact vertical
    - Grid: Single column
    - Typography: Scaled down ~35%
    - Logo: 150px max-width
    - Inputs: Smaller padding
}
```

---

## ✨ Effects & Transitions

### Shadows
```css
Light Shadow (subtle elevation):
box-shadow: 0 2px 8px rgba(0,0,0,0.08)

Medium Shadow (elevated):
box-shadow: 0 4px 12px rgba(0,0,0,0.12)

Strong Shadow (hover/focus):
box-shadow: 0 6px 20px rgba(0,0,0,0.15)
```

### Gradients
```css
Header/Footer Gradient:
linear-gradient(135deg, #2c3e50 0%, #34495e 100%)

Hero Gradient:
linear-gradient(135deg, #2c3e50 0%, #3498db 100%)

CTA Button Gradient:
linear-gradient(135deg, #3498db 0%, #2980b9 100%)
```

### Transitions
```css
Standard Transition:
transition: all 0.3s ease

Fast Transition (for colors):
transition: color 0.2s, background-color 0.2s

Slow Transition (for emphasis):
transition: all 0.5s ease
```

### Hover Transform
```css
Card Hover:
transform: translateY(-4px)

Button Hover:
transform: translateY(-2px)

Logo Hover:
transform: scale(1.05)
```

---

## 🎯 Common Patterns

### Section Styling Pattern
```html
<div class="section">
    <h2>Section Title</h2>
    <p>Content here...</p>
</div>
```

```css
.section {
    background: white;
    padding: var(--spacing-lg);
    border-radius: 12px;
    box-shadow: var(--shadow-light);
    margin-bottom: var(--spacing-md);
}

.section h2 {
    color: var(--primary-color);
    border-bottom: 3px solid var(--secondary-color);
    padding-bottom: var(--spacing-xs);
}
```

### Grid Layout Pattern
```html
<div class="grid-container">
    <div class="card">Card 1</div>
    <div class="card">Card 2</div>
    <div class="card">Card 3</div>
</div>
```

```css
.grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: var(--spacing-md);
}
```

### List Item Pattern
```html
<ul class="styled-list">
    <li>Item 1</li>
    <li>Item 2</li>
</ul>
```

```css
.styled-list {
    list-style: none;
    padding: 0;
}

.styled-list li {
    padding: var(--spacing-sm);
    margin-bottom: var(--spacing-xs);
    background: var(--bg-light);
    border-left: 4px solid var(--secondary-color);
    border-radius: 6px;
    transition: all 0.3s;
}

.styled-list li:hover {
    transform: translateX(8px);
    background: #e8f4f8;
}
```

---

## 🔧 Quick Fixes

### Need More Space?
Increase spacing variable:
```css
/* Change from */
padding: var(--spacing-md);  /* 30px */

/* To */
padding: var(--spacing-lg);  /* 40px */
```

### Want Darker Text?
Use darker text color:
```css
/* Change from */
color: var(--text-light);  /* #555555 */

/* To */
color: var(--text-dark);   /* #2c3e50 */
```

### Need Stronger Shadow?
Upgrade shadow class:
```css
/* Change from */
box-shadow: var(--shadow-light);

/* To */
box-shadow: var(--shadow-medium);
```

### Want Brighter Accent?
Use secondary color:
```css
/* Change from */
border-color: var(--accent-color);  /* #34495e */

/* To */
border-color: var(--secondary-color); /* #3498db */
```

---

## 📋 Checklist for New Pages

When creating new pages, ensure:

- [ ] CSS variables included in `<style>` block
- [ ] Header with logo and gradient background
- [ ] Navigation with sticky positioning
- [ ] Consistent typography (H1, H2, H3 hierarchy)
- [ ] Proper spacing using variables
- [ ] Responsive grid layouts
- [ ] Hover effects on interactive elements
- [ ] Mobile-friendly (test at 320px, 768px, 1024px)
- [ ] Footer with gradient background
- [ ] Print styles media query

---

## 🎓 Best Practices

### DO ✅
- Use CSS variables for colors and spacing
- Keep line length under 75 characters for readability
- Provide adequate contrast (minimum 4.5:1 for text)
- Use semantic HTML (h1, h2, article, section)
- Test on real devices, not just browser dev tools
- Keep touch targets minimum 44x44px

### DON'T ❌
- Don't use hardcoded values (use variables)
- Don't use pure black (#000) or pure white (#fff) for large areas
- Don't make font sizes smaller than 14px
- Don't rely only on hover for interactions
- Don't use more than 3 font sizes per page
- Don't mix different design systems

---

**Quick Access**: All main pages have been updated with this design system
**Consistency**: Copy styles from existing pages to maintain uniformity
**Questions**: Refer to DESIGN_IMPROVEMENTS_SUMMARY.md for detailed explanations
