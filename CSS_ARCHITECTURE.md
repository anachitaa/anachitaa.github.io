# CSS Architecture Documentation

## Overview
This portfolio website uses a modular CSS architecture designed for easy maintenance and modification. The styles are organized into separate files by purpose, making it simple for developers to find and update specific styles.

## File Structure

```
src/
├── styles-index.css      # Main entry point - imports all styles
├── style.css             # Base styles and CSS variables
├── typography.css        # All text styles and font sizes
├── layout.css           # Layout system, spacing, and grids
├── components.css       # Reusable UI components
├── utilities.css        # Helper/utility classes
├── components/
│   └── menue.css       # Menu component styles
└── views/              # Page-specific styles
    ├── home.css
    ├── about.css
    ├── not-found.css
    └── [other pages].css
```

## Quick Start Guide

### 1. Changing Colors
Edit the CSS variables in `src/style.css`:
```css
:root {
  --dl-color-gray-black: #000000;  /* Background color */
  --dl-color-gray-white: #FFFFFF;  /* Text color */
  /* ... other colors */
}
```

### 2. Changing Font Sizes
Edit the font size variables in `src/typography.css`:
```css
:root {
  --text-title: 22px;      /* Page titles */
  --text-body: 18px;       /* Body text */
  --text-small: 16px;      /* Small text */
  /* ... other sizes */
}
```
**Note:** Font sizes automatically scale down on smaller screens. The responsive breakpoints handle this automatically.

### 3. Changing Spacing
Edit the spacing variables in `src/style.css`:
```css
:root {
  --dl-space-space-unit: 16px;         /* Base spacing unit */
  --dl-space-space-twounits: 32px;     /* 2x spacing */
  --dl-space-space-threeunits: 48px;   /* 3x spacing */
  /* ... other spacing values */
}
```

### 4. Modifying Layouts
The layout system is in `src/layout.css`. Common patterns:

- **Page containers:** `.page-container`, `.page-container-centered`
- **Content widths:** `.content-wrapper`, `.content-narrow`, `.content-wide`
- **Grids:** `.portfolio-grid`, `.grid-2-cols`, `.grid-3-cols`
- **Spacing utilities:** `.mt-4`, `.mb-5`, `.px-3`, `.py-4`

## Common Tasks

### Adding a New Page
1. Create a new CSS file in `src/views/your-page.css`
2. Import it in `src/styles-index.css`
3. Use existing component classes for consistency

### Changing Portfolio Grid Spacing
Edit in `src/layout.css`:
```css
.portfolio-grid {
  gap: 100px;  /* Change this value */
}
```

### Modifying Responsive Breakpoints
The project uses these breakpoints:
- Desktop: > 991px
- Tablet: 768px - 991px
- Small Tablet: 451px - 767px
- Mobile: ≤ 450px

## Typography System

All text styles are centralized in `src/typography.css`:

- **Page titles:** Use `.page-title` class or specific page title classes
- **Body text:** Use `.body-text` class
- **Card labels:** Use `.card-label` class

Font sizes are defined using CSS variables and automatically scale based on screen size:
```css
/* Desktop */
--text-title: 22px;
--text-body: 18px;

/* Automatically scales to mobile */
@media(max-width: 450px) {
  --text-title: 16px;
  --text-body: 14px;
}
```

## Component Classes

### Portfolio Cards
```html
<div class="portfolio-card-link">
  <div class="portfolio-card">
    <img class="image-primary" src="..." />
    <img class="image-overlay" src="..." />
  </div>
  <span class="card-label">Project Name</span>
</div>
```

### Buttons
```html
<button class="btn">Default Button</button>
<button class="btn btn-primary">Primary Button</button>
```

### Form Elements
```html
<input class="input-field" type="text" />
<textarea class="textarea"></textarea>
```

## Utility Classes

### Spacing
- Margin: `.mt-4`, `.mb-3`, `.mx-auto`, `.my-2`
- Padding: `.pt-4`, `.pb-3`, `.px-5`, `.py-2`
- Gap: `.gap-4`, `.gap-portfolio`

### Flexbox
- `.flex`, `.flex-row`, `.flex-col`
- `.items-center`, `.justify-center`
- `.flex-grow`, `.flex-shrink-0`

### Display
- `.block`, `.inline-block`, `.hidden`
- `.flex`, `.grid`

### Text
- `.text-left`, `.text-center`, `.text-right`
- `.text-white`, `.text-black`
- `.font-bold`, `.font-normal`

## Best Practices

1. **Use existing classes** before creating new ones
2. **Modify variables** in the root files rather than individual values
3. **Keep page-specific styles** in their respective view files
4. **Use utility classes** for one-off adjustments
5. **Test responsive behavior** after making changes

## Maintenance Tips

1. **Global changes:** Edit variables in `style.css` or `typography.css`
2. **Component changes:** Edit `components.css`
3. **Layout changes:** Edit `layout.css`
4. **Page-specific changes:** Edit the relevant file in `src/views/`

## Testing Checklist

After making changes, verify:
- [ ] Desktop view (> 991px)
- [ ] Tablet view (768px - 991px)
- [ ] Small tablet view (451px - 767px)
- [ ] Mobile view (≤ 450px)
- [ ] Text remains readable at all sizes
- [ ] Images maintain proper aspect ratios
- [ ] Navigation remains functional
- [ ] No horizontal scrolling on mobile

## Support

For questions about the CSS architecture or how to make specific changes, refer to:
1. The comments in each CSS file
2. The component examples in this documentation
3. The existing page implementations as references