# Responsive Website Troubleshooting

**ByteShield Tech | Technical Portfolio**

## Project Overview

This project demonstrates the diagnosis and repair of
responsive layout issues in an HTML and CSS website.

A fictional business website was created with intentional
CSS layout problems to simulate a common technical support
request.

The objective was to identify the root causes, implement
appropriate fixes and verify the results across different
screen sizes.

## Environment and Tools

- Ubuntu Linux
- Mozilla Firefox
- Firefox Developer Tools
- HTML5
- CSS3
- JavaScript Console
- Responsive Design Mode

## 1. Problem Description

The original website displayed correctly on larger screens
but experienced layout problems on smaller devices.

The main issues were:

- Horizontal overflow.
- Fixed-width containers.
- Non-responsive navigation.
- Inflexible service cards.
- Poor mobile usability.

### Desktop View

![Desktop before](screenshots/01-desktop-before.png)

### Tablet View

![Tablet before](screenshots/02-tablet-before.png)

### Mobile View

![Mobile before](screenshots/03-mobile-before.png)

## 2. Diagnosis

Firefox Responsive Design Mode was used to reproduce
the problem at different screen sizes.

The browser console was used to measure the available
viewport width and the total document width.

```javascript
document.documentElement.clientWidth
document.documentElement.scrollWidth
```

### Initial Measurements

| Measurement | Result |
|---|---:|
| Viewport width | 391 px |
| Document width | 1100 px |
| Horizontal overflow | 709 px |
| Hero section width | 1100 px |
| Services section width | 1100 px |

The document was approximately 2.81 times wider than
the available viewport.

![Console diagnosis](screenshots/04-diagnosis-console.png)

## 3. Root Cause Analysis

The CSS Inspector revealed that the hero and services
sections used fixed widths of 1100 pixels.

```css
.hero {
    width: 1100px;
}
```

These containers could not adapt to smaller screens.

Additional problems included fixed card widths,
insufficient Flexbox wrapping and the absence of
mobile-specific media queries.

![CSS diagnosis](screenshots/04-diagnosis-css.png)

## 4. Implemented Solutions

### Responsive Container Widths

Fixed widths were replaced with relative widths
and maximum width restrictions.

Before:

```css
width: 1100px;
```

After:

```css
width: 90%;
max-width: 1100px;
```

This allows containers to adapt to smaller screens
while preserving their maximum desktop width.

### Flexible Layout

Flexbox wrapping was enabled.

```css
display: flex;
flex-wrap: wrap;
gap: 20px;
```

### Responsive Service Cards

Fixed card widths were replaced with flexible sizing.

```css
flex: 1 1 280px;
min-width: 0;
```

This allows cards to grow, shrink and rearrange
according to the available space.

### Mobile Media Queries

A media query was introduced to adapt navigation,
spacing, typography and card layout on smaller screens.

```css
@media (max-width: 768px) {
    header {
        flex-direction: column;
    }

    nav {
        flex-wrap: wrap;
    }

    .services {
        flex-direction: column;
    }

    .card {
        width: 100%;
    }
}
```

## 5. Final Results

### Desktop View

![Desktop after](screenshots/05-desktop-after.png)

### Tablet View

![Tablet after](screenshots/06-tablet-after.png)

### Mobile View

![Mobile after](screenshots/07-mobile-after.png)

## 6. Verification

The original diagnostic measurements were repeated
after implementing the CSS changes.

| Measurement | Before | After |
|---|---:|---:|
| Viewport width | 391 px | TBD |
| Document width | 1100 px | TBD |
| Horizontal overflow | 709 px | TBD |
| Hero width | 1100 px | TBD |
| Services width | 1100 px | TBD |

![Final verification](screenshots/08-verification.png)

## 7. Before and After

![Responsive repair comparison](screenshots/responsive-repair-comparison.png)

## 8. Skills Demonstrated

- HTML and CSS troubleshooting
- Responsive web design
- Firefox Developer Tools
- CSS inspection
- Flexbox
- Media queries
- Root cause analysis
- Technical documentation
- Website testing

## 9. Project Structure

    html-css-troubleshooting/
    ├── before/
    │   ├── index.html
    │   └── style.css
    ├── after/
    │   ├── index.html
    │   └── style.css
    ├── screenshots/
    └── README.md

## Disclaimer

This project is a personal technical demonstration
created in a controlled environment. It is not a
previous customer project.

---

**ByteShield Tech**

Linux Support | Web Development | Technical Troubleshooting
